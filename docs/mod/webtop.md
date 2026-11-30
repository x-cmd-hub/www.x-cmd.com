---
url: /mod/webtop.md
---
# x webtop

The webtop module is a wrapper built on Docker commands that provides advanced management features for the linuxserver/webtop image. It aims to simplify how users interact with and manage the linuxserver/webtop image.

linuxserver/webtop is a series of Linux-based Docker images built and maintained by the linuxserver.io community, enabling users to seamlessly access the container's desktop environment through a browser.


::: tip
- The interactive environment has a default alias set as `alias xwt='x webtop'`.
- The administrator username inside the webtop container is "abc," and by default, using sudo privileges does not require a password.
- By default, the container only allows access from users on localhost, and other hosts cannot directly access it via `http://<IP>:<PORT>`.
- linuxServer.io/webtop documentation: https://docs.linuxserver.io/images/docker-webtop/
:::


## Examples

Create an ubuntu-kde desktop system container from a webtop image

```sh
x webtop run ubuntu-kde
```

Create an arch-xfce desktop system container from a webtop image

```sh
x webtop run arch-xfce
```

List all the webtop containers

```sh
x webtop ps
```

Open the desktop environment of the webtop container in your browser

```sh
x webtop open
```

Log into the x-webtop-40000 container and open a bash session

```sh
x webtop bash x-webtop-40000
```

Stop the x-webtop-40000 container

```sh
x webtop stop x-webtop-40000
```

Delete the HOME directory mapping of the x-webtop-40000 container

```sh
x webtop home rm x-webtop-40000
```

Forcefully remove all webtop containers

```sh
x webtop container rmfa
```

Initialize the webtop module configuration.

```sh
x webtop init
```
# Webtop Module Introduction



The Webtop module simplifies the deployment and use of Webtop by integrating the open-source remote Linux desktop solution, Kasm, with the `linuxserver/webtop` container image provided by LinuxServer.



This module is specifically optimized for Chinese/Korean/Japanese users and offers enhanced features for a better user experience.



## Designed Use Cases


- Easily experience various Linux distributions and desktop environments locally.
- Utilize a browser as the primary work tool within a containerized desktop environment.



## Limits



Due to recent criticism, I want to set some realistic expectations to avoid any misunderstandings.


- This is a desktop system installed within a container, so it will naturally differ from a Linux desktop distribution installed on a virtual machine or physical machine.
- Because of the container's security restrictions on the host system, snap, flatpak, and AppImage are unusable. However, you can still install desktop software through the system package manager.  The webtop community is also exploring proot-app as a solution, which I'll touch on later.
- Installed software won't offer the same polished experience as native applications on the host.  However, by increasing the stream quality to lossless and with kasm's interactive improvements, it comes remarkably close.



Given these limitations, webtop's value is somewhat limited for my current command-line-centric workflow, even though each container only uses 750MB-1GB of RAM and has virtually zero CPU/power impact when idle.



However, webtop images offer several benefits:


- It provides a non-command-line alternative for users using containers as development environments, even with tools like VS Code's container workspaces.
- It is useful for users who need to keep web pages open.
- It allow users to encapsulate a specific workflow involving web pages and local applications within a container desktop, easily paused when not in use.
- Developers can debug applications directly in the container desktop's browser using localhost.



If you discover any other interesting uses, please share them with us on GitHub Discussions, Bilibili, or YouTube.





## Key Features


- **Simplified Operation:**  Interactive TUI and command completion are provided through the x-cmd script library, enhancing user experience.
- **Locale perception** Automatic language configuration is performed at container startup, utilizing the values defined in the environment variables.
- **Multiple Distributions and Desktop Environments:**  Easily explore different Linux distributions and desktop environments.
- **Browser-First Approach:** Optimized for usage scenarios where the browser serves as the primary tool within the containerized desktop.
- **Image Fine-tuning**: This feature provides scripts that allow for the modification of the base image, consequently reducing the startup time for each subsequent launch.



## Security



By default, the Webtop module only permits access from localhost. This means other hosts cannot directly access the container desktop via `http://<IP>:<PORT>`.  Therefore, for ease of use, setting a container password is not mandatory by default.



**If you need to restrict access for other users, please use the `--password {password}` option to set a password.**



## Installing Additional Desktop Software within the Container



To protect the host system's security, the Webtop container operates with restricted permissions.  Application managers like Flathub, Snap, and AppImage do not function correctly.



Software can be installed through the following methods:


- **System Package Manager:** Use the system's built-in package manager, for example, `apt install flameshot`.
- **proot-apps (Experimental):** The [proot-apps](https://github.com/linuxserver/proot-apps) tool provided by LinuxServer allows for the installation of more applications. However, this method consumes significant storage space. Improvements and more comprehensive support are planned for the future.





## Important KASM Usage Tips



The above content has corresponding demonstration images, please refer to the images/video demonstrations at the beginning of this article.



### Enhancing Image Quality



The default `stream quality` is set to `medium`. However, since webtop runs directly on the local host, bandwidth considerations are less critical.  It's recommended to increase the quality to `extreme` or even `lossless`.



### Enabling Audio


- KASM supports high-quality audio synchronization.
- Click on the KASM settings sidebar on the left.
- Three icons will appear in the center of the screen at the top. The middle icon enables sound, and the third icon enables the microphone.



### (For Chinese, Japanese, and Korean Users) Input Method


- The best input method configuration is often the host environment's input method.
- Open the KASM settings sidebar on the left.
- Find "IME input mode," click to enable it. Now you can directly use your host environment's input method within the remote desktop.



### Using Chrome Browser's PWA


- KASM supports PWA (Progressive Web App) functionality. Using this feature provides a user experience close to native desktop applications.
- When you open the webpage, an icon will appear on the right side of the URL bar. Hovering over it will display a tooltip like "Install `40000-ubuntu-kde`".
- Click to install the PWA application. Afterwards, this application can directly open the container's applications.
- On macOS, the current `x webtop open` command will attempt to open the PWA first. If it fails, it will fall back to opening in a browser. We plan to gradually extend this behavior to Linux and Windows.



### Beyond Stop: Using Pause


- When some containers are not in use, you can choose to `stop` them to reduce CPU and memory usage. Note that after stopping, any open web pages or applications within the desktop will be closed.
- Alternatively, you can use `pause`. The next time you `unpause`, your open web pages and applications will be preserved.
- Pausing will free up CPU usage, but it may not release the container's memory usage. However, modern Linux memory management is increasingly efficient, and inactive memory can be swapped or compressed.  So, users can choose between stopping and pausing based on their specific scenario and hardware resources.



Personally, due to frequent switching between development tasks, I've left three webtop containers running in the background for two weeks without realizing it.  I haven't noticed any significant impact on CPU, memory, battery life, or heat generation during this time – though it's possible I'm just not very sensitive to these things.



## For Advanced Users: Managing the Container's HOME Directory



**TLDR**:



Assuming you start the container named `40000-ubuntu-kde`:


- using `x webtop rm x-webtop-40000` or `docker rm x-webtop-40000` will only remove the container itself.  It will not remove the container's home directory (`/config`). This is because the webtop module creates a directory on your host machine and maps it to `/config` inside the container when it starts.
- To access this directory, you can use the interactive `x webtop home cd` option available within `x webtop ps`.
- Alternatively, you can learn more about managing the home directory with `x webtop home -h`.  We plan to add features like backup and cloning in the future.  Until then, you can manage this directory like any other folder on your system – back it up, customize it, or clone it as needed.



For backing up or cloning the container's home directory now, you'll need to understand how we map ports, container names, and the home directory data.  More details on this follow below.



Understanding our port, container name, and HOME directory mapping design is necessary for backing up or cloning the container environment's HOME directory.



### Port and Container Naming Conventions



The Webtop module introduces a convention where each system-desktop combination has a fixed port prefix:



For example:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Assuming a user launches a maximum of 10 local container desktops simultaneously:


- The first ubuntu-kde container export kasm port as `40000`, the second uses `40010`, and so on.
- The first debian-mate instance export kasm port as `41100`, the second uses `41110`, and so on.



We've reserved nine ports for mapping to each container.



**Containers are named `x-webtop-<PORT>`**, while the default name for web tab or PWA will be `<PORT>-<OS>-<DESKTOP>`.



For example, a container named `x-webtop-40000` would have a corresponding tab named `40000-ubuntu-kde`.



Since users typically stick with one OS-DESKTOP combination, they'll quickly memorize the pattern after a couple of uses.  While this approach sacrifices some flexibility, it eliminates the hassle of naming things every time.  We're considering ways to incorporate custom labels down the line.





### HOME Directory Persistence Design


- **Default Mapping:** The container's HOME directory (`$HOME`) is automatically mapped to `/config` on the host file system.
- **Consistent UID and GID:** The container user's UID and GID are kept consistent with the host, ensuring proper file permissions.



**No HOME Directory Data Loss on Restart**



Unless the host's HOME data is explicitly deleted, each time the container restarts, as long as the container name remains the same, the previous HOME data is automatically mapped to the new container. This preserves settings such as:


- Desktop configurations (like wallpaper and themes)
- Installed x-cmd and proot-apps software



### Preventing Conflicts and Confusion



The same series of system/desktop combinations use the same series of ports and container names, ensuring that configuration data for different systems/desktops are not mixed within a single HOME directory.



### proot-apps Software



proot-apps is a containerized desktop software manager provided by LinuxServer.



Similar to x-cmd, software is installed within the user space, eliminating the need for privileges and modifications to global dependencies.  The software persists upon subsequent loading of the same HOME directory. The primary drawback is the substantial size of the software due to the underlying proot technology.



We are actively exploring and improving related technologies and plan to provide more comprehensive support in the future.



## Other Issues



### Key User Experience Concerns with Remote Desktops



For a containerized desktop solution to be effective, it must address two key challenges, which kasm handles exceptionally well:


1. Chinese Input Method Support – Utilizing the local input method is crucial.
2. Video Playback
3. Audio Playback



Issue 1:  I discovered the need to activate this in the settings during the October 1st holiday.



Issue 3: I haven't found a solution within the kasm version, while enabling audio is straightforward in the webtop image.





### Reasons for Not Using the kasm Image:


- The development strategy prioritized the kasm module, with webtop development following later.
- The kasm image assumes a remote server environment, thus requiring certificate configuration, HTTPS, and password setup by default.  x-cmd, however, is geared towards local execution for testing, sandboxing, and development.
- The webtop image aligns better with this local usage model.  Furthermore, the webtop author is addressing desktop software installation challenges (present in both projects) using proot-apps.
- The kasm module is not currently included in the public x-cmd release.  Future development and release plans for kasm will have a different focus.



## Future Plans


- Automatic installation of the local x-cmd version upon container startup.
- Addition of `clone` and `backup` subcommands.
- Secure local desktop sharing functionality.
- More customization options.
- Optimization of proot-apps storage usage.
- Support for generating Docker Compose files.
- Potential implementation of a Webtop server solution.



This version provides a clearer explanation of the Webtop module's features, security policies, software installation methods, and future plans, along with practical, user-experience-oriented advice.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --init](/mod/webtop/--init.md) | Initializing configuration using an interactive form |
| [x webtop --cfg](/mod/webtop/--cfg.md) | Configuration Management |
| [x webtop --cur](/mod/webtop/--cur.md) | The webtop configuration that manages the current session |
| [x webtop ls](/mod/webtop/ls.md) | List the images available in webtop |
| [x webtop open](/mod/webtop/open.md) | Open the webtop container desktop in your browser or visit the relevant resource website |
| [x webtop home](/mod/webtop/home.md) | Managing the HOME directory mapping for the webtop container |
| [x webtop image](/mod/webtop/image.md) | Managing the webtop image |
| [x webtop container](/mod/webtop/container.md) | Manage the webtop container |
| [x webtop run](/mod/webtop/run.md) | Create and run a new container from a webtop image |
| [x webtop ps](/mod/webtop/ps.md) | List all the webtop containers |
| [x webtop stop](/mod/webtop/stop.md) | Stop the webtop container |
| [x webtop restart](/mod/webtop/restart.md) | Restart the Webtop container. |
| [x webtop start](/mod/webtop/start.md) | Start the stopped Webtop container. |
| [x webtop rm](/mod/webtop/rm.md) | Remove the webtop container |
| [x webtop pause](/mod/webtop/pause.md) | Pause all processes within the webtop container |
| [x webtop unpause](/mod/webtop/unpause.md) | Resume the processes within the webtop container |
| [x webtop bash](/mod/webtop/bash.md) | Log into the webtop container and open a bash session |
| [x webtop all](/mod/webtop/all.md) | One-click to handle all webtop containers |
