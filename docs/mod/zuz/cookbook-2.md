---
url: /mod/zuz/cookbook-2.md
---

# x zuz (2) - Easily Decompress Various Archives

## Decompressing Archives to the Current Directory

`x uz` is shorthand for the `x zuz decompress` command, used to decompress archives to the current directory or a specified directory. This command allows users to easily decompress files without worrying about the specific format or decompression tool.

For example, to decompress a `zip` archive and extract its contents to the current directory:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [image] Showing the output of the x uz command decompressing to the current directory -->
![x uz 1](/image/mod/zuz.2_1.webp)

Regardless of the archive format, `x uz` will automatically select the appropriate decompression method based on the file extension.

## Decompressing Archives to a Specified Directory

`x uz` supports decompressing archives to a specified directory; simply provide the target directory path.

For example, to decompress a `zip` archive and extract its contents to the `./gh` directory:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [image] Showing the output of the x uz command decompressing to a specified directory -->
![x uz 2](/image/mod/zuz.2_2.webp)

If the `./gh` directory does not exist, `x uz` will automatically create it, ensuring that the files are correctly extracted to the specified location.

## Decompressing Archives and Deleting the Archive Afterwards

In some cases, users may want to automatically delete the archive after decompression to save disk space. The `x uzr` command (shorthand for `x zuz uzr`) can help achieve this.

For example, to decompress a `zip` archive and automatically delete it after decompression:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [image] Showing the output of the x uzr command -->
![x uzr](/image/mod/zuz.2_3.webp)

This is particularly useful for handling large numbers of temporary archives or automated tasks, especially when dealing with large files or frequent decompression, as it can effectively save storage space.

---
[More] For more information about the zuz module, please visit the x-cmd website - x-cmd.com/mod/zuz
