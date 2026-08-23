# Shell Scripting and Automation

## Why This Matters

Shell scripting is where Linux fluency becomes leverage. Interviewers often care less about perfect syntax and more about safe, readable automation.

## What To Know

- Script structure and shebangs
- Variables, quoting, arrays
- Conditionals and loops
- Exit codes and error handling
- Functions
- Reading arguments
- Idempotency
- Dry runs and logging
- When to use Bash vs Python or another language

## Commands To Practice

- `bash`, `shellcheck`
- `set -euo pipefail`
- `test`, `[ ]`, `[[ ]]`
- `xargs`
- `trap`
- `date`
- `mktemp`

## Interview Signals

- Quotes variables by default.
- Handles failure paths deliberately.
- Writes scripts that can be rerun safely.
- Explains tradeoffs instead of turning every problem into Bash.

## Practice Challenges

- Write a script that archives old log files.
- Write a script that checks whether a service is running.
- Write a script that creates users from a CSV file.
- Explain why `for file in $(ls)` is fragile.

## Notes

