---
url: /pt-br/mod/zuz/cookbook-2.md
---

# x zuz (2) - Descompacte vários arquivos com facilidade

## Descompactando arquivos no diretório atual

O `x uz` é um atalho para o comando `x zuz decompress`, usado para descompactar arquivos no diretório atual ou em um diretório especificado. Esse comando permite que você descompacte arquivos com facilidade, sem se preocupar com o formato específico ou a ferramenta de descompactação.

Por exemplo, para descompactar um arquivo `zip` e extrair o conteúdo para o diretório atual:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [imagem] mostrando a saída do comando x uz descompactando para o diretório atual -->
![x uz 1](/pt-br/image/mod/zuz.2_1.webp)

Independentemente do formato do arquivo compactado, o `x uz` seleciona automaticamente o método de descompactação adequado com base na extensão do arquivo.

## Descompactando arquivos em um diretório especificado

O `x uz` suporta descompactar arquivos em um diretório especificado; basta informar o caminho do diretório de destino.

Por exemplo, para descompactar um arquivo `zip` e extrair o conteúdo para o diretório `./gh`:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [imagem] mostrando a saída do comando x uz descompactando para um diretório especificado -->
![x uz 2](/pt-br/image/mod/zuz.2_2.webp)

Se o diretório `./gh` não existir, o `x uz` o cria automaticamente, garantindo que os arquivos sejam extraídos corretamente para o local indicado.

## Descompactando arquivos e excluindo o arquivo compactado depois

Em alguns casos, os usuários podem querer excluir automaticamente o arquivo compactado após a descompactação para economizar espaço em disco. O comando `x uzr` (atalho para `x zuz uzr`) ajuda a fazer isso.

Por exemplo, para descompactar um arquivo `zip` e excluí-lo automaticamente após a descompactação:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [imagem] mostrando a saída do comando x uzr -->
![x uzr](/pt-br/image/mod/zuz.2_3.webp)

Isso é especialmente útil para lidar com grandes quantidades de arquivos compactados temporários ou tarefas automatizadas, principalmente ao lidar com arquivos grandes ou descompactações frequentes, pois economiza espaço de armazenamento de forma eficaz.

---
[Mais] Para mais informações sobre o módulo zuz, visite o site do x-cmd - x-cmd.com/mod/zuz
