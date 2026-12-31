---
url: /pt-br/mod/assert.md
---
# x assert

Ferramenta de asserção de teste para verificar os resultados dos testes.



Retorna um código de saída diferente de zero em caso de falha.

Projeto: https://github.com/x-bash/assert


::: tip Boas práticas de teste:
1. Use 'x assert -- [ test ]' para sucesso do comando
2. Use 'x assert ! cmd' para falhas esperadas
3. Coloque as variáveis entre aspas: 'x assert === "$a" "$b"'
4. Negue com ^: 'x assert is-file ^nonexist'
5. Vazamento de variáveis: 'x assert var save' → chamar a função → 'x assert var cmp'
:::


## Exemplo

Teste: verificar se o comando é bem-sucedido com retorno 0

```sh
x assert true [ 1 -eq 1 ]
```

Teste: verificar se o comando falha com valor diferente de zero

```sh
x assert ! false
```

Teste: ignorar stderr e verificar se o comando é bem-sucedido

```sh
x assert exit-0 noisy_cmd
```

Teste: verificar em lote que vários valores são inteiros

```sh
x assert is-int 1 2 3 4 5
```

Teste: verificar em lote vários números de ponto flutuante

```sh
x assert is-float 3.14 2.718 0.5
```

Teste: verificar em lote vários inteiros positivos (&gt;0)

```sh
x assert is-positive 42 100 999
```

Teste: verificar em lote que várias variáveis estejam definidas

```sh
x assert is-set HOME PATH USER
```

Teste: verificar em lote que várias variáveis NÃO estejam definidas (negação ^)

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

Teste: glob corresponde a qualquer um de vários padrões (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Teste: verificar em lote que vários arquivos existam

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Teste: verificar em lote que vários diretórios existam

```sh
x assert is-folder /tmp /var /home
```

Teste: verificar em lote que vários arquivos NÃO existam (negação ^)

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

Teste: salvar um instantâneo das variáveis

```sh
x assert var save
```

Teste: comparar instantâneos (detectar vazamento de variáveis)

```sh
x assert var cmp
```

Teste: detectar se uma função modifica acidentalmente variáveis globais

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

Teste: combinar várias asserções para uma validação complexa

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Uso

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--`, `true` | Espera que o comando seja bem-sucedido (retorno 0). Exemplo: x assert -- [ -f file ] |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x assert set-errexit](/pt-br/mod/assert/set-errexit.md) | Ativar o modo errexit: sair do script imediatamente quando uma asserção falha |
| [x assert unset-errexit](/pt-br/mod/assert/unset-errexit.md) | Desativar o modo errexit |
| [x assert var](/pt-br/mod/assert/var.md) | Instantâneo de variáveis: save salva, cmp compara mudanças (+novo/-removido/:alterado), print exibe |
| [x assert is-nonempty](/pt-br/mod/assert/is-nonempty.md) | Espera que o arquivo não esteja vazio (tamanho &gt; 0) |
| [x assert is-int](/pt-br/mod/assert/is-int.md) | Espera inteiro(s). Suporta vários valores |
| [x assert is-float](/pt-br/mod/assert/is-float.md) | Espera ponto flutuante(s) |
| [x assert is-positive](/pt-br/mod/assert/is-positive.md) | Espera inteiro positivo (&gt;0). Observação: 0 não é positivo |
| [x assert is-eq](/pt-br/mod/assert/is-eq.md) | Espera que dois valores sejam iguais |
| [x assert is-set](/pt-br/mod/assert/is-set.md) | Espera que a variável esteja definida. Use ^var para verificar indefinida |
| [x assert is-exsited](/pt-br/mod/assert/is-exsited.md) | Espera que o arquivo/diretório exista |
| [x assert is-file](/pt-br/mod/assert/is-file.md) | Espera um arquivo regular |
| [x assert is-folder](/pt-br/mod/assert/is-folder.md) | Espera um diretório |
| [x assert is-pipe](/pt-br/mod/assert/is-pipe.md) | Espera um pipe nomeado (FIFO) |
| [x assert is-socket](/pt-br/mod/assert/is-socket.md) | Espera um arquivo de socket |
| [x assert is-link](/pt-br/mod/assert/is-link.md) | Espera um link simbólico |
| [x assert is-readable](/pt-br/mod/assert/is-readable.md) | Espera que o arquivo seja legível |
| [x assert is-writable](/pt-br/mod/assert/is-writable.md) | Espera que o arquivo seja gravável |
| [x assert is-executable](/pt-br/mod/assert/is-executable.md) | Espera que o arquivo seja executável |
| [x assert ===](/pt-br/mod/assert/===.md) | Espera que todos os valores sejam iguais |
| [x assert ==](/pt-br/mod/assert/==.md) | Espera que o primeiro valor corresponda a um item da lista |
| [x assert =-](/pt-br/mod/assert/=-.md) | Espera que o valor corresponda ao padrão de caixa (glob) |
| [x assert ==-](/pt-br/mod/assert/==-.md) | Espera que o valor esteja incluído nos valores fornecidos (sem diferenciar maiúsculas) |
| [x assert stdout](/pt-br/mod/assert/stdout.md) | Espera que stdout seja igual ao conteúdo de stdin (estilo heredoc) |
| [x assert stderr](/pt-br/mod/assert/stderr.md) | Espera que stderr seja igual ao conteúdo de stdin |
| [x assert ypart](/pt-br/mod/assert/ypart.md) | Espera que o conteúdo yml contenha ou seja igual ao esperado |
