---
url: /pt-br/mod/rm/cookbook-1.md
---

# x rm - Experiência de exclusão de arquivos mais segura e flexível

O comando `rm` é uma ferramenta fundamental em sistemas Linux/Unix para excluir arquivos e diretórios. No entanto, uma vez executado, a recuperação dos dados costuma ser muito difícil com o `rm` nativo, o que exige operar com cuidado extra. O módulo `rm` do `x-cmd` aprimora o comando `rm` nativo, oferecendo uma exclusão de arquivos mais segura e flexível, especialmente adequada para cenários com requisitos mais altos de segurança de dados.

## Principais recursos

::::ul
:::li Filtro de arquivos vazios (`x rm -e`)
A opção `x rm -e` ou `x rm --empty` permite excluir apenas arquivos vazios (arquivos de 0 byte). Isso é muito útil em cenários como limpar arquivos temporários e arquivos de log, evitando a exclusão acidental de dados importantes. Você pode combiná-la com outras opções do `rm`; por exemplo, `x rm -e -r /tmp/logs` exclui recursivamente todos os arquivos e diretórios vazios sob `/tmp/logs`.
:::

:::li Modo pipe (`x rm -` ou `x rm --pipe`)
`x rm -` ou `x rm --pipe` ativa o modo pipe, permitindo ler a lista de arquivos da entrada padrão (stdin) para exclusão. Isso permite combinar o `x rm` com outros comandos para operações de exclusão em lote mais complexas. Por exemplo, `find . -name "*.bak" | x rm -` exclui todos os arquivos terminados em `.bak` no diretório atual. No modo pipe, o `x rm` divide a entrada por linhas, tratando cada linha como um caminho de arquivo.
:::

:::li Totalmente compatível com o comando `rm` nativo
O `x rm` é totalmente compatível com todos os comandos e opções do `rm` nativo, então você pode usar o `x rm` como se fosse o `rm` nativo. Por exemplo, `x rm -r /path/to/directory` tem o mesmo efeito que `rm -r /path/to/directory`.
:::
::::

## Exemplos de uso detalhados

1.  **Excluir um único arquivo**:

    ```bash
    x rm file.txt
    ```

    Isso exclui o arquivo chamado `file.txt`.

2.  **Excluir vários arquivos**:

    ```bash
    x rm file1.txt file2.txt file3.txt
    ```

    Isso exclui os três arquivos `file1.txt`, `file2.txt` e `file3.txt`.

3.  **Excluir um diretório e seu conteúdo recursivamente**:

    ```bash
    x rm -r directory
    ```

    Isso exclui o diretório chamado `directory` e todos os seus subdiretórios e arquivos.

4.  **Forçar a exclusão do arquivo sem prompt de confirmação**:

    ```bash
    x rm -f file.txt
    ```

    Isso força a exclusão de `file.txt`, mesmo que o arquivo seja somente leitura, sem nenhum prompt.

5.  **Excluir apenas arquivos vazios**:

    ```bash
    x rm -e file1.txt file2.txt
    ```

    Isso exclui `file1.txt` e `file2.txt` se estiverem vazios; se os arquivos não estiverem vazios, eles não serão excluídos.
    Se o file1.txt não existir, um aviso será emitido: `rm:warn "File not found -> file1.txt`

6.  **Ler a lista de arquivos da entrada padrão e excluir**:

    ```bash
    echo "file1.txt\nfile2.txt" | x rm -
    ```

    Isso exclui os dois arquivos `file1.txt` e `file2.txt`.

7.  **Combinar com o comando `find` para excluir arquivos específicos**:

    ```bash
    find . -name "*.log" -print0 | x args -0 x rm -f --
    ```
    Ou, de forma mais simples
    ```bash
    find . -name "*.log" | x rm --pipe
    ```

    Isso exclui todos os arquivos terminados em `.log` no diretório atual.

8.  **Excluir grandes quantidades de arquivos (otimizado)**
    ```bash
    find . -name "*.log" | x rm -
    ```
    Ao excluir grandes quantidades de arquivos, o modo pipe evita o problema dos argumentos de linha de comando ficarem longos demais. O `x rm` é otimizado internamente para processar listas de arquivos em lotes.

## Perguntas frequentes

::::ul
:::li Qual a diferença entre o `x rm` e o `rm` nativo?
O `x rm` é uma versão aprimorada do `rm`, que adiciona principalmente o suporte a filtro de arquivos vazios e ao modo pipe, permanecendo totalmente compatível com todos os recursos do `rm` nativo.
:::

:::li O `x rm` oferece a funcionalidade de lixeira?
O `x rm` em si não oferece a funcionalidade de lixeira. Se você precisar dela, considere usar outras ferramentas como o `trash-cli`.
:::

:::li Como evitar a exclusão acidental de arquivos?
- Use `x rm -e` para excluir apenas arquivos vazios.
- Verifique com cuidado a lista de arquivos antes de executar as operações de exclusão.
- Faça backup dos dados importantes com regularidade.
:::
::::

## Resumo

O módulo `rm` do `x-cmd` aumenta a segurança e a flexibilidade do comando `rm` ao oferecer recursos como o filtro de arquivos vazios e o modo pipe. Seja para o gerenciamento diário de arquivos ou para a escrita de scripts mais complexos, o `x rm` pode ser sua ferramenta mais confiável e eficiente. Esperamos que este guia ajude você a começar rápido com o `x rm` e a gerenciar seus arquivos de forma segura e eficiente!
