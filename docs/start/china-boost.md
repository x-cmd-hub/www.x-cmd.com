---
url: /start/china-boost.md
---

# China User Experience Optimization

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

To ensure domestic user experience, extensive work has been done:

::::ul
:::li Chinese-English Bilingual Support
In addition to logs, all help documents and demonstrations provide Chinese and English bilingual versions for easy understanding and use. Default language automatically switches based on environment language.

To facilitate troubleshooting, logs are uniformly recorded in English. Since solutions may involve multiple languages, using English logs ensures users can get more comprehensive search results when searching for problem solutions, regardless of which language they use, by pasting English logs, avoiding missing potential solutions.
:::

:::li China Mirror Acceleration
All released index metadata files are simultaneously published in China, ensuring faster download speeds for required resources.
:::

:::li Dual Platform Binary Package Release
Binary packages are published to GitHub internationally while also being published domestically to codeberg.org or NPM, ensuring Chinese users can also enjoy high-speed download experiences.
:::

:::li Resource Packaging and Hosting
For repackaged external resources, such as [tldr](/mod/tldr.md), China region mirrors are provided to further improve download speeds.
:::

:::li Convenient Mirror Source and Proxy Configuration Tools
Modules like [apt](/mod/apt.md), [apk](/mod/apk.md), [brew](/mod/brew.md) provide mirror subcommands for configuring domestic mirror sources (such as Tsinghua source), without manually modifying configuration files, simplifying the operation process. Additionally, proxy subcommands within modules can easily set application-specific proxies.
:::
::::

## How to Check if Experience Optimization is Enabled?

Generally, <u>experience optimization is automatically enabled during X-CMD installation by sensing network and current environment configurations</u>. If not enabled, it can be checked through the following methods.

::::ul
:::li Language Settings
**Help documents, data information, and completion items prioritize Chinese**: Driven by `lang` module

```sh
# View current preferred language
x lang get
# Set preferred language to Chinese
x lang use zh
```
:::

:::li Download Source Settings
**X-CMD binary packages, external information, and index source files enable domestic download mirrors**: Driven by `websrc` module

```sh
# View current download source
x websrc
# Set download source to domestic mirror
x websrc use cn
```
:::
::::

## We Are Still Working

Some software internal code pointing to download sources (such as Terraform plugin downloads) may have access issues. Although these can be solved by modifying source code and recompiling or making system-level certificate modifications and redirections, these methods are too invasive and therefore not currently adopted.

For example, [asdf](/mod/asdf.md) depends on github. In addition to setting the current shell environment proxy via `http_proxy`, users can also use the `x asdf proxy set` command to set asdf's proxy. In the future, when users use `x asdf`, x-cmd will automatically read the proxy configuration file and use asdf through the proxy.

## Welcome to Connect

There is still much room for improvement in China's software supply chain. Everyone is welcome to join the WeChat group to participate in discussions.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd User Exchange</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">Scan to add assistant, complete verification to join x-cmd user exchange group for sharing usage experience and best practices</td>
            <td class="table-border-right">x-cmd subscription account, regularly publishes new articles from x-cmd official website</td>
        </tr>
    </tbody>
</table>
