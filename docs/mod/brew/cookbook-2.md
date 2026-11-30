---
url: /mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Homebrew Download Statistics and Privacy Settings

## Obtaining Homebrew's Official Software Download Statistics

`x brew` supports viewing download and installation data for core Homebrew packages and cask software.

```sh
x brew analytics data
```

![x brew analytics data](/image/mod/brew.2_1.webp)

Additionally, it supports specifying the output format and the number of days to query. For example, to output the top 10 Homebrew cask software packages downloaded in the last 30 days in CSV format:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Disabling Homebrew's Analytics Tracking

Homebrew defaults to collecting usage data, such as software installation, uninstallation, and update actions, to optimize the software installation and user experience.

If you have concerns about this, you can run the following command to disable it:

```sh
x brew analytics off
```


---
[More] For more information about the brew module, please visit the x-cmd website - x-cmd.com/mod/brew

