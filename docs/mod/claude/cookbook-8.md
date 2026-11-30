---
url: /mod/claude/cookbook-8.md
---

# Claude Code Session Management Tool - x claude session Interactive History Review and Cleanup

As the frequency of using Claude Code increases, a large number of session history files will accumulate locally. These historical records are often filled with a large amount of worthless data, such as empty sessions, temporary sessions with only one test sentence, and may even contain sensitive project information that should not be retained. Moreover, this redundant data not only takes up space but also makes it extremely difficult to use the `resume` command to restore work, and manually confirming and deleting these files one by one is too tedious.

To address this, `x claude sess` provides a complete toolset that helps you quickly trace history through an **FZF interactive interface** and provides convenient cleanup mechanisms to keep your development environment clean.

## Core Highlight: FZF Interactive Preview

`x claude sess` integrates the FZF terminal application, allowing you to browse conversations through an interactive interface, intuitively seeing when sessions occurred, which projects they belong to, and brief content.

**This is the best tool for reviewing "What did I have Claude change last week?"**

![1](/image/mod/claude.6_1.webp)

Run the following command to launch:

```bash
x claude sess
```

Additionally, after finding the target session, simply select it and press Enter to bring up the action menu. You can quickly perform the following operations without memorizing complex command parameters:

![2](/image/mod/claude.6_2.webp)

- Resume conversation: Directly restore context and continue unfinished tasks.
- View details: Read the complete content of the session in full-screen mode.
- Delete session: Directly clean up this useless or erroneous session.

## Stay Tidy: Session Cleanup

When too many historical sessions affect work efficiency, regular cleanup is necessary. `x claude sess rm` provides safe and flexible deletion functionality.

### 1. Safe Preview (Dry Run)

Before executing deletion, it's recommended to first view what will be deleted to prevent accidental deletion of important records:

```bash
# Only display sessions that will be deleted, do not execute actual operation
x claude sess rm --dry-run <session_id>
```

![3](/image/mod/claude.6_3.webp)

### 2. Batch Deletion

Supports deleting multiple specified session IDs at once, quickly cleaning up garbage sessions:

```bash
x claude sess rm <session_id_1> <session_id_2> <session_id_3>
```

## Frequently Asked Questions (FAQ)

### Q1: Can I view all Claude Code history without entering specific project directories?

Yes. Using `x claude sess ls -a` can list historical sessions under all project paths on this machine. Similarly, in FZF interactive mode, global indexes are typically loaded (depending on specific configuration), allowing you to search for context across projects.

### Q2: How can I view the complete content of an old session without deleting it?

If you don't need interactive search and just want to quickly print out the content of a session (for example, to copy into a document), you can use the `cat` or `preview` command:

- `x claude sess preview <session_id>`: Displays the conversation flow in a concise and readable format (what User asked, what Assistant answered), suitable for quick review.
- `x claude sess cat <session_id>`: Outputs conversation data in TSV/JSON format, suitable for secondary processing (such as counting token usage, analyzing prompt patterns).
