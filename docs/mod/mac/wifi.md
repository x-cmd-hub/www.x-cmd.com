---
url: /mod/mac/wifi.md
---
# x mac wifi

Wi-Fi Management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Scan all the wifi interfaces and nearby available wifi networks |
| [x mac wifi status](#x-mac-wifi-status) | Get Wi-Fi status |
| [x mac wifi enable](#x-mac-wifi-enable) | Enable wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | Disable wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | Connect to the designated wifi network |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Managed Preferred/Remembered wifi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Manage Wi-Fi network proxy settings |


### x mac wifi scan

Scan all the wifi interfaces and nearby available wifi networks


- **Usage**:

```sh
x mac wifi scan
```

### x mac wifi status

Get Wi-Fi status


- **Usage**:

```sh
x mac wifi status
```

### x mac wifi enable

Enable wifi


- **Usage**:

```sh
x mac wifi enable
```

### x mac wifi disable

Disable wifi


- **Usage**:

```sh
x mac wifi disable
```

### x mac wifi connect

Connect to the designated wifi network


- **Usage**:

```sh
x mac wifi connect <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | wifi name |
| `#2` | wifi password |


### x mac wifi prefer

Managed Preferred/Remembered wifi


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | List Preferred/Remembered wifi |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Forget Preferred/Remembered wifi |


### x mac wifi prefer ls

List Preferred/Remembered wifi


- **Usage**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Forget Preferred/Remembered wifi


- **Usage**:

```sh
x mac wifi prefer forget <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | wifi name |


### x mac wifi proxy

Manage Wi-Fi network proxy settings


- **Examples**:

View the current Wi-Fi network proxy status

```sh
x mac wifi proxy
```

Enable the Wi-Fi network proxy and set the proxy to 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Enable the Wi-Fi network proxy and set the proxy to 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

Disable the Wi-Fi network proxy

```sh
x mac wifi proxy disable
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | View the current Wi-Fi network proxy status |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Enable Wi-Fi network proxy and set the proxy server and port |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Disable Wi-Fi network proxy |


### x mac wifi proxy status

View the current Wi-Fi network proxy status


- **Usage**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Enable Wi-Fi network proxy and set the proxy server and port


- **Usage**:

```sh
x mac wifi proxy enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The proxy server and port should be in the format &lt;server ip&gt;:&lt;port&gt;, or just &lt;port&gt; |


### x mac wifi proxy disable

Disable Wi-Fi network proxy


- **Usage**:

```sh
x mac wifi proxy disable
```