---
url: /pt-pt/mod/zuz/cookbook-2.md
---

# x zuz (2) - Descompacte vários ficheiros com facilidade

## Descompactar ficheiros no diretório atual

O `x uz` é um atalho para o comando `x zuz decompress`, usado para descompactar ficheiros no diretório atual ou num diretório especificado. Esse comando permite que tu descompactes ficheiros com facilidade, sem se preocupar com o formato específico ou a ferramenta de descompactação.

Por exemplo, para descompactar um ficheiro `zip` e extrair o conteúdo para o diretório atual:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [imagem] mostrando a saída do comando x uz descompactando para o diretório atual -->
![x uz 1](/pt-pt/image/mod/zuz.2_1.webp)

Independentemente do formato do ficheiro compactado, o `x uz` seleciona automaticamente o método de descompactação adequado com base na extensão do ficheiro.

## Descompactar ficheiros num diretório especificado

O `x uz` tem suporte a descompactar ficheiros num diretório especificado; basta informar o caminho do diretório de destino.

Por exemplo, para descompactar um ficheiro `zip` e extrair o conteúdo para o diretório `./gh`:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [imagem] mostrando a saída do comando x uz descompactando para um diretório especificado -->
![x uz 2](/pt-pt/image/mod/zuz.2_2.webp)

Se o diretório `./gh` não existir, o `x uz` o cria automaticamente, garantindo que os ficheiros sejam extraídos corretamente para o local indicado.

## Descompactar ficheiros e excluir o ficheiro compactado depois

Em alguns casos, os utilizadores podem querer excluir automaticamente o ficheiro compactado após a descompactação para economizar espaço em disco. O comando `x uzr` (atalho para `x zuz uzr`) ajuda a fazer isso.

Por exemplo, para descompactar um ficheiro `zip` e excluí-lo automaticamente após a descompactação:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [imagem] mostrando a saída do comando x uzr -->
![x uzr](/pt-pt/image/mod/zuz.2_3.webp)

Isso é especialmente útil para lidar com grandes quantidades de ficheiros compactados temporários ou tarefas automatizadas, principalmente ao lidar com ficheiros grandes ou descompactações frequentes, pois economiza espaço de armazenamento de forma eficaz.

---
[Mais] Para mais informações sobre o módulo zuz, visita o site do x-cmd - x-cmd.com/mod/zuz
