---
url: /pkg/get-started.md
---

# X-CMD Package Get Started

## Purpose

X-CMD pkg is created to solve the following issues:

1. Provide X-CMD modules with secure, reliable, and efficient binary-tool support
2. Offer lightweight binary-tool download and installation for engineers without privileges (root access)
3. Guarantee availability for Chinese users in China -- special hosting and acceleration solutions

## `env` Module

In the implementation process, we have placed a lot of package installation management logic in the `pkg` module. Additionally, we have introduced many features in `pkg`. For example, the concept of `sphere` (pkgsphere, inspired by biosphere II) allows users to install `pkg` in different `spheres`.
<br>Users can activate the corresponding `sphere` environment based on their work needs -- this feature will be better supported in upcoming modules like [`ws`](/mod/ws.md).

**The `pkg` module is relatively complex -- we have introduced the [env](/mod/env.md) module, which has a simpler interface and concepts:**

<div style="white-space: nowrap;">

| Description | Command |
|-------------|---------|
| Interactively view installable packages | [x env](/mod/env.md) |
| View installed packages | [x env ls](/mod/env/ls.md) |
| Install package | [x env use](/mod/env/use.md) &lt;package> |
| Uninstall package<br>Reclaim space | [x env unuse](/mod/env/unuse.md) &lt;package> <br> [x env gc](/mod/env/gc.md) &lt;package> |
| Install and use package only in the current Shell | [x env try](/mod/env/try.md) &lt;package> <br> [x env untry](/mod/env/untry.md) &lt;package> |

</div>

## General Usage

For commonly used packages, e.g [jq](/pkg/jq.md) :

1. **Direct Use** : Run directly with `x jq`
2. **Global Installation** : After `x env use jq`, use the `jq` command
3. **Temporary Installation** : After `x env try jq`, use the `jq` command (by modifying the current environment variable PATH to take effect in the current session's Shell)

## Usage Instructions

1. Generally, users do not need to use `env` or `pkg` to install software; they only need to use `x <package_name>`, and x-cmd will **download the software package on demand** and execute it directly. <br> **But note that this does not install the software**, meaning it cannot be used directly as `<package_name>`. In this mode, the software can only be called using `x <package_name>`, <u>this mode is convenient and does not pollute the user's environment</u>.
2. Users can also choose to install software. Taking jq as an example, `x env try jq` installs `jq` in the current environment, allowing the user to use `jq` as `<package_name>`. The software installed this way modifies the environment variables of the current shell but does not affect other shells.
3. Using `x env use jq` for global installation adds the binary of `jq` to the x-cmd's bin directory (this directory will be automatically added to `$PATH` when x-cmd loads), so at this point, other shells can also use it.

In the above situation 3, there are very few exceptions -- software that requires environment variables to be set after installation <u>also has requirements for environment variables</u>.
<br>For example, early versions of the Java environment require setting `JAVA_HOME`.
<br>At this time, only the current shell (the shell that called `x env use`) and any subsequently started shell environments will load the relevant environment variables; other shell environments will only recognize the existence of the Java binary but will not have `JAVA_HOME` configured. In this case, the user can restart the corresponding shell environment or use `x env boot java`.

The design process described above is complex, but it is unavoidable. For most users, they only need to use `x <package_name>`. Users who need to manage multiple versions of multiple software, and where the software has environment variable requirements (which are not many), will find that x-cmd correctly addresses this issue by exposing it and partially solving it in the most efficient and clear way. The remaining complexity (flexibility) that requires user customization and decision-making still needs to be handled by the user.

---

**For some `pkg`, we even provide modules with the same name for enhancement:**

- For example, we recently plan to enhance jq with AI, so we provide the [jq](/mod/jq.md) module.
- Users can directly call the jq module with `x jq`, which will use the x-cmd pkg system to download the jq package on demand; enhancements will be made on the jq binary, leveraging x-cmd's capabilities.
- If users want to directly call the native jq, they can do so by installing the package directly with `jq`. If installation is needed:
    - Can use `x env use jq` or `x env try jq`
    - Or use [`x install jq`](/install/jq.md): x-cmd will do its best to assist you in finding the most suitable installation method using the [install](/mod/install.md) module.
