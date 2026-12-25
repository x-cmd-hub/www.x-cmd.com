---
url: /pt-pt/mod/hash/cookbook-1.md
---

# x hash - calcular checksums de ficheiros

O comando `x hash` serve para calcular os checksums MD5, SHA1, SHA256, SHA384 e SHA512 de ficheiros. Ele aceita vários subcomandos e parâmetros, permitindo calcular checksums de forma flexível conforme a tua necessidade.

## Início rápido

O uso mais simples é indicar direto o caminho do ficheiro:

```bash
x hash <file_path>
```

Isso calcula e imprime o checksum SHA1 do ficheiro. Se o sistema tiver o `shasum`, ele usa o `shasum`; caso contrário, usa o `sha1sum`.

Para calcular outros tipos de checksum, usa os subcomandos a seguir:

::::ul
:::li `md5`
Calcula o checksum MD5
:::

:::li `sha1`
Calcula o checksum SHA1
:::

:::li `sha256`
Calcula o checksum SHA256
:::

:::li `sha384`
Calcula o checksum SHA384
:::

:::li `sha512`
Calcula o checksum SHA512
:::
::::

Por exemplo, para calcular o checksum MD5 de um ficheiro:

```bash
x hash md5 <file_path>
```

## Processar vários ficheiros

O comando `x hash` pode processar vários ficheiros ao mesmo tempo. É só passar os caminhos dos ficheiros como parâmetros em sequência:

```bash
x hash <file1> <file2> <file3>
```

A saída mostra o checksum SHA1 de cada ficheiro, na ordem.

## Ler dados da entrada predefinida

Se tu não precisas indicar um ficheiro, pode ler direto da entrada predefinida para calcular o checksum:

```bash
echo "Hello, world!" | x hash
```

Isso calcula o checksum SHA1 da string "Hello, world!". Da mesma forma, tu podes combinar pipes com outros subcomandos para processar a entrada predefinida.

## Verificação de checksum

O `x hash` oferece os subcomandos `verify` e `assert` para verificação de checksum:

### Comando `verify`

O comando `verify` compara se o checksum de um ficheiro bate com um valor conhecido. Ele infere o algoritmo automaticamente pelo tamanho do checksum.

```bash
x hash verify <file_path> <checksum>
```

Por exemplo:

```bash
x hash verify myfile.txt a1b2c3d4e5f678901234567890abcdef
```

Esse comando imprime o resultado da verificação no log.

### Comando `assert`

O comando `assert` é parecido com o `verify`, mas retorna um código de saída:

- 0: o checksum bate
- 1: o checksum não bate
- 2: não foi possível determinar o algoritmo

::: tip
O comando `assert` pode ser usado de forma prática em scripts para verificação de checksum.
:::

```bash
x hash assert <file_path> <checksum>
```

## Saída de informações (`info`)

O subcomando `info` imprime os checksums MD5, SHA1, SHA256, SHA384 e SHA512 de um ficheiro.

```bash
x hash info <file_path>
```

## Resumo

O comando `x hash` é uma ferramenta poderosa para calcular e verificar checksums de ficheiros com facilidade, indicada para cenários como verificação de integridade de pacotes de software, verificação de consistência de dados etc. a sua interface de linha de comandos concisa e as suas opções flexíveis facilitam o uso e a integração em outros scripts.
