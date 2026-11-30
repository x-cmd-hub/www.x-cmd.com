---
url: /mod/free/cookbook-5.md
---

# Why Are ps and top Memory Stats Always Inaccurate? x free Has the Answer with PSS

You might have noticed this: the total memory of all processes adds up to several times the actual physical RAM. This is an inherent flaw in the RSS (Resident Set Size) accounting method used by default by `ps` and `top`.

x free uses PSS by default to calculate process memory, avoiding this pitfall.

## PSS vs RSS

- **RSS**: Double-counts shared memory, leading to inflated numbers
- **PSS**: Shares memory proportionally, closer to the real value

## The PostgreSQL Example

![x free](/image/mod/free.1_2.webp)

Take PostgreSQL. This database heavily relies on shared memory — a single table query or cache hit can involve dozens of processes reading and writing the same memory region simultaneously.

In ps, you might see all postgres processes' RSS adds up to 413 MB, but x free reports only 112 MB using PSS.

The reason is that RSS double-counts shared memory segments. Every postgres process includes that shared memory in its own RSS, so the total ends up inflated by nearly 4x. With x free's PSS accounting, shared memory is divided proportionally among using processes — 413 MB in RSS becomes roughly 112 MB in PSS, much closer to actual physical memory usage.

So when you see "machine has free RAM left, but total process memory is through the roof," you can bet RSS is the culprit.

## FAQ

### Q: Why does total process memory far exceed actual physical RAM?

This is an inherent RSS flaw. RSS counts the actual resident memory of each process, but shared libraries and shared memory segments get counted again for every process that uses them. Take a 50MB shared library loaded by 4 processes — RSS counts it as 200MB. PSS divides the shared memory proportionally, counting it as 50MB total (12.5MB per process), and the sum of all processes' PSS equals actual physical memory.

### Q: Why is PostgreSQL particularly affected?

PostgreSQL heavily uses shared memory — table data, buffers, and indexes all live in shared regions. The more processes involved, the more times RSS double-counts the same memory, amplifying the error. PSS gives you an accurate view.

### Q: When should I look at PSS instead of RSS?

When you suspect the machine is low on memory but can't identify any obvious memory hog, or when you want to precisely analyze the true memory footprint of a specific process — switch to x free and it'll show you a more accurate number.
