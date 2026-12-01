---
title: Shebang
type: lab
topic: bash
status: completed
created: 2026-12-01
completed: 2026-12-01
tags:
  - linux
  - bash
  - shebang
  - scripting
---

# Shebang

> [!abstract] Overview
> A shebang is an interpreter directive placed at the beginning of a script. It tells the operating system which interpreter should execute the script during direct execution.

## 1. Objective

- Understand how Linux executes scripts.
- Understand interpreter selection.
- Understand executable permissions.
- Investigate scripts without a shebang.
- Identify invalid interpreter errors.
- Understand portable shebangs.

## 2. What is a shebang?

A shebang begins with the characters `#!`, followed by an interpreter path.

```bash
#!/bin/bash
```

- `#!` — Interpreter directive.
- `/bin/bash` — Interpreter path.

The shebang must appear on the first line of the script.

## 3. Why use a shebang?

A shebang provides predictable interpreter selection when executing a script directly.
Without it, the calling shell may use fallback behavior, potentially executing the script with an unintended interpreter.
This can cause compatibility problems when using interpreter-specific syntax.

## 4. How script execution works

```mermaid
flowchart TD
    A[Execute script] --> B[Linux kernel]
    B --> C{Valid shebang?}
    C -->|Yes| D[Load specified interpreter]
    D --> E[Execute script]
    C -->|Missing| F[Execution format error]
    F --> G[Possible shell fallback]
    C -->|Invalid interpreter path| H[Execution failure]
```

## 5. Common shebangs

| Shebang | Interpreter |
|---|---|
| `#!/bin/bash` | Bash |
| `#!/bin/sh` | System sh |
| `#!/bin/zsh` | Zsh |
| `#!/usr/bin/python3` | Python |
| `#!/usr/bin/env bash` | Bash located through PATH |

## 6. Execution methods

### Direct execution

```bash
chmod u+x script.sh
./script.sh
```

The kernel uses the interpreter specified in the shebang.

### Explicit interpreter execution

```bash
bash script.sh
```

Bash reads the script directly. The shebang is treated as a comment.
Executable permission on the script is not required for this method, but the script must be readable.

## 7. Fixed vs portable shebang

### Fixed interpreter

```bash
#!/bin/bash
```

Uses a specific interpreter path.

### Portable interpreter

```bash
#!/usr/bin/env bash
```

Uses PATH to locate Bash.

| Feature | Fixed | Portable |
|---|---|---|
| Interpreter location | Explicit | PATH lookup |
| Flexibility | Lower | Higher |
| PATH dependency | No | Yes |
| Predictability | Fixed path | Environment dependent |

## 8. Shell identification

| Command | Purpose |
|---|---|
| `echo "$0"` | Invocation name |
| `echo "$SHELL"` | Configured shell environment variable |
| `echo "$BASH_VERSION"` | Bash version |
| `echo "$ZSH_VERSION"` | Zsh version |
| `ps -p $$ -o comm=` | Shell process name |
| `readlink /proc/$$/exe` | Shell process executable |
| `getent passwd root` | Root account configuration |
| `readlink -f /bin/sh` | Resolve system sh |

The configured login shell, currently running shell and script interpreter are not necessarily the same.

## 9. Practical exercises

| Practical | Result |
|---|---|
| [01-with-shebang](practicals/01-with-shebang.md) | Passed |
| [02-without-shebang](practicals/02-without-shebang.md) | Passed |
| [03-invalid-interpreter](practicals/03-invalid-interpreter.md) | Passed |
| [04-portable-shebang](practicals/04-portable-shebang.md) | Passed |

## 10. Common problems

| Problem | Possible cause |
|---|---|
| Permission denied | Missing executable permission or another access restriction |
| Bad interpreter | Invalid or unavailable interpreter path |
| Unexpected syntax error | Incorrect interpreter |
| Command not found | Missing dependency or incorrect PATH |

## 11. Lessons learned

- A shebang specifies the intended interpreter during direct execution.
- Executable permissions and interpreter selection are separate mechanisms.
- Scripts without a shebang may still execute through shell fallback behavior.
- An invalid interpreter path prevents direct execution.
- Explicit Bash execution can bypass an invalid shebang.
- Portable shebangs depend on PATH.
- `$0` does not reliably identify the interpreter executable.

## 12. Application to my project

The Linux System Monitor will use Bash-specific features, including functions, arithmetic expansion, local variables and Bash error-handling options.
The proposed shebang is:

```bash
#!/usr/bin/env bash
```

This allows Bash to be located through PATH on different Linux environments.

## 13. References

- `man bash`
- `man env`
- `man execve`
- `man chmod`
- LabEx — Build a Linux System Monitor Using Bash

## 14. Related notes

- [Project Home](../README.md)
- [Bash strict mode](../02%20-%20Bash%20Strict%20Mode/Bash%20strict%20mode.md)
- [What am i want to know?](../What%20am%20i%20want%20to%20know%3F.md)