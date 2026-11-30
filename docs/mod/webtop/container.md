---
url: /mod/webtop/container.md
---
# x webtop container

Manage the webtop container

## Examples

Create an ubuntu-kde desktop system container from a webtop image

```sh
x webtop container run ubuntu-kde
```

List all the webtop containers

```sh
x webtop container ps
```

Log into the x-webtop-40000 container and open a bash session

```sh
x webtop container bash x-webtop-40000
```

Stop the x-webtop-40000 container

```sh
x webtop container stop x-webtop-40000
```

Forcefully remove all webtop containers

```sh
x webtop container rmfa
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Forcefully remove all webtop containers |
| [x webtop container run](#x-webtop-container-run) | Create and run a new container from a webtop image |
| [x webtop container ps](#x-webtop-container-ps) | List all the webtop containers |
| [x webtop container stop](#x-webtop-container-stop) | Stop the webtop container |
| [x webtop container restart](#x-webtop-container-restart) | Restart the Webtop container. |
| [x webtop container start](#x-webtop-container-start) | Start the stopped Webtop container. |
| [x webtop container rm](#x-webtop-container-rm) | Remove the webtop container |
| [x webtop container pause](#x-webtop-container-pause) | Pause all processes within the webtop container |
| [x webtop container unpause](#x-webtop-container-unpause) | Resume the processes within the webtop container |
| [x webtop container bash](#x-webtop-container-bash) | Log into the webtop container and open a bash session |
| [x webtop container all](#x-webtop-container-all) | One-click to handle all webtop containers |


### x webtop container rmfa

Forcefully remove all webtop containers


- **Usage**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Create and run a new container from a webtop image


- **Examples**:

Create an ubuntu-kde desktop system container from a webtop image

```sh
x webtop container run ubuntu-kde
```

Create an ubuntu-kde container and set 007 as the suffix for the container

```sh
x webtop container run --name 007 ubuntu-kde
```

Create an ubuntu-kde container and set it to use port 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Usage**:

```sh
x webtop container|c run <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop image |


### x webtop container ps

List all the webtop containers


- **Usage**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output in CSV format |


### x webtop container stop

Stop the webtop container


- **Examples**:

Stop the container named x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Stop the container with the suffix name 40000

```sh
x webtop container stop 40000
```

Stop the container with ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Stop all webtop containers

```sh
x webtop container stop --all
```

- **Usage**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | container |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Stop all webtop containers |


### x webtop container stop --all

Stop all webtop containers


- **Usage**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Restart the Webtop container.


- **Examples**:

Restart the container named x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Restart the container with the suffix name 40000

```sh
x webtop container restart 40000
```

Restart the container with ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c restart <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | container |


### x webtop container start

Start the stopped Webtop container.


- **Examples**:

Start the container named x-webtop-40000

```sh
x webtop container start x-webtop-40000
```

Start the container with the suffix name 40000

```sh
x webtop container start 40000
```

Start the container with ID 1c574bbf68f1

```sh
x webtop container start --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c start <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | container |


### x webtop container rm

Remove the webtop container


- **Examples**:

Remove the container named x-webtop-40000

```sh
x webtop container rm x-webtop-40000
```

Remove the container with the suffix name 40000

```sh
x webtop container rm 40000
```

Remove the container with ID 1c574bbf68f1

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | container |


### x webtop container pause

Pause all processes within the webtop container


- **Examples**:

Pause all processes within the x-webtop-40000 container

```sh
x webtop container pause x-webtop-40000
```

Pause the processes inside the container with ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pause all processes within the webtop containers

```sh
x webtop container pause --all
```

- **Usage**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | container |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | all webtop containers |


### x webtop container pause --all

all webtop containers


- **Usage**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Resume the processes within the webtop container


- **Examples**:

Unpause all processes within the x-webtop-40000 container

```sh
x webtop container unpause x-webtop-40000
```

Unpause the processes inside the container with ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Unpause all processes within the webtop containers

```sh
x webtop container unpause --all
```

- **Usage**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | container |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | all webtop containers |


### x webtop container unpause --all

all webtop containers


- **Usage**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

Log into the webtop container and open a bash session


- **Examples**:

Log in to the x-webtop-40000 container and open a bash session

```sh
x webtop container bash x-webtop-40000
```

- **Usage**:

```sh
x webtop container|c bash <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | container |


### x webtop container all

One-click to handle all webtop containers


- **Examples**:

Halt all webtop containers

```sh
x webtop container all stop
```

Restart all the webtop containers

```sh
x webtop container all restart
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Halt all processes within the webtop containers |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Resume all processes within every webtop container |
| [x webtop container all start](#x-webtop-container-all-start) | Start all the webtop containers |
| [x webtop container all restart](#x-webtop-container-all-restart) | Restart all the webtop containers |
| [x webtop container all stop](#x-webtop-container-all-stop) | Halt all webtop containers |


### x webtop container all pause

Halt all processes within the webtop containers


- **Usage**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Resume all processes within every webtop container


- **Usage**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Start all the webtop containers


- **Usage**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Restart all the webtop containers


- **Usage**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Halt all webtop containers


- **Usage**:

```sh
x webtop container|c all stop
```