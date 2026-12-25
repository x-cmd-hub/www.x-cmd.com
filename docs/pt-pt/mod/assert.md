---
url: /pt-pt/mod/assert.md
---
# x assert

Ferramenta de asserção de testes para verificar os resultados dos testes.



Devolve um código de saída diferente de zero em caso de falha.

Projeto: https://github.com/x-bash/assert


::: tip Boas práticas de teste:
1. Usa 'x assert -- [ test ]' para o sucesso do comando
2. Usa 'x assert ! cmd' para falhas esperadas
3. Coloca as variáveis entre aspas: 'x assert === "$a" "$b"'
4. Nega com ^: 'x assert is-file ^nonexist'
5. Fuga de variáveis: 'x assert var save' → chamar a função → 'x assert var cmp'
:::


## Exemplos

Teste: verificar se o comando é bem-sucedido com retorno 0

```sh
x assert true [ 1 -eq 1 ]
```

Teste: verificar se o comando falha com um valor diferente de zero

```sh
x assert ! false
```

Teste: ignorar o stderr e verificar se o comando é bem-sucedido

```sh
x assert exit-0 noisy_cmd
```

Teste: verificar em lote se vários valores são inteiros

```sh
x assert is-int 1 2 3 4 5
```

Teste: verificar em lote vários números de vírgula flutuante

```sh
x assert is-float 3.14 2.718 0.5
```

Teste: verificar em lote vários inteiros positivos (&gt;0)

```sh
x assert is-positive 42 100 999
```

Teste: verificar em lote se várias variáveis estão definidas

```sh
x assert is-set HOME PATH USER
```

Teste: verificar em lote se várias variáveis NÃO estão definidas (negação ^)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

Teste: verificar se vários valores são todos iguais (3+)

```sh
x assert === "$a" "$b" "$c" "$d"
```

Teste: verificar se o valor está entre vários candidatos

```sh
x assert == "$status" pending running completed failed
```

Teste: correspondência com expressão regular complexa

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

Teste: o glob corresponde a qualquer um de vários padrões (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Teste: verificar em lote se vários ficheiros existem

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Teste: verificar em lote se vários diretórios existem

```sh
x assert is-folder /tmp /var /home
```

Teste: verificar em lote se vários ficheiros NÃO existem (negação ^)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

Teste: verificar a saída em stdout (heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

Teste: verificar a saída em stdout (pipe)

```sh
echo expected | x assert stdout cat
```

Teste: verificar a saída em stderr

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

Teste: verificar um código de saída personalizado

```sh
x assert return-42 mycmd
```

Teste: guardar um snapshot das variáveis

```sh
x assert var save
```

Teste: comparar snapshots (detetar fugas de variáveis)

```sh
x assert var cmp
```

Teste: detetar se uma função modifica acidentalmente variáveis globais

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

Teste: permitir a nova variável my_func_result (+declarar)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

Teste: permitir que count e status mudem (:declarar)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

Teste: verificar se o comando falha com um código de saída específico

```sh
x assert exit-42 false
```

Teste: combinar várias asserções numa validação complexa

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Utilização

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--`, `true` | Espera que o comando seja bem-sucedido (retorno 0). Exemplo: x assert -- [ -f file ] |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x assert set-errexit](/pt-pt/mod/assert/set-errexit.md) | Ativar o modo errexit: sair imediatamente do script quando uma asserção falha |
| [x assert unset-errexit](/pt-pt/mod/assert/unset-errexit.md) | Desativar o modo errexit |
| [x assert var](/pt-pt/mod/assert/var.md) | Snapshot de variáveis: save guarda, cmp compara alterações (+novo/-removido/:alterado), print mostra |
| [x assert is-nonempty](/pt-pt/mod/assert/is-nonempty.md) | Espera que o ficheiro não esteja vazio (tamanho &gt; 0) |
| [x assert is-int](/pt-pt/mod/assert/is-int.md) | Espera inteiro(s). Suporta vários valores |
| [x assert is-float](/pt-pt/mod/assert/is-float.md) | Espera número(s) de vírgula flutuante |
| [x assert is-positive](/pt-pt/mod/assert/is-positive.md) | Espera um inteiro positivo (&gt;0). Nota: 0 não é positivo |
| [x assert is-eq](/pt-pt/mod/assert/is-eq.md) | Espera que dois valores sejam iguais |
| [x assert is-set](/pt-pt/mod/assert/is-set.md) | Espera que a variável esteja definida. Usa ^var para verificar se não está definida |
| [x assert is-exsited](/pt-pt/mod/assert/is-exsited.md) | Espera que o ficheiro/diretório exista |
| [x assert is-file](/pt-pt/mod/assert/is-file.md) | Espera um ficheiro regular |
| [x assert is-folder](/pt-pt/mod/assert/is-folder.md) | Espera um diretório |
| [x assert is-pipe](/pt-pt/mod/assert/is-pipe.md) | Espera um pipe com nome (FIFO) |
| [x assert is-socket](/pt-pt/mod/assert/is-socket.md) | Espera um ficheiro de socket |
| [x assert is-link](/pt-pt/mod/assert/is-link.md) | Espera uma ligação simbólica |
| [x assert is-readable](/pt-pt/mod/assert/is-readable.md) | Espera que o ficheiro seja legível |
| [x assert is-writable](/pt-pt/mod/assert/is-writable.md) | Espera que o ficheiro seja gravável |
| [x assert is-executable](/pt-pt/mod/assert/is-executable.md) | Espera que o ficheiro seja executável |
| [x assert ===](/pt-pt/mod/assert/===.md) | Espera que todos os valores sejam iguais |
| [x assert ==](/pt-pt/mod/assert/==.md) | Espera que o primeiro valor corresponda a um item da lista |
| [x assert =-](/pt-pt/mod/assert/=-.md) | Espera que o valor corresponda ao padrão case (glob) |
| [x assert ==-](/pt-pt/mod/assert/==-.md) | Espera que o valor esteja incluído nos valores fornecidos (sem distinção entre maiúsculas e minúsculas) |
| [x assert stdout](/pt-pt/mod/assert/stdout.md) | Espera que o stdout seja igual ao conteúdo do stdin (estilo heredoc) |
| [x assert stderr](/pt-pt/mod/assert/stderr.md) | Espera que o stderr seja igual ao conteúdo do stdin |
| [x assert ypart](/pt-pt/mod/assert/ypart.md) | Espera que o conteúdo yml contenha ou seja igual ao esperado |
