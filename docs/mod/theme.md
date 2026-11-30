---
url: /mod/theme.md
---
# x theme

Use command line prompt theme, Globally manage the display style of all x related interactive compoments.

If you want to view more themes online, please visit https://x-cmd.com/theme/


::: tip
The variable `___X_CMD_THEME_RELOAD_DISABLE` controls whether the theme is loaded
:::


## Examples

Open theme preview client to choose theme

```sh
x theme
```

View the currently used theme settings.

```sh
x theme current
```

Use and set 'robby' theme as prompt theme

```sh
x theme use robby
```

Try to use festival emoji in the current theme

```sh
x theme feature try emoji -t festival
```

Set the global theme feature to enable transient features by default

```sh
x theme feature use transient_enable always
```

Set the global theme feature to disable transient features by default

```sh
x theme feature use transient_enable never
```
## Introduction



The `theme` module is used to globally manage the display style of all `x` related widgets. Similar to the compatibility of x-cmd, `theme` can be used for ash, dash, bash, and zsh. 



The themes set in `theme` not only affect the display of the command prompt, but also affect the color scheme of the interactive widgets provided by x-cmd, such as the color scheme of the commonly used table widget in x-cmd, which will be adjusted as the `theme` theme color changes.



There are already many good solutions for enhancing command line display, such as oh-my-zsh, oh-my-bash, and zinit. 



In the process of implementing the `theme` module, in addition to trying our best to catch up with the above-mentioned predecessors in terms of functionality, we are most concerned about how the `theme` module can perceive the environment in order to achieve adjustments and provide the best user experience.



In terms of performance, we have already discovered the efficiency issues when using **MSYS** on Windows (such as git-for-windows), and have made adjustments and adaptations.



## Attempts in Environment Perception and Adaptation


1. Automatic line wrapping in long path environment - When the current path to be displayed is very long, the Prompt will automatically break into multiple lines to ensure the visibility and comfort of inputting commands.
2. Perceive whether it is vscode, gnome (the system terminal with the default deep red background in Ubuntu), or apple terminal, and change the theme of the command line accordingly.
3. Use htag (host tag) to mark whether the local server is in the production environment or the development environment. For more details, please refer to htag `x htag --help`, and provide reminders for important production environments.
4. Perceive whether the terminal supports 8 colors, 256 colors, or true colors, and automatically adjust the colors.
5. Show or hide information based on the type of project folder (git? node? python?).



## Themes and `l`



The above-mentioned environment perception features are not provided by all current theme schemes. The most complete default theme scheme that currently provides these features is `l`.



Regarding the design of the official `l` series themes, the design priorities are:
1. Command interaction experience (assisting in quickly inputting correct commands, clearly obtaining command results and completion status).
2. Survivability in various default terminals (designed with the system's 8 colors to simplify the effects and reduce the impact on system performance).
3. Comfort for long-term use takes priority over visual effects.



## Custom Themes



We have considered configurability, but since we are still observing and adjusting, we recommend users to use the provided themes first. We provide three design options for users who want to customize their themes:
1. Customize the color scheme based on a theme using environment variables.
2. Customize the widget display by re-implementing certain functions based on a theme.
3. Redefine theme functions and create a new theme, but the official theme widget functions can be reused.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x theme ls](/mod/theme/ls.md) | List all theme |
| [x theme use](/mod/theme/use.md) | Using the command line prompt theme globally |
| [x theme unuse](/mod/theme/unuse.md) | Unset theme |
| [x theme try](/mod/theme/try.md) | Try theme in the current session |
| [x theme untry](/mod/theme/untry.md) | Cancel setting theme in 'try' command |
| [x theme update](/mod/theme/update.md) | Update theme resource pack |
| [x theme font](/mod/theme/font.md) | Using font module to download fonts |
| [x theme current](/mod/theme/current.md) | Display the currently used prompt theme |
| [x theme feature](/mod/theme/feature.md) | Manage features of the current theme |
| [x theme statusline](/mod/theme/statusline.md) | Manage the status line component for Claude Code |
