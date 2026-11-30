---
url: /start/integrity-guarantee.md
---

# We Use `hashsum` for Version Code Integrity Guarantee

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

This value defines the current version's sum. It can be compared with the version_sum file in the `$___X_CMD_ROOT_METADATA` directory. If inconsistent, it means the current version's code has been tampered with.

You can also verify the current version's integrity directly using `x version verify`.
