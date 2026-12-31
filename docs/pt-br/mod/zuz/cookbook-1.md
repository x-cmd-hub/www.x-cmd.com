---
url: /pt-br/mod/zuz/cookbook-1.md
---

# x zuz (1) - Ferramenta de compactação e extração multiformato

## Empacotando arquivos ou diretórios em arquivos compactados

No uso diário, é frequente precisar empacotar arquivos ou diretórios. No entanto, formatos de compactação diferentes exigem ferramentas diferentes, e os formatos de comando dessas ferramentas costumam ser inconsistentes.

Por isso, o `x-cmd` desenhou o módulo `x zuz`. É uma ferramenta de compactação e extração multiformato e multiplataforma, desenhada para que você não precise mais lembrar de vários comandos para formatos de compactação diferentes — use apenas um comando simples para concluir todas as tarefas com facilidade.

O `x z` é um atalho para o comando `x zuz compress`, usado para empacotar arquivos ou diretórios especificados e gerar arquivos compactados no formato indicado.

::: tip
Use o comando `x z` para compactar
:::

- Por exemplo, compactar o arquivo `setup.log` no formato `zip`:

    ```sh
    x z log.zip setup.log
    ```

- Por exemplo, empacotar juntos o arquivo `setup.log` e o diretório `bin/` no formato `tar.gz`:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [imagem] saída do comando x z empacotando arquivos zip e tar.gz -->
![x z](/pt-br/image/mod/zuz.1_1.webp)

Seja um único arquivo ou vários arquivos e diretórios, o comando `x z` completa automaticamente a tarefa de compactação correspondente — não é preciso se preocupar com qual ferramenta de compactação ou quais opções de comando usar. Basta especificar o formato de compactação desejado e os arquivos ou diretórios de origem.

## Ver os formatos de arquivo compactado suportados

O módulo `x zuz` suporta vários formatos de compactação, cobrindo as necessidades comuns de compactação e extração. Você pode ver os formatos de compactação e extração atualmente suportados com o comando abaixo:

```sh
x zuz show
```

<!-- [imagem] saída do comando x zuz show -->
![x zuz show](/pt-br/image/mod/zuz.1_2.webp)

:::: ul
::: li **Formatos de compactação suportados**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **Formatos de extração suportados**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## Listando o conteúdo dos arquivos compactados sem extrair

Para conferir com facilidade o conteúdo de um arquivo compactado, garantir a integridade dos arquivos ou localizar rapidamente um arquivo específico, o módulo `x zuz` permite listar os arquivos dentro dos arquivos compactados sem extrair o pacote inteiro.

Por exemplo, listar os arquivos nos arquivos compactados `log.zip` e `example.tar.gz`:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [imagem] saída do comando x zuz ls -->
![x zuz ls](/pt-br/image/mod/zuz.1_3.webp)

---
[Mais] Para saber mais sobre o módulo zuz, visite x-cmd.com/mod/zuz
