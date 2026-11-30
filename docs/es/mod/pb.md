---
url: /es/mod/pb.md
---
# x pb

Utilidad universal de portapapeles para la línea de comandos. Compatible con macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy) y Termux.

Detecta la plataforma automáticamente y usa OSC52 para sesiones SSH.


::: tip
Compatible con: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Ejemplos

Copiar el contenido Canalizado al portapapeles (predeterminado)

```sh
echo "hello" | x pb
```

Copiar el texto de los argumentos al portapapeles

```sh
x pb c hello world
```

Pegar el contenido del portapapeles

```sh
x pb p
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pb c](/es/mod/pb/c.md) | Copiar la salida de la línea de comandos al portapapeles |
| [x pb p](/es/mod/pb/p.md) | Pegar el contenido del portapapeles en la línea de comandos |
