---
url: /mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - Get Local IP Address and Network Information

## Get Local Network and Public IP Addresses

Different operating systems use different commands to obtain local IP address information, and in some cases, you may even need to install additional tools using package managers.

To simplify this process, `x-cmd` provides the `x ip` command to help users get a consistent experience across all operating systems.

::::ul
::: li Run `x ip`

```sh
x ip
```

:::
::: li ![x ip](/image/mod/ip.1_1.webp)
:::
::::

After running this command, it will automatically detect and display your current local network IP address and public IP address for quick viewing and network status confirmation.

::: tip
This command automatically detects the current network environment without manual configuration or installing additional tools.
:::

## Get Geolocation of Public IP

`x ip` supports getting the geographical location of a specified IP address through the `ipinfo.io` service.

Running the following command will display the geolocation data of your machine's public IP, such as country, city, etc.

::::ul
::: li Geolocation for your public IP

```sh
x ip geolite
```

:::
::::

Additionally, you can query the location information of any other IP address to analyze the geographical distribution of network connections.

::::ul
::: li Geolocation for a specific IP

```sh
x ip geolite 8.8.8.8
x ip geolite 185.199.108.153
```

:::
::::

::: tip
Common public DNS server IPs can also be used to test the geolocation query service, such as Google's `8.8.8.8` and GitHub's `185.199.108.153`.
:::

## List Active Hosts on the Same Network

`x ip` provides a simple IP scanning function to help you quickly detect active hosts on the same local network.

For example, running the following command will scan all active hosts within the `192.168.89.0/24` subnet and display their IP addresses, suitable for device discovery and network troubleshooting within the local network.

::::ul
::: li Scan active hosts on the LAN

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/image/mod/ip.1_2.webp)
:::
::::

::: tip
The local network scanning function is suitable for common `/24` subnets. To scan other networks, please adjust the parameters according to your actual network configuration.
:::

---
[More] To learn more about the ip module, please visit x-cmd official website - x-cmd.com/mod/ip
