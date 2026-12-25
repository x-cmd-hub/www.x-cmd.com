---
url: /pt-pt/mod/zuz/cookbook-1.md
---

# x zuz (1) - Ferramenta de compactação e extração multiformato

## Empacotar ficheiros ou diretórios em ficheiros compactados

No uso diário, é frequente precisar empacotar ficheiros ou diretórios. No entanto, formatos de compactação diferentes exigem ferramentas diferentes, e os formatos de comando dessas ferramentas costumam ser inconsistentes.

Por isso, o `x-cmd` desenhou o módulo `x zuz`. É uma ferramenta de compactação e extração multiformato e multiplataforma, desenhada para que tu não precises mais lembrar de vários comandos para formatos de compactação diferentes — usa apenas um comando simples para concluir todas as tarefas com facilidade.

O `x z` é um atalho para o comando `x zuz compress`, usado para empacotar ficheiros ou diretórios especificados e gerar ficheiros compactados no formato indicado.

::: tip
Usa o comando `x z` para compactar
:::

- Por exemplo, compactar o ficheiro `setup.log` no formato `zip`:

    ```sh
    x z log.zip setup.log
    ```

- Por exemplo, empacotar juntos o ficheiro `setup.log` e o diretório `bin/` no formato `tar.gz`:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [imagem] saída do comando x z empacotando ficheiros zip e tar.gz -->
![x z](/pt-pt/image/mod/zuz.1_1.webp)

Seja um único ficheiro ou vários ficheiros e diretórios, o comando `x z` completa automaticamente a tarefa de compactação correspondente — não é preciso se preocupar com qual ferramenta de compactação ou quais opções de comando usar. Basta especificar o formato de compactação desejado e os ficheiros ou diretórios de origem.

## Ver os formatos de ficheiro compactado compatíveis

O módulo `x zuz` tem suporte a vários formatos de compactação, cobrindo as necessidades comuns de compactação e extração. Tu podes ver os formatos de compactação e extração atualmente compatíveis com o comando abaixo:

```sh
x zuz show
```

<!-- [imagem] saída do comando x zuz show -->
![x zuz show](/pt-pt/image/mod/zuz.1_2.webp)

:::: ul
::: li **Formatos de compactação compatíveis**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **Formatos de extração compatíveis**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## Listar o conteúdo dos ficheiros compactados sem extrair

Para conferir com facilidade o conteúdo de um ficheiro compactado, garantir a integridade dos ficheiros ou localizar rapidamente um ficheiro específico, o módulo `x zuz` permite listar os ficheiros dentro dos ficheiros compactados sem extrair o pacote inteiro.

Por exemplo, listar os ficheiros nos ficheiros compactados `log.zip` e `example.tar.gz`:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [imagem] saída do comando x zuz ls -->
![x zuz ls](/pt-pt/image/mod/zuz.1_3.webp)

---
[Mais] Para saber mais sobre o módulo zuz, visita x-cmd.com/mod/zuz
