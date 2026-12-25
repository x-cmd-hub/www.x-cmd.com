---
url: /pt-pt/mod/hashdir.md
---
# x hashdir

Calcula um hash criptográfico do conteúdo de um diretório, percorrendo

recursivamente todos os ficheiros e subdiretórios. A saída inclui o valor do

hash e o caminho relativo de cada ficheiro, permitindo verificar a

integridade do diretório ou detetar alterações ao longo do tempo.



O algoritmo predefinido é MD5, caso não seja especificado.


::: tip Formato de saída: "&lt;hash&gt; &lt;caminho_relativo&gt;"
Os diretórios são listados sem hash (apenas o caminho)

Os ficheiros são ordenados alfabeticamente para uma saída consistente
:::


## Exemplos

Exemplo: calcular o hash MD5 do conteúdo do diretório (algoritmo predefinido)

```sh
x hashdir /path/to/dir
```

Exemplo: calcular o hash MD5 do diretório

```sh
x hashdir --md5 /path/to/dir
```

Exemplo: calcular o hash SHA1 do diretório

```sh
x hashdir --sha1 /path/to/dir
```

Exemplo: calcular o hash SHA256 do diretório

```sh
x hashdir --sha256 /path/to/dir
```

Exemplo: calcular o hash SHA384 do diretório

```sh
x hashdir --sha384 /path/to/dir
```

Exemplo: calcular o hash SHA512 do diretório

```sh
x hashdir --sha512 /path/to/dir
```

Exemplo: guardar o hash do diretório num ficheiro para comparação posterior

```sh
x hashdir --sha1 ./project > project.sha1
```

Exemplo: comparar o hash atual do diretório com os valores esperados

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Exemplo: criar um hash de referência para controlo de versões

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

Exemplo: calcular o hash SHA512 do diretório web

```sh
x hashdir --sha512 /var/www
```

Exemplo: calcular o hash do diretório de configuração

```sh
x hashdir --sha256 /etc/nginx
```

Exemplo: listar os hashes do diretório atual ordenados por nome de ficheiro

```sh
x hashdir --md5 . | sort
```

Exemplo: calcular e guardar o hash do diretório de cópia de segurança

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

Exemplo: comparar os diretórios de código-fonte e de distribuição

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

Exemplo: rastrear as alterações do diretório no git

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Utilização

```sh
x hashdir [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--md5` |  | Calcular o hash do diretório com o algoritmo MD5 (predefinido) |
| `--sha1` |  | Calcular o hash do diretório com o algoritmo SHA1 |
| `--sha256` |  | Calcular o hash do diretório com o algoritmo SHA256 |
| `--sha384` |  | Calcular o hash do diretório com o algoritmo SHA384 |
| `--sha512` |  | Calcular o hash do diretório com o algoritmo SHA512 |
