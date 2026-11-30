---
url: /mod/tailer/test.md
---
# x tailer test

Test tailer throughput and latency performance

## Examples

Example: Default test with 10000 messages

```sh
x tailer test
```

Example: Test 50000 messages

```sh
x tailer test --count 50000
```

Example: Set GC threshold to 20000 messages

```sh
x tailer test --gc 20000
```

Example: Set batch write size to 500 messages

```sh
x tailer test --batch-size 500
```

Example: Use /tmp/tailer_test as test directory

```sh
x tailer test --dir /tmp/tailer_test
```

Example: Run sender in Docker container

```sh
x tailer test --docker
```

Example: Test with bash:3 image

```sh
x tailer test --docker --docker-image bash:3
```

Example: Test with bash:3 image and bash shell

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Usage

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--count` |  | Number of messages to send, default 10000 |
| `--dir` |  | Test directory path, default ./.tmp |
| `--batch-size` |  | Batch size for writing to latency file, default 1000 |
| `--gc` |  | Queue GC threshold, rotate queue file after processing this many messages, default 10000 |
| `--docker-image` |  | Docker image name, default ubuntu |
| `--docker-shell` |  | Shell to use in Docker container, default bash |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--docker` | Run sender in Docker container |
