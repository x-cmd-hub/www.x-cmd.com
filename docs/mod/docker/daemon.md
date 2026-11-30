---
url: /mod/docker/daemon.md
---
# x docker daemon

Manages the Docker daemon, allowing configuration of proxies, registry sources, and restarts.


::: info
This command modifies the /etc/docker/daemon.json file to configure the docker daemon, so it uses the sudo module to run.
:::


## Examples

Set the docker mirror to "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

View the configuration mirror

```sh
x docker daemon mirror info
```

Set the daemon proxy to 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Unset daemon proxy

```sh
x docker daemon proxy unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | This module modifies the registry source by editing the `/etc/docker/daemon.json` file; a restart is required for the changes to take effect. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | Manage docker daemon proxy configuration |
| [x docker daemon restart](#x-docker-daemon-restart) | Restarting the Docker daemon is a high-stakes maneuver; any running or paused containers will be brought down. |


### x docker daemon mirror

This module modifies the registry source by editing the `/etc/docker/daemon.json` file; a restart is required for the changes to take effect.


- **Examples**:

Set the docker mirror to "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Unset mirror

```sh
x docker daemon mirror unset
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | Set mirror |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | Unset mirror |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | View the configuration mirror |


### x docker daemon mirror set

Set mirror


- **Examples**:

Set the docker mirror to "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Usage**:

```sh
x docker daemon|d mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Mirror path |


### x docker daemon mirror unset

Unset mirror


- **Usage**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

View the configuration mirror


- **Usage**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

Manage docker daemon proxy configuration


- **Examples**:

Set the daemon proxy to 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Unset daemon proxy

```sh
x docker daemon proxy unset
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | Set daemon proxy |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | Unset daemon proxy |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | View the daemon proxy configuration |


### x docker daemon proxy set

Set daemon proxy


- **Examples**:

Set the daemon proxy to 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Usage**:

```sh
x docker daemon|d proxy set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | proxy path |


### x docker daemon proxy unset

Unset daemon proxy


- **Usage**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

View the daemon proxy configuration


- **Usage**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Restarting the Docker daemon is a high-stakes maneuver; any running or paused containers will be brought down.


- **Usage**:

```sh
x docker daemon|d restart
```