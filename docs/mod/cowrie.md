---
url: /mod/cowrie.md
---
# x cowrie

The cowrie module, built on Docker, provides a streamlined way to launch and manage cowrie, making it easy for users to set up and test their own honeypot environments.

Cowrie (https://github.com/cowrie/cowrie) is an open-source interactive honeypot project. It simulates a real SSH and Telnet service environment, allowing attackers to freely roam within the honeypot, recording all their actions for later analysis of their attack patterns and collection of malicious code.

## Examples

Create and run a cowrie container using the default configuration

```sh
x cowrie run
```

Create and start a Cowrie container named 'test'

```sh
x cowrie run --name test
```

Connect to the cowrie container running on port 2223 using ssh

```sh
x cowrie test
```

Show the running logs of the cowrie container

```sh
x cowrie log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cowrie run](/mod/cowrie/run.md) | Create and run the cowrie container |
| [x cowrie test](/mod/cowrie/test.md) | Connecting to the running Cowrie container using ssh |
| [x cowrie log](/mod/cowrie/log.md) | Show the running logs of the cowrie container |
| [x cowrie status](/mod/cowrie/status.md) | Show the status of the cowrie container |
| [x cowrie stop](/mod/cowrie/stop.md) | Stop cowrie container |
| [x cowrie restart](/mod/cowrie/restart.md) | Restart cowrie container |
