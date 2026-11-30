---
url: /mod/hashdir.md
---
# x hashdir

Calculate a cryptographic hash of a directory's contents by recursively

traversing all files and subdirectories. The output includes each file's

hash value and relative path, allowing you to verify directory integrity

or detect changes over time.



Default algorithm is MD5 if not specified.


::: tip Output format: "&lt;hash&gt; &lt;relative_path&gt;"
Directories are listed without hash (path only)

Files are sorted alphabetically for consistent output
:::


## Examples

Example: Calculate MD5 hash of directory contents (default algorithm)

```sh
x hashdir /path/to/dir
```

Example: Calculate MD5 hash of directory

```sh
x hashdir --md5 /path/to/dir
```

Example: Calculate SHA1 hash of directory

```sh
x hashdir --sha1 /path/to/dir
```

Example: Calculate SHA256 hash of directory

```sh
x hashdir --sha256 /path/to/dir
```

Example: Calculate SHA384 hash of directory

```sh
x hashdir --sha384 /path/to/dir
```

Example: Calculate SHA512 hash of directory

```sh
x hashdir --sha512 /path/to/dir
```

Example: Save directory hash to file for later comparison

```sh
x hashdir --sha1 ./project > project.sha1
```

Example: Compare current directory hash with expected values

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Example: Create baseline hash for version control

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

Example: Calculate SHA512 hash for web directory

```sh
x hashdir --sha512 /var/www
```

Example: Calculate hash of config directory

```sh
x hashdir --sha256 /etc/nginx
```

Example: List current directory hashes sorted by filename

```sh
x hashdir --md5 . | sort
```

Example: Calculate and save backup directory hash

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

Example: Compare source and distribution directories

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

Example: Track directory changes in git

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Usage

```sh
x hashdir [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--md5` |  | Calculate directory hash using MD5 algorithm (default) |
| `--sha1` |  | Calculate directory hash using SHA1 algorithm |
| `--sha256` |  | Calculate directory hash using SHA256 algorithm |
| `--sha384` |  | Calculate directory hash using SHA384 algorithm |
| `--sha512` |  | Calculate directory hash using SHA512 algorithm |
