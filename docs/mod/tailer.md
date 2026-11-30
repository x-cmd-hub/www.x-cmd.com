---
url: /mod/tailer.md
---
# x tailer

Message queue framework for Agents.



Supports multi-writer single-reader mode for A2A (Agent to Agent) messaging.


::: tip Use run to start listener, use send to send messages.
Set ___X_CMD_TAILER_HANDLE env var to customize message handler.
:::


## Examples

Example: Start message queue listener

```sh
x tailer run /tmp/mq
```

Example: Send message to queue

```sh
x tailer send /tmp/mq "hello world"
```

Example: Set GC threshold to 20000 messages

```sh
x tailer run --gc 20000 /tmp/mq
```

Example: Query pending message count

```sh
x tailer pending /tmp/mq
```

Example: Subscribe mymq queue to subscription directory

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Example: One-time subscription, auto-unsubscribe after publish

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Example: Unsubscribe mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Example: Publish message to all subscribers

```sh
x tailer pub /tmp/subscriptions
```

Example: Publish to one-time subscribers

```sh
x tailer pub --once /tmp/subscriptions
```

Example: Test throughput and latency with 10000 messages

```sh
x tailer test --count 10000
```

Example: Run sender in Docker container for testing

```sh
x tailer test --docker 10000
```

Example: Test with bash:3 image and sh shell

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tailer run](/mod/tailer/run.md) | Start message queue listener, continuously read and process messages |
| [x tailer send](/mod/tailer/send.md) | Send message to the queue |
| [x tailer pending](/mod/tailer/pending.md) | Query the number of pending messages in the queue |
| [x tailer stop](/mod/tailer/stop.md) | Stop a running message queue listener |
| [x tailer sub](/mod/tailer/sub.md) | Subscribe a message queue |
| [x tailer unsub](/mod/tailer/unsub.md) | Unsubscribe a message queue |
| [x tailer pub](/mod/tailer/pub.md) | Publish message to all subscribers |
| [x tailer test](/mod/tailer/test.md) | Test tailer throughput and latency performance |
| [x tailer sublist](/mod/tailer/sublist.md) | List all subscribers |
| [x tailer service](/mod/tailer/service.md) | Manage Gateway Service |
