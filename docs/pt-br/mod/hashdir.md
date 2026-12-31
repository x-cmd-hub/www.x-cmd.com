---
url: /pt-br/mod/hashdir.md
---
# x hashdir

Calcula um hash criptográfico do conteúdo de um diretório percorrendo

recursivamente todos os arquivos e subdiretórios. A saída inclui o valor do

hash e o caminho relativo de cada arquivo, permitindo verificar a

integridade do diretório ou detectar mudanças ao longo do tempo.



O algoritmo padrão é MD5, caso não seja especificado.


::: tip Formato de saída: "&lt;hash&gt; &lt;caminho_relativo&gt;"
Os diretórios são listados sem hash (apenas o caminho)

Os arquivos são ordenados alfabeticamente para uma saída consistente
:::


## Exemplo

Exemplo: calcular o hash MD5 do conteúdo do diretório (algoritmo padrão)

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

Exemplo: salvar o hash do diretório em um arquivo para comparação posterior

```sh
x hashdir --sha1 ./project > project.sha1
```

Exemplo: comparar o hash atual do diretório com os valores esperados

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Exemplo: criar um hash de referência para controle de versão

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

Exemplo: listar os hashes do diretório atual ordenados por nome de arquivo

```sh
x hashdir --md5 . | sort
```

Exemplo: calcular e salvar o hash do diretório de backup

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

## Uso

```sh
x hashdir [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--md5` |  | Calcular o hash do diretório com o algoritmo MD5 (padrão) |
| `--sha1` |  | Calcular o hash do diretório com o algoritmo SHA1 |
| `--sha256` |  | Calcular o hash do diretório com o algoritmo SHA256 |
| `--sha384` |  | Calcular o hash do diretório com o algoritmo SHA384 |
| `--sha512` |  | Calcular o hash do diretório com o algoritmo SHA512 |
