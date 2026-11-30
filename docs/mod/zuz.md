---
url: /mod/zuz.md
---
# x zuz

This module supports multiple decompression formats such as tar, gz, xz, 7z, zst, zip, bz, Z, and rar(Decompression only). It prioritizes using system software, but if unavailable, it will automatically download the necessary software (7zip, zstd, etc.).


::: tip Since compression and decompression are commonly used, x-cmd also provides two aliases:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Examples

Compress the specified file or folder into a specified format archive.

```sh
x z <file name>.<Compression format> <file or folder>
```

Extract the specified archive to the specified directory, defaulting to the current directory.

```sh
x uz <Compressed file name> <Target directory>
```

Extract the specified file and delete the source file after extraction.

```sh
x uzr <Compressed file name>
```

Lists the files contained inside the test.tar.gz file

```sh
x zuz ls <Compressed file name>
```
![zuz meme image](https://imgs.xkcd.com/comics/tar.png)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zuz z](/mod/zuz/z.md) | Compress file |
| [x zuz uz](/mod/zuz/uz.md) | Decompress file |
| [x zuz uzr](/mod/zuz/uzr.md) | Decompress file then remove the original file |
| [x zuz ls](/mod/zuz/ls.md) | List compress inside file |
| [x zuz show](/mod/zuz/show.md) | View the file formats supported by zuz |
