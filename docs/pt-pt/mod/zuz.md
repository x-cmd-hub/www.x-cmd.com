---
url: /pt-pt/mod/zuz.md
---
# x zuz

Este módulo suporta vários formatos de descompressão, como tar, gz, xz, 7z, zst, zip, bz, Z e rar (apenas descompressão). Prioriza o uso do software do sistema, mas, se não estiver disponível, baixa automaticamente o software necessário (7zip, zstd, etc.).


::: tip Como a compactação e a descompactação são usadas com frequência, o x-cmd também fornece dois aliases:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Exemplos

Compactar o arquivo ou pasta especificado em um arquivo compactado do formato especificado.

```sh
x z <file name>.<Compression format> <file or folder>
```

Extrair o arquivo compactado especificado no diretório especificado, por padrão o diretório atual.

```sh
x uz <Compressed file name> <Target directory>
```

Extrair o arquivo especificado e excluir o arquivo de origem após a extração.

```sh
x uzr <Compressed file name>
```

Lista os arquivos contidos no arquivo test.tar.gz

```sh
x zuz ls <Compressed file name>
```
![imagem de meme do zuz](https://imgs.xkcd.com/comics/tar.png)

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x zuz z](/pt-pt/mod/zuz/z.md) | Compactar arquivo |
| [x zuz uz](/pt-pt/mod/zuz/uz.md) | Descompactar arquivo |
| [x zuz uzr](/pt-pt/mod/zuz/uzr.md) | Descompactar arquivo e depois remover o arquivo original |
| [x zuz ls](/pt-pt/mod/zuz/ls.md) | Listar o conteúdo dentro do arquivo compactado |
| [x zuz show](/pt-pt/mod/zuz/show.md) | Ver os formatos de arquivo suportados pelo zuz |
