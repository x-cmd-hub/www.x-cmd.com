---
url: /mod/codex/cookbook-4.md
---

# `x codex skill` - Aggregating community wisdom, enabling your AI assistant to instantly master parsing and automation capabilities.

**Skill** is an extension of the capabilities of an AI assistant. If we consider the large model as the "brain," then Skill is its "toolbox." Through the x codex skill command, you can quickly obtain ready-made skills (such as document parsing, code analysis, API calls, etc.) from the x-cmd community and seamlessly integrate them into your workflow.

## Discover Skills: Explore Community Wisdom

Before you begin, you can browse the pre-set skill library in the x-cmd community. These skills have been deeply optimized for various productivity scenarios.

```bash
# Query the list of community-shared Agent Skills
x codex skill ll
```

![1](/image/mod/codex.4_1.webp)

- Identify Identifiers: The list will display identifiers such as anthropics/docx (Word parsing) or anthropics/frontend-design (frontend design), etc.

- View Details: You can quickly locate a suitable Skill for your current task through this command.

## Install Skills: Plug and Play

When you find a skill that meets your project needs, use the add command to achieve "one-click enhancement."

```bash
# Add the docx deep parsing skill to the current project
x codex skill add anthropics/docx
```

- Automated Operation: This command will automatically create a `.codex/skills` directory and download the related files for the anthropics/docx skill into it.
- Zero Configuration Loading: There is no need to modify any global configuration. When you run x codex, the AI will automatically scan this directory and "awaken" the relevant capabilities.

## Manage Skills: Keep Your Project Lightweight

As your project evolves, you may need to clean up or update your toolbox.

### View Installed Skills

Confirm what "superpowers" the AI has in the current project environment:

```bash
x codex skill ls
```

### Remove Unnecessary Skills

Keep your project tidy and avoid interference by having too many skills when the AI processes simple tasks:

```bash
x codex skill rm anthropics/docx
```

## Frequently Asked Questions (FAQ)

### Q: Can I customize skills?

Of course! You just need to create a folder under `.codex/skills` and write an execution script and SKILL.md.

### Q: Can I add skills directly from a GitHub URL?

The `x codex skill add` command is constantly evolving and will support adding skills directly through a GitHub URL or private Git repository address in the future.
