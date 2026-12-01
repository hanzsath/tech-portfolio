---
title: Script with Shebang
type: practical  
topic: shebang  
status: completed 
created: 2026-12-01 
tags:

- linux
- bash
- shebang

---
# 01 — Script with Shebang

> [!info] Related theory  
> [Shebang](../Shebang.md)

## Objective

Understand how a shebang specifies the interpreter used to execute a Linux script.

## Environment

- Host: lab01
- Working directory: `/root/project/moniter`
- Interpreter: Bash
- Bash version: 5.2.21(1)-release

## Implementation

**File:** [01-with-shebang.sh](../scripts/01-with-shebang.sh)

```bash
#!/bin/bash

echo "Hello Linux"
echo "Bash version: $BASH_VERSION"
echo "Current interpreter: $0"
```

## Execution

```bash
ls -l 01-with-shebang.sh
./01-with-shebang.sh
```

## Actual output

```text
Hello Linux
Bash version: 5.2.21(1)-release
Current interpreter: ./01-with-shebang.sh
```

## Evidence

![01-with-shebang](assets/01-with-shebang.png)

## Observations

- The script has executable permissions (`-rwxr-xr-x`).
- The shebang specifies `/bin/bash` as the interpreter.
- The script executes successfully using its relative path.
- `$BASH_VERSION` confirms that Bash is executing the script.
- `$0` displays the script invocation name, not the interpreter executable.

## Lessons learned

The shebang determines which interpreter Linux should use during direct script execution. Executable permissions allow the script to be executed directly.
These are two separate mechanisms.

> [!success] Result  
> The script executed successfully using Bash.

## Navigation

- Parent: [Shebang](../Shebang.md)
- Next: [02-without-shebang](02-without-shebang.md)