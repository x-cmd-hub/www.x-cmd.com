---
url: /mod/mac/cookbook-2.md
---

# Sandbox Isolation for ClaudeCode / OpenClaw - x-cmd Sandbox Guide

When you run AI programming assistants like ClaudeCode or OpenClaw on your Mac, they execute various commands—user-provided scripts, third-party tools, and AI-generated code. Sandbox isolation is essential to prevent **AI executing erroneous commands** (like `rm -rf /`) and **malicious scripts stealing data** (SSH keys, cloud credentials).

`x mac sb` wraps macOS's native `sandbox-exec` to provide rule sets and fine-grained permission control, allowing AI programming assistants to run commands following the **principle of least privilege**.

## Quick Start

### Block Access to Sensitive Directories

```bash
# Block claude from accessing SSH keys, Library, etc.
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### Prevent AI from Deleting Repository History

```bash
# Prevent claude from writing to ~/project/.git to avoid accidental repository history deletion
x mac sb -9 -d w:~/project/.git claude
```

### Run Scripts with Minimal Privileges

```bash
# Only allow reading ~/project directory
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# Disable network access
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## Why Sandbox?

AI programming assistants face two major risks:

1. **AI hallucination or being poisoned**: Executing erroneous commands like `rm -rf /`, or being manipulated by prompt injections
2. **Malicious scripts**: Secretly uploading user data, reading SSH keys, or cloud credentials

x mac sb establishes a security boundary through the sandbox-exec mechanism, containing any issues within the smallest possible scope.

## Case Scenarios

### Case 1: Block Access to Sensitive Directories

**Scenario**: When ClaudeCode executes tasks, it might attempt to access your SSH keys, cloud credentials, and other sensitive data.

**Solution**: Block access to sensitive directories

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

This allows ClaudeCode to read and write project files normally, but prevents access to SSH keys and cloud credentials.

### Case 2: Block Deletion of Important Files

**Scenario**: You ask ClaudeCode to clean up the project, and the AI mistakenly prepares to delete the `.git` directory.

**Solution**: Block deletion of specific directories

```bash
x mac sb -9 -d w:~/project/.git claude
```

Now even if the AI executes `rm -rf .git`, it will fail, and you won't lose your version history.

## FAQ

### Q: Will completely blocking network access affect normal usage when running ClaudeCode?

Yes, it will. ClaudeCode needs network connections to communicate with its backend. If network access is completely disabled, the AI won't be able to function.

It is recommended to use **denylist mode**: use `-9` to allow everything by default, then only block sensitive directories:

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: How to prevent AI from executing destructive write operations?

Use `-d w:directory` to block writing to specific directories. For example, only allow reading in the project directory and block writing:

```bash
x mac sb -9 -d w:~/project claude
```

### Q: What is the difference between rule set -9 and -0?

- `-9`: Allow everything by default, use `-d` to deny individually (denylist mode, suitable for most scenarios)
- `-0`: Deny everything by default, use `-a` to allow individually (allowlist mode, for high security requirements)

### Q: Can rule sets and permission options be used together?

Yes. Rule sets provide base permissions, and permission options adjust on top of that. For example:

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

Rule set `-3` provides base permissions, and `-a ~` additionally grants access to the home directory.

### Q: How to view the generated sandbox config for debugging?

Use `--dryrun` to only print the config without executing, or `--pp` to print the full policy:

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
