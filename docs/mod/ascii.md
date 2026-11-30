---
url: /mod/ascii.md
---
# x ascii

The ascii module is designed to handle tasks related to ASCII, such as looking up the ASCII code table, displaying characters, pictures, and artistic fireworks in ASCII artwork.

Except for the table subcommand implemented in shell/awk, the rest of the commands use pkg or npm to download and run on demand, for example, cfont and map use modules hosted on npm and download and run on demand with least privilege through deno.

## Examples

Example: View ASCII code table

```sh
x ascii table
```

Example: View ASCII codes for lowercase letters

```sh
x ascii table lower
```

Example: View ASCII code for Ctrl-A

```sh
x ascii table ^A
```

Example: View character for hex 0x41

```sh
x ascii table 0x41
```

Example: Convert 'x-cmd' to ASCII art

```sh
x ascii cfont x-cmd
```

Example: Create ASCII art with red-blue gradient

```sh
x ascii cfont x-cmd -g red,blue
```

Example: Center text with red background

```sh
x ascii cfont x-cmd -a center -b red
```

Example: Display ASCII firework animation demo 1

```sh
x ascii firework -d 1
```

Example: Draw ASCII line graph for 1-10

```sh
seq 1 10 | x ascii graph
```

Example: Display ASCII world map in terminal

```sh
x ascii map
```

Example: Convert image to ASCII art

```sh
x ascii imagec photo.jpg
```

Example: Render Mermaid diagram in terminal

```sh
x ascii mermaid
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ascii table](/mod/ascii/table.md) | Look up the ASCII code table |
| [x ascii cfonts](/mod/ascii/cfonts.md) | Transforming a string into ASCII art |
| [x ascii imagec](/mod/ascii/imagec.md) | Transforming an image into ASCII art using ascii-image-converter |
| [x ascii map](/mod/ascii/map.md) | Take a look at the world map |
| [x ascii graph](/mod/ascii/graph.md) | Drawing an ASCII Line Graph |
| [x ascii mermaid](/mod/ascii/mermaid.md) | Render Mermaid graphs inside your terminal |
| [x ascii firework](/mod/ascii/firework.md) | Download and run firework-rs to simulate ASCII art fireworks (Press esc to exit the program) |
