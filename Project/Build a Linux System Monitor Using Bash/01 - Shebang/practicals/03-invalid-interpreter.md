---

title: Invalid Shebang Interpreter  
type: practical  
topic: shebang  
status: completed  
created: 2026-12-01  
tags:

- linux
    
- bash
    
- shebang
    
- troubleshooting
    

---
# 03 — Invalid Interpreter

> [!info] Related theory  
> [Shebang](../Shebang.md)

## Objective

Understand what happens when a script specifies an interpreter that does not exist.

## Environment

- Host: lab01
- Working directory: `/root/project/moniter`
- Intended interpreter: `/nonexistent/bash`

## Implementation

**File:** [03-invalid-interpreter.sh](../scripts/03-invalid-interpreter.sh)

```bash
#!/nonexistent/bash

echo "Can you execute me?"
```

## Execution

### Check file permissions

```bash
ls -l 03-invalid-interpreter.sh
```

### Add executable permission

```bash
chmod u+x 03-invalid-interpreter.sh
```

### Direct execution

```bash
./03-invalid-interpreter.sh
```

## Actual output

```bash
zsh: ./03-invalid-interpreter.sh: bad interpreter: /nonexistent/bash: no such file or directory
```

## Troubleshooting

Execute the script by explicitly selecting Bash.

```bash
bash 03-invalid-interpreter.sh
```

### Actual output

```text
Can you execute me?
```

## Evidence

![03-invalid-interpreter](assets/03-invalid-interpreter.png)

## Root cause

The interpreter path specified in the shebang does not exist.
During direct execution, Linux attempts to locate the interpreter specified in the first line of the script.
Because `/nonexistent/bash` does not exist, execution fails.
When Bash is explicitly invoked, it reads the script itself and treats the shebang line as a comment.

## Observations

- Executable permission alone does not guarantee successful execution.
- The interpreter specified in the shebang must exist.
- Direct execution failed with a bad interpreter error.
- Explicit Bash execution succeeded despite the invalid shebang.

## Lessons learned

Always verify that the interpreter specified in a shebang is available on the target system.
A bad interpreter error can indicate an invalid interpreter path rather than a problem with the script's main logic.

> [!success] Result  
> Successfully reproduced and explained an invalid interpreter error.

## Navigation

- Parent: [Shebang](../Shebang.md)
- Previous: [02-without-shebang](02-without-shebang.md)
- Next: [04-portable-shebang](04-portable-shebang.md)