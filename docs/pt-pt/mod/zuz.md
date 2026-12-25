---
url: /pt-pt/mod/zuz.md
---
# x zuz

Este módulo tem suporte a vários formatos de descompressão, como tar, gz, xz, 7z, zst, zip, bz, Z e rar (apenas descompressão). Dá prioridade ao software do sistema, mas, se não estiver disponível, descarrega automaticamente o software necessário (7zip, zstd, etc.).


::: tip Como a compactação e a descompactação são usadas com frequência, o x-cmd também fornece dois aliases:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Exemplos

Compactar o ficheiro ou pasta especificado num ficheiro compactado do formato especificado.

```sh
x z <file name>.<Compression format> <file or folder>
```

Extrair o ficheiro compactado especificado para o diretório especificado, por defeito o diretório atual.

```sh
x uz <Compressed file name> <Target directory>
```

Extrair o ficheiro especificado e eliminar o ficheiro de origem após a extração.

```sh
x uzr <Compressed file name>
```

Lista os ficheiros contidos no ficheiro test.tar.gz

```sh
x zuz ls <Compressed file name>
```
![imagem de meme do zuz](https://imgs.xkcd.com/comics/tar.png)

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x zuz z](/pt-pt/mod/zuz/z.md) | Compactar ficheiro |
| [x zuz uz](/pt-pt/mod/zuz/uz.md) | Descompactar ficheiro |
| [x zuz uzr](/pt-pt/mod/zuz/uzr.md) | Descompactar ficheiro e depois remover o ficheiro original |
| [x zuz ls](/pt-pt/mod/zuz/ls.md) | Listar o conteúdo dentro do ficheiro compactado |
| [x zuz show](/pt-pt/mod/zuz/show.md) | Ver os formatos de ficheiro suportados pelo zuz |
