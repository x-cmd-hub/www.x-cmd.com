---
url: /mod/env.md
---
# x env

Manage packages, programming language runtimes, and CLI tools in the user environment, with support for multi-version switching, temporary usage, environment variable injection, and garbage collection


::: tip
Enter the `x env use` command to use the interactive app of the env module.
:::


## Examples

Use the interactive app to view and download packages

```sh
x env
```

List all available versions of node

```sh
x env ls -a node
```

Use the default version of node in the current shell's session

```sh
x env try node
```

Set up using default version of node in the current user environment

```sh
x env use node
```

Remove installed software using an interactive app

```sh
x env gc
```

Run the helloworld.js file using v18.12.0 node

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Introduction



The `env` module is built on the foundation of the `pkg` module (X's package management module). It is a tool for managing development environments and dependencies, designed to globally manage versions and environments of all software, plugins, and languages downloaded through `x`.



We've observed that most mainstream environment management tools are tailored to specific languages, such as node's nvm, Ruby's rvm, Python's pyenv, etc. Different languages require installing different tools, adding complexity and increasing the learning curve.



In this context, we've developed our own environment management module. Using `env`, developers can simultaneously manage multiple languages and software downloaded through `x`. It allows easy switching of environment configurations between different projects, ensuring isolation between projects, and facilitating the sharing of project dependencies.



In the implementation of the `env` module, we focused not only on referencing current mainstream environment management tools but also on how to achieve fast usage and switching of different versions in a non-global context, integrating with the `advise` and `tui` modules for a better user experience.



## Implementation of Global and Non-Global Environments



**Global Environment:**

We use symbolic links to ensure that the environment is used in the current and future sessions. You can use `x env use {candidate}` or `x env use {candidate}={version}` to use it.



**Non-Global Environments:**
1. The first type of non-global environment adds environment variables, effective only in the current session. You can use `x env try {candidate}` or `x env try {candidate}={version}` to use it.
2. The second non-global mode is specific to a project or file, only using a specific environment when executing that project or file. It employs recording and restoration. You can use `x env exec {candidate}={version} -- {command}` to use it.
3. Additionally, we provide a non-global way to inject environment variables into functions. You can use `x {candidate}` to use it.



## Other Similar Works (Categorized into Three Types)


- **No Privilege Needed, Installs in User Directory:**
   - Examples:
      1. `x-cmd`'s `pkg/env`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Advantages:
      1. No need for root or special privileges, improving system security significantly.
      2. Limited to the current user or even the current shell session, enhancing system stability.
      3. Allows the coexistence of multiple versions and software combinations.
   - Disadvantages:
      1. If multiple users are present, the same software needs to be installed separately for each user, occupying more storage. `pkg/env` can offer additional processes to achieve a certain degree of sharing while ensuring safety.
      2. Some software might experience performance or usability losses due to not relying on system libraries and specific systems.
      3. Compilation uses relative path dependencies, requiring adjustments for traditional dynamically linked library software, which might introduce unknown bugs.
   - Complementary Advantages to Scoop and Asdf:
      - Can be used in ash and dash, thus compatible with Alpine.
      - Optimized for downloading from China's networks.
      - Offers other special advantages when combined with other x-cmd modules.
   - Therefore, we introduced these two modules, allowing users to quickly install and use asdf and scoop, and we've included command completion.
      1. asdf - Click to see our efforts on the asdf module.
      2. scoop: It's worth mentioning that scoop is written in PowerShell. Users can install Windows-like software directly using the scoop module in WSL or gitbash.


- **Manager Itself Requires Privilege Installation, but Software Installation Does Not:**
  1. chocolatey
     - We provide the `choco` module, paying homage to the first Windows package manager I used (2016).
  2. nix, guix, brew:
     - Nix, Guix, and Brew are very successful and influential solutions, and x-cmd will continue to learn from them.
     - Enhanced user experience in the China region through the [proxy module](/mod/proxy.md).
     - Unified naming for common packages through the [install module](/install/.md) to alleviate concerns for cross-system developers.


- **System's Built-in Package Managers (Requires Privilege Installation):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - We plan to study these solutions. As mentioned earlier, we will assist users in using the [proxy module](/mod/proxy.md) and [install module](/install/.md) for a better experience.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env try](/mod/env/try.md) | Use the specified package temporarily in the current shell session. Powered by `x pkg try`. |
| [x env untry](/mod/env/untry.md) | Remove the specified package from the current shell session. Powered by `x pkg untry`. |
| [x env use](/mod/env/use.md) | Add the specified package to the user environment. Powered by `x pkg use`. |
| [x env unuse](/mod/env/unuse.md) | Remove the specified package from the user environment. Powered by `x pkg unuse`. |
| [x env upgrade](/mod/env/upgrade.md) | Upgrade packages in the user environment to the 'default' version. Powered by `x pkg upgrade`. |
| [x env boot](/mod/env/boot.md) | Inject corresponding environment variables into the specified pkg application. For example, JAVA_HOME of java |
| [x env unboot](/mod/env/unboot.md) | Clear the environment variables injected by the `env boot` command |
| [x env gc](/mod/env/gc.md) | Uninstalls the specified package (if any) without affecting active packages or dependencies, then removes orphaned packages to free disk space. |
| [x env --app](/mod/env/--app.md) | Use the interactive app to view and install packages |
| [x env ls](/mod/env/ls.md) | List candidate version in use or available |
| [x env ll](/mod/env/ll.md) | Display all software packages and their classifications |
| [x env la](/mod/env/la.md) | List all available versions for the specified package |
| [x env depend](/mod/env/depend.md) | Check package dependencies |
| [x env which](/mod/env/which.md) | Display path of Show the path of installed commands |
| [x env exec](/mod/env/exec.md) | Run the executable file using the specified pkg application |
| [x env var](/mod/env/var.md) | Backup or recover environment |
