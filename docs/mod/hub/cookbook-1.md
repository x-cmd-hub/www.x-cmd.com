---
url: /mod/hub/cookbook-1.md
---

# No USB, no Git — scripts in the cloud, x me:script.sh runs anywhere

You finished a script on one machine, and on another you just open the terminal and run `x me:dev.sh` to pick up where you left off. No USB drive, no Git, no friction — as long as the machine has x-cmd, your script is right there waiting.

That's what `x hub` delivers: scripts in the cloud, one command to run.

## Quick Start

### Step 1: Log in

```bash
x hub login
```

Supports GitHub or WeChat login. Account is created automatically on first use.

### Step 2: Upload your script

```bash
x hub file put example.sh me:example.sh
```

Uploads local `example.sh` to the cloud at path `me:example.sh` (`me:` is shorthand for your username).

### Step 3: Pull from cloud and run

```bash
x me:example.sh
```

x-cmd automatically pulls the script from the cloud and executes it locally — it feels exactly like running a local script.

## FAQ

### Q: How does the cloud file path work?

In `me:example.sh`, `me:` is shorthand for your username — equivalent to `your-username:example.sh`. When sharing with a colleague, replace `me` with your actual username (e.g. `u-123456:example.sh`).

### Q: How can a colleague run my script if they don't have x-cmd?

Ask them to install it — one command:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Once installed, they can run `x u-xxx:script.sh` with your script.

### Q: What's the difference between private and public files?

By default, uploads are private (only you can see them). To share, add `--public` when uploading:

```bash
x hub file put --public example.sh me:example.sh
```

Note: even with `--public`, only you can run `x me:script.sh`. To let a colleague run your script, you need to tell them your username.
