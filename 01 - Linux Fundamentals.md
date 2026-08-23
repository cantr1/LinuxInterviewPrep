# Linux Fundamentals

## Why This Matters

This is the base layer: how Linux boots, how the shell works, where files live, how commands compose, and how to orient yourself on an unfamiliar machine.

## What To Know

- Linux directory layout: `/etc`, `/var`, `/home`, `/usr`, `/bin`, `/sbin`, `/tmp`, `/opt`, `/proc`, `/sys`, `/dev`
- Shell navigation and command composition
- Environment variables and shell startup files
- Standard input, standard output, standard error
- Pipes, redirects, exit codes, globbing, quoting
- Boot process at a high level: firmware, bootloader, kernel, init/systemd
- Reading `man` pages and built-in help

## Commands To Practice

- `pwd`, `cd`, `ls`, `tree`
- `cat`, `less`, `head`, `tail`
- `cp`, `mv`, `mkdir`, `touch`, `rm`
- `find`, `locate`, `which`, `type`
- `grep`, `awk`, `sed`, `sort`, `uniq`, `wc`, `cut`
- `history`, `alias`, `env`, `export`
- `man`, `--help`

## Interview Signals

- Can explain what a command pipeline is doing.
- Knows how to find files and inspect system state.
- Understands why quoting matters in shell commands.
- Can distinguish a command failing from a command producing no matching output.

## Practice Challenges

- Find every file under `/etc` modified in the last 24 hours.
- Count unique IP addresses in a sample access log.
- Explain the difference between `>`, `>>`, `2>`, and `2>&1`.
- Trace where a command comes from using `type`, `which`, and `PATH`.
- Permanently create a env variable

## Notes

#### Find Files
To find every file modified in the last 24 hours in `/etc` my immediate tool is the `find` command. Opening the man page, I find the `-mtime n` option where n is the number of days.
Thus, the command to find the desired output is:
`find /etc -mtime 1` 

Required root usage, as `/etc` is protected. Verified the command works with:
`sudo touch /etc/test.txt`

Actually, the command is counter intuitive, it requires `-mtime 0`

---
#### Unique IPs

There is several ways to do this, but the way that seems the most logical to me is to use a combination of `awk` and `uniq` to count the IPs.

I learned just now that awk can be used with the `-f` option to read a file directly, _do not abuse cats_. Then apply a delimiter, in log files we expect consistency so we can apply that across the board and then only print the field we are concerned with.

The command looks something like this:

`awk -f sample_access_log.log -F ' - - ' '{print $1}`

This generated a syntax error however, with my sample file, I moved to use the cat into awk command with much better success. I then piped this into the uniq command and then finally a pipe into `wc -l` to get a line count of 44 with my sample.

---
#### Redirects
`>` Is a `hard write` for a lack of better phrase, this outputs the stdout of the prepending command in a way that overwrites data. I.e. if writing to a file, this will overwrite all other data in the file.
`>>` in contrast is a soft write, it appends the stdout
`2>` redirects the stderr to the appended destination, often `/dev/null` when errors are to be ignored.
`2>&1` This sends stderr and stdout to the same destination. Useful when you want errors and stdout sent to the same log file

---
#### Tracing Commands
I have used `which` plenty to determine the full path of a given command. For example:
```
which python3
/usr/bin/python3
```

Type seems to have the same effect. Reading the man page, it can actually tell if something is a shell builtin, an alias and much more. Unlike the `which` command (which only looks for executable files in your `$PATH`), `type` evaluates the complete hierarchy of how the shell resolves commands

PATH is essentially the order in which the shell will search for executables that match your command (token passed to the shell by user)

---
#### Permanent ENV Vars
To permanently have a env var, you must add the following to the rc file of your shell:
```
bash = ~/.bashrc
export API_KEY="123abc"
source ~/.bashrc
```
after login, the variable will be available. `env` will print all available env vars.

---
### Boot Process
**Boot Process**

1. **Firmware**
    
    This is the first code that runs when the machine powers on. On modern systems this is usually **UEFI**; older systems often use **BIOS**.
    
    Its job is to initialize hardware enough to start booting: CPU, memory, disks, keyboard, display, etc. Then it looks for a bootable device and hands control to a bootloader.
    
2. **Bootloader**
    
    The bootloader’s job is to find and start the Linux kernel. Common Linux bootloaders include **GRUB** and **systemd-boot**.
    
    The bootloader usually lets you choose a kernel version, pass kernel parameters, or boot into recovery mode.
    
3. **Kernel**
    
    The Linux kernel is the core of the operating system. Once loaded, it initializes hardware drivers, memory management, process scheduling, filesystems, networking, and other low-level OS responsibilities.
    
    The kernel also mounts an initial temporary root filesystem, often called `initramfs` or `initrd`, which contains enough tools and drivers to find and mount the real root filesystem.
    
4. **init / systemd**
    
    After the kernel is ready, it starts the first userspace process. Historically this was called `init`; on most modern Linux distributions, it is **systemd**.
    
    This process has PID 1. Its job is to bring the rest of the system online: mount filesystems, start services, configure networking, start login prompts, and reach the desired system state.

When a Linux machine boots, firmware such as UEFI initializes hardware and finds a bootloader. The bootloader loads the Linux kernel and passes it any startup parameters. The kernel initializes core OS functions and mounts an initial filesystem so it can find the real root filesystem. Then it starts PID 1, usually systemd, which brings up services, networking, mounts, and login targets.

