---

title: Portable Shebang  
type: practical  
topic: shebang  
status: completed  
created: 2026-12-01  
tags:

- linux
    
- bash
    
- portability
    
- environment
    

---
# 04 — Portable Shebang

> [!info] Related theory  
> [Shebang](../Shebang.md)

## Objective

Understand how `/usr/bin/env` can locate the Bash interpreter through the PATH environment variable.

## Environment

- Host: lab01
- Working directory: `/root/project/moniter`
- Interpreter: Bash
- Bash version: 5.2.21(1)-release

## Implementation

**File:** [04-portable-shebang.sh](../scripts/04-portable-shebang.sh)

```bash
#!/usr/bin/env bash

echo "Running with Bash"
echo "$BASH_VERSION"
```

## Execution

```bash
chmod u+x 04-portable-shebang.sh
./04-portable-shebang.sh
```

## Actual output

```bash
Running with Bash
5.2.21(1)-release
```

## Evidence

![04-portable-shebang](assets/04-portable-shebang.png)

## How it works

When the script is executed directly, Linux starts `/usr/bin/env` with `bash` as an argument.
The env command searches the directories listed in PATH for the Bash executable and executes it.

## Comparison

|Feature|Fixed shebang|Portable shebang|
|---|---|---|
|Syntax|`#!/bin/bash`|`#!/usr/bin/env bash`|
|Interpreter selection|Fixed path|PATH lookup|
|PATH dependency|No lookup required|Required|
|Flexibility|Lower|Higher|
|Interpreter predictability|Fixed location|Depends on PATH|

## Observations

- The script executed successfully.
- Bash was located through the environment.
- The Bash version was printed correctly.
- The interpreter path does not need to be hardcoded to `/bin/bash`.

## Limitations

- `/usr/bin/env` must exist.
- Bash must be available in PATH.
- A modified PATH may select a different Bash installation.

## Lessons learned

A portable shebang can improve script compatibility across environments where Bash is installed in different locations.
However, a fixed interpreter path may be preferable when a controlled environment requires predictable interpreter selection.

## Application to my project

Consider using `#!/usr/bin/env bash` for the Linux System Monitor to support multiple Linux environments.

> [!success] Result  
> Successfully executed a script using a portable Bash shebang.

## Navigation

- Parent: [Shebang](../Shebang.md)
- Previous: [03-invalid-interpreter](03-invalid-interpreter.md)
- Next topic: [Bash strict mode](../../02%20-%20Bash%20Strict%20Mode/Bash%20strict%20mode.md)

