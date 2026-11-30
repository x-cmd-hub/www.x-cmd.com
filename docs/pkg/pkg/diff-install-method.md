---
url: /pkg/diff-install-method.md
---

# x-cmd pkg

## The Original Intention of x-cmd pkg

1. Frankly speaking, I didn't want to develop a package manager because it's too heavy a task. However, given the user experience -- the mod needs to run smoothly on various posix shells, in various regions in a lightweight manner, reinventing the wheel is the only choice.
2. The most important goal of x-cmd pkg is to support mods -- various develop/maintain/test demands represented by various modules of x-cmd.
3. Based on 1 and 2, pkg has always had a very small goal (from another perspective, very inglorious):
    - It was originally planned to provide only the 20 most commonly used pkgs, and it was also thought that providing 100 would be enough.
    - Initially it was planned to provide only pkgs that were less than 1MB in size after xz compression, which was later expanded to 5MB, and then reluctantly accepted to 30MB.
4. However, from the beginning to the end, we believe that as long as it is a pkg provided by x-cmd, it must be of high quality, meeting the following requirements:
    - All of them should support Linux/Mac/Windows at the same time (later, FreeBSD/OpenBSD/NetBSD will also be supported).
    - Provide the latest version -- don't miss the most powerful features; provide multiple stable versions -- to meet the needs of the possible strange combinations that may occur in real-world, on-site customer installations.
    - Most importantly: secure, clear-source, and reliable.
    - We insist on writing a recommendation for each package, and providing corresponding demonstrations -- to lower the threshold for users to use new pkgs, to let users start using them faster, and to let good works shine.
5. It is now 536, and there is still a sizeable todo list:
    - The world is too wonderful, and our users are too curious -- although it's hard work, it's also a worthwhile thing to do, right?
    - However, the current development resources of x-cmd are limited. Therefore, there may be problems in various links; if you find any, you are welcome to submit an [issue](https://github.com/x-cmd/x-cmd/issues) -- we will process it as soon as possible.

## Things that x-cmd pkg system won't do

1. x-cmd/pkg will not be compatible with previous configuration files such as `.nvmrc`:
    - Development resources are limited.
    - We found that asdf is supported, so we leave this to asdf -- x-cmd provides the asdf module, and a one-click installation method for asdf (x-cmd will automatically resolve the git dependency of asdf).
2. x-cmd/pkg will not become a system-wide package manager:
    - In my understanding, the most important and labor-intensive work for an operating system distribution is the software package system -- after all, what users ultimately need is the value of the software.
    - A serious operating system distribution will do a lot of testing on the software package system, and may even consider the hardware to be adapted.
    - Many of these considerations are beyond the capability of x-cmd.
    - This work is not the core value of x-cmd -- x-cmd is just a lightweight, happy script elf that helps users inject the power of scripts into the environment they need.
    - Therefore, from the very beginning, we have been thinking about how to better integrate with package managers such as apt/dnf/apk/brew/asdf/scoop/winget/choco, and provide some interactions and module packaging to make their behaviors as consistent as possible.
3. x-cmd/pkg will not become a desktop software manager:
    - The workload is too big.
    - In addition to the system package manager, there are also flatpak/snap/appimage.

## As a hard-working developer, but also a happy user, this is how we use it

1. Usually use `x jq`, `x yq`, `x tmux` without feeling; never worry whether the related software is installed or not.
2. If you want to maintain a node project, you can use `x nvm` or `x asdf`.
3. To install commonly used software, use `x install brew` to install brew, or `x install docker`, or `x install sdkman`.
4. In Debian/Ubuntu, if you encounter a compilation tool chain or system-level software, use `x apt` to find the corresponding software, one-click selection to confirm the installation; the same applies to other systems (RedHat system or Alpine system).
5. Use `x scoop` or `x asdf` to explore new software.

## Third-party asdf and scoop/choco are Good Choices

1. [asdf](/mod/asdf.md) has a large number of pkgs from the community, we have counted, close to 900. This is a vibrant community; x-cmd pkg takes the model of user submitting demands, x-cmd reviewing and writing packaging, and then integrating it, which is relatively conservative, and naturally has a smaller number.
2. [scoop](/mod/scoop.md) integrates different software packages under Windows; more importantly, most of the scoop software does not require privileges to install and use.
3. [choco](/mod/choco.md) is the package manager for Windows systems. It is also the first Windows software manager I used. It has a large number of software packages.

## System-level Package Managers

1. [apt](/mod/apt.md) is the package manager for Debian/Ubuntu systems.
2. [pacman](/mod/pacman.md) is the package manager for Alpine systems.
3. [dnf](/mod/dnf.md) is the package manager for Fedora systems.
4. [apk](/mod/apk.md) is the package manager for Alpine systems.
5. [brew](/mod/brew.md) is the package manager for Mac systems.
6. [winget](/mod/winget.md) is the package manager for Windows systems.
