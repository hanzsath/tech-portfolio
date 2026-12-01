---
title: Script without Shebang  
type: practical  
topic: shebang  
status: completed  
created: 2026-12-01  
tags:

- linux
    
- bash
    
- zsh
    
- interpreter
---
# 02 — Script without Shebang

> [!info] Related theory  
> [Shebang](../Shebang.md)

## Objective

Investigate how a script behaves without a shebang when executed directly or through different shell interpreters.

## Environment

- Host: lab01
- Working directory: `/root/project/moniter`
- Bash version: 5.2.21(1)-release
- Zsh version: 5.9

## Implementation

**File:** [02-without-shebang.sh](../scripts/02-without-shebang.sh)

```bash
echo "Testing without shebang"
echo "Bash version: ${BASH_VERSION:-Not Bash}"
echo "Zsh version: ${ZSH_VERSION:-Not Zsh}"
```

## Execution

```bash
ls -l 02-without-shebang.sh
./02-without-shebang.sh
bash 02-without-shebang.sh
zsh 02-without-shebang.sh
sh 02-without-shebang.sh
```

## Actual results

|Execution method|Bash version|Zsh version|
|---|---|---|
|Direct execution|Not Bash|Not Zsh|
|Bash|5.2.21(1)-release|Not Zsh|
|Zsh|Not Bash|5.9|
|sh|Not Bash|Not Zsh|

## Evidence

![02-without-shebang](assets/02-without-shebang.png)

## Additional investigation

```bash
echo "$BASH"
echo "$SHELL"
cat /etc/passwd | grep root
echo "$0"
```

The root account entry showed:

```text
root:x:0:0:root:/root:/bin/bash
```

This identifies `/bin/bash` as the configured login shell for the root account.
The configured login shell does not necessarily identify the currently running shell or the interpreter executing a script.

## Observations

- A script without a shebang can still execute through shell fallback behavior.
- Explicitly running the script with Bash selects Bash.
- Explicitly running the script with Zsh selects Zsh.
- Running the script with `sh` selects the system's sh interpreter.
- Direct execution did not expose either Bash or Zsh version variables.
- The exact fallback interpreter was not independently verified.

## Lessons learned

Without a shebang, direct execution does not reliably guarantee the intended interpreter.
A script containing Bash-specific syntax may behave differently or fail when interpreted by another shell.
Explicit interpreter selection improves predictability.

> [!success] Result  
> Successfully demonstrated how interpreter selection affects script execution.

## Navigation

- Parent: [Shebang](../Shebang.md)
- Previous: [01-with-shebang](01-with-shebang.md)
- Next: [03-invalid-interpreter](03-invalid-interpreter.md)
