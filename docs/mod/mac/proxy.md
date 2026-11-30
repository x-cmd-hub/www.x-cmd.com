---
url: /mod/mac/proxy.md
---
# x mac proxy

Manage Wi-Fi network proxy settings. Shortcut for 'x mac wifi proxy'.

## Examples

View the current Wi-Fi network proxy status

```sh
m proxy
```

Enable the Wi-Fi network proxy and set the proxy to 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

Enable the Wi-Fi network proxy and set the proxy to 127.0.0.1:8080

```sh
m proxy enable 8080
```

Disable the Wi-Fi network proxy

```sh
m proxy disable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | View the current Wi-Fi network proxy status |
| [x mac proxy enable](#x-mac-proxy-enable) | Enable Wi-Fi network proxy and set the proxy server and port |
| [x mac proxy disable](#x-mac-proxy-disable) | Disable Wi-Fi network proxy |


### x mac proxy status

View the current Wi-Fi network proxy status


- **Usage**:

```sh
x mac proxy status
```

### x mac proxy enable

Enable Wi-Fi network proxy and set the proxy server and port


- **Usage**:

```sh
x mac proxy enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The proxy server and port should be in the format &lt;server ip&gt;:&lt;port&gt;, or just &lt;port&gt; |


### x mac proxy disable

Disable Wi-Fi network proxy


- **Usage**:

```sh
x mac proxy disable
```