---
url: /pt-pt/mod/pb.md
---
# x pb

Utilitário universal de área de transferência para a linha de comandos. Tem suporte a macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy) e Termux.

Deteta a plataforma automaticamente e usa OSC52 para sessões SSH.


::: tip
Suportado: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Exemplos

Copiar o conteúdo recebido por pipe para a área de transferência (predefinição)

```sh
echo "hello" | x pb
```

Copiar o texto dos argumentos para a área de transferência

```sh
x pb c hello world
```

Cola o conteúdo da área de transferência

```sh
x pb p
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pb c](/pt-pt/mod/pb/c.md) | Copiar a saída da linha de comandos para a área de transferência |
| [x pb p](/pt-pt/mod/pb/p.md) | Cola o conteúdo da área de transferência na linha de comandos |
