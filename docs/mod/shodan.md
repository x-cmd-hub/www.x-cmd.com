---
url: /mod/shodan.md
---
# x shodan

The shodan command-line interface is powered by x-cmd, mainly using posix shell, awk and curl.


::: tip
- Get shodan api key: https://account.shodan.io/
- Interactive env use `x shodan init` to initialize configuration. The configure will be saved locally.
- Run command `x shodan --cfg key=<apikey>` to add access apikey.
:::


## Examples

Retrieve port information for the IP addresses 8.8.8.8 and 1.1.1.1 on ports 53/dns-udp and 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Find the IP addresses for the provided hostnames google.com and facebook.com

```sh
x shodan dns res google.com facebook.com
```

Download information for hosts with port 22

```sh
x shodan host download port:22
```

Open Shodan's website in a browser and search for relevant information about  8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Crawl the Internet for a 443 port and https protocol using Shodan

```sh
x shodan scan add --protocol https --port 443
```

Open Shodan's website in a browser and search for relevant information about  8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Use Shodan to search for baidu.com and filter the results by the facet (dimension) "80"

```sh
x shodan search --facet 80 baidu.com
```

Find the IP addresses for the provided hostnames google.com and facebook.com

```sh
x shodan dns res google.com facebook.com
```

Ping queries to target hosts 8.8.8.8 and 4.4.4.4 from multiple geographical locations

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

DNS queries to the target host google.com from multiple geographical locations

```sh
x shodan geo dns google.com
```

Intertactive UI for viewing the details for a network alert

```sh
x shodan alert ls
```

Display data with termini table

```sh
x shodan alert trigger ll
```

Add the specified trigger to the specified &lt;Alert ID&gt;. This trigger will monitor port 22 of the target host 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Use Shodan to download some data related to Apple. (The default is the x_shodan_data.json file.)

```sh
x shodan download --limit 10 apple
```

Extract port information from the downloaded data and output the results in CSV format.

```sh
x shodan host csv -f x_shodan_data.json port
```

Listed US entities

```sh
x shodan entitydb ls
```

Search for information about GOOGL Inc. in the network database

```sh
x shodan entitydb search GOOGL
```

Get the number of searches each month with the search criteria being port 22

```sh
x shodan trend search port:22
```

Return a list of facets that can be used to get a breakdown of the top values for a property.

```sh
x shodan trend facets
```

LSearch for queries related to 80

```sh
x shodan query search 80
```

Get current IP

```sh
x shodan ip
```

ping 8.8.8.8

```sh
x shodan ping 8.8.8.8
```
## Introduction







### About Shodan



Shodan is a search engine, but instead of searching web pages, it searches for devices and systems connected to the internet (such as computers, servers, routers, webcams, traffic lights, smart home devices, and much more). You can think of it as the "Google" of the internet of things, but instead of websites, it focuses on devices.



Here are some of Shodan's key features:


- It reveals information about connected devices. Shodan can tell you a device's location, IP address, operating system, open ports, services it's running, and even who's running it.
- It can be used to discover security vulnerabilities. Hackers can use Shodan to find devices that are misconfigured or have known vulnerabilities, but security researchers and companies can also use it to identify and fix vulnerabilities in their own systems.
- It can provide insights into internet-connected trends. Researchers and businesses can use Shodan to track the popularity of certain types of devices, where they're located, and how they're being used.



Shodan provides a rich [API](https://developer.shodan.io/api) and [SDKs](https://developer.shodan.io/api/clients) in various languages, making it ideal for further development and use.



## Official Shodan CLI Implemented in Python



The official Shodan CLI is implemented in Python, and users can install it via pip following the [official installation instructions](https://help.shodan.io/command-line-interface/0-installation).



x-cmd also provides this package, and users can use the official Python version of `shodan` by simply running `x env use shodan` or `x env try shodan`. x-cmd will automatically prepare and manage the required Python environment, so users do not need to install Python themselves.



### Goals and Advantages of this Module



This module is a Shodan CLI implemented using POSIX shell, awk, and curl. It is lightweight (no need for Python, Node, etc. language runtimes), transparent, and easy to extend.



Leveraging the rich ecosystem of modules/packages in x-cmd, we are actively trying to integrate this module with other modules to achieve:


- Integration with data sources from OSV, CVE, CPE, CWE, etc.
- Generation of richer and more interactive Shodan reports.
- Leveraging the analytical and automation capabilities of LLMs to help users understand Shodan data more deeply.
- And more ...

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan alert](/mod/shodan/alert.md) | Alert management |
| [x shodan dns](/mod/shodan/dns.md) | View and search domain information |
| [x shodan entitydb](/mod/shodan/entitydb.md) | Query information for listed US entities |
| [x shodan geo](/mod/shodan/geo.md) | Pinging or sending DNS requests from cloud servers located in different geographical regions. |
| [x shodan trend](/mod/shodan/trend.md) | Shodan Trends provides a month-to-month breakdown of Shodan historical results |
| [x shodan host](/mod/shodan/host.md) | View and search domain information |
| [x shodan notifier](/mod/shodan/notifier.md) | notifier Management |
| [x shodan httpheader](/mod/shodan/httpheader.md) | View the request header information for the Shodan API |
| [x shodan info](/mod/shodan/info.md) | View the current account's API credit usage information |
| [x shodan internetdb](/mod/shodan/internetdb.md) | Look up information for a given IP address in Shodan's network database |
| [x shodan ip](/mod/shodan/ip.md) | get current ip |
| [x shodan ping](/mod/shodan/ping.md) | Ping target host from multiple geographic locations |
| [x shodan open](/mod/shodan/open.md) | Open Shodan's website in a browser and search for relevant information |
| [x shodan --](/mod/shodan/--.md) | shortcut for 'x shodan host search' |
| [x shodan count](/mod/shodan/count.md) | shortcut for 'x shodan host count' |
| [x shodan init](/mod/shodan/init.md) | Initialize cfg configuration |
| [x shodan profile](/mod/shodan/profile.md) | View the current account status |
| [x shodan stream](/mod/shodan/stream.md) | TODO |
| [x shodan scan](/mod/shodan/scan.md) | Scan Management |
| [x shodan cve](/mod/shodan/cve.md) | Check if a specific product has a vulnerability attached |
| [x shodan cpe](/mod/shodan/cpe.md) | retrieve a CPE 2.3 dictionary based on a specified product. |
| [x shodan query](/mod/shodan/query.md) | Query Search |
| [x shodan ddgo](/mod/shodan/ddgo.md) | Search software related information from shodan offical website by using DuckDuckGo |
| [x shodan ddai](/mod/shodan/ddai.md) | Summarize content list about shodan software using DuckDuckGo and AI module |
| [x shodan cfg](/mod/shodan/cfg.md) | use cfg |
