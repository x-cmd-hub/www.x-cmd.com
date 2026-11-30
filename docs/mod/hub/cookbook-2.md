---
url: /mod/hub/cookbook-2.md
---

# Finished a doc? One link to share — like a blog

You finished a note or tutorial in Markdown and want to share it — before, you'd send it and they'd see unrendered raw text, which looks messy. `x hub file share` turns your doc into a beautiful web page with table of contents, code highlighting, and responsive typography — like a personal blog.

No installation needed on the viewer's end. They just open the link and read.

## Quick Start

### Step 1: Upload (as public)

```bash
x hub file put --public README.md
```

`--public` makes the doc publicly accessible. Without it, files are private — external links won't work.

### Step 2: Generate a share link

```bash
x hub file share README.md
```

Returns a publicly accessible URL.

### Step 3: Share the link

Send the link to anyone — they open it in a browser and read it like a blog post.

Uploaded docs can also be managed and viewed on the web at [hub.x-cmd.com](https://hub.x-cmd.com).

## FAQ

### Q: What formats are supported?

Markdown files (`.md`) render natively with proper headings, lists, code blocks, and tables. Code snippets get syntax highlighting.

### Q: Are share links permanent?

Links are permanent by default. To set an expiration:

```bash
x hub file share --expires 3600 README.md   # expires in 1 hour
```

### Q: What's the difference between private and public docs?

- **Private docs**: only the account owner can access — share links don't work
- **Public docs** (`--public`): anyone with the share link can view

### Q: How do I update a shared doc?

Re-upload with the same filename — the share link stays the same:

```bash
x hub file put --force --public README.md
```

`--force` overwrites the existing file.
