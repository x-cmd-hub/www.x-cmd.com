---
url: /mod/aur/cookbook-1.md
---

# x aur - Your AUR Assistant for Arch Linux

Arch Linux is known for its "rolling release" and "user-contributed" design philosophy, and AUR (Arch User Repository) is the heart of this philosophy. AUR hosts a vast collection of community-contributed packages, allowing users to easily access applications not found in the official repositories. However, searching and browsing AUR packages in the terminal typically requires manual queries and copy-pasting package names—a cumbersome process.

`x aur` is designed to solve this pain point. It provides Arch Linux users with a smooth interactive interface, combined with `fzf` for intuitive package filtering and selection. It also offers features like viewing popular package rankings, helping you quickly discover high-quality and popular applications.

## Quick Start: Interactive AUR Package Search

The most common and intuitive way to use `x aur` is to run the command directly, which launches an interactive interface for fuzzy searching packages.

```sh
# Launch interactive search interface
x aur
```

<!-- ![aur_app](/image/mod/aur.1.webp) -->

This command starts the fzf interactive interface, showing the package list on the left and preview information on the right. You can fuzzy search by typing keywords, use up/down arrows to select packages, and press Enter to confirm your selection.

## View Package Details

If you already know the package name, use the `info` subcommand to view its detailed information:

```sh
# View details for x-cmd
x aur info x-cmd
```

<!-- ![aur_info](/image/mod/aur.2.webp) -->

This command displays the complete package information, including package name, version, description, maintainer, vote count, popularity score, last update date, and other key data. This information helps you decide whether a package is worth installing.

## Browse Package Lists

The `ls` subcommand lists packages in AUR, convenient for batch viewing or data processing:

```sh
# Export in TSV format for easy script processing
x aur ls --tsv
```

<!-- ![aur_ls](/image/mod/aur.3.webp) -->

TSV format output is especially suitable for data analysis or integration with other tools—you can easily import results into spreadsheet software or further process them.

## Discover Popular Packages

Want to find the most popular applications in AUR? Use the `top` subcommand to view popular package rankings:

```sh
# View the top 1000 most popular packages (default)
x aur top

# View top 200
x aur top 200
```

<!-- ![aur_top](/image/mod/aur.4.webp) -->

This feature is especially useful for discovering high-quality applications—you can quickly find community-approved premium packages based on vote counts and popularity.

## Update Local AUR Database

To ensure search results reflect the latest AUR state, you can manually update the local database:

```sh
# Update AUR package list
x aur update
```

When first using `x aur` search functionality, the system automatically updates the database. Subsequent uses rely on the local cache. Run this command to manually refresh if you want the latest package information.

## More Information

Visit our homepage for more information: https://x-cmd.com/mod/aur
