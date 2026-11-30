---
url: /mod/tee.md
---
# x tee

Execute command and write its output to both stdout and file.

Unlike traditional pipe tee, this preserves the command's exit code

and environment variable changes by using named pipe technique.

## Examples

Example: Build and log (preserves exit code for CI checks)

```sh
x tee output.txt -- make build
```

Example: Deploy with logging (exit code available on failure)

```sh
x tee deploy.log -- ./deploy.sh
```

Example: Run tests and save results (keeps failure status)

```sh
x tee results.txt -- pytest tests/
```

Example: Multiple commands (use eval to wrap shell operators)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Example: Capture both stdout and stderr to file

```sh
x tee /tmp/build.log -- make 2>&1
```

## Usage

```sh
x tee
```