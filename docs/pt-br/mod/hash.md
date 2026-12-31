---
url: /pt-br/mod/hash.md
---
# x hash

Calcula somas de verificação criptográficas para arquivos ou entrada pela entrada padrão.

Suporta os algoritmos MD5, SHA1, SHA256, SHA384 e SHA512.

Detecta automaticamente as ferramentas do sistema disponíveis (md5sum, sha1sum, shasum, etc.)

e recorre às ferramentas cosmo se necessário.



Pode verificar a integridade dos arquivos com assert (com saída) ou match (silencioso, para scripts).


::: tip Algoritmos suportados:
- md5: 32 caracteres hexadecimais (128 bits)
- sha1: 40 caracteres hexadecimais (160 bits)
- sha256: 64 caracteres hexadecimais (256 bits)
- sha384: 96 caracteres hexadecimais (384 bits)
- sha512: 128 caracteres hexadecimais (512 bits)



Use "assert" para uma saída de verificação legível por humanos.

Use "match" para scripts (retorna 0/1/2, sem saída).

"verify" é um alias de "assert".
:::


## Exemplo

Exemplo: calcular o hash SHA1 de file.txt

```sh
x hash file.txt
```

Exemplo: calcular o hash MD5 do arquivo

```sh
x hash md5 file.txt
```

Exemplo: calcular o hash SHA1 do arquivo

```sh
x hash sha1 file.txt
```

Exemplo: calcular o hash SHA256 do arquivo

```sh
x hash sha256 file.txt
```

Exemplo: calcular o hash SHA384 do arquivo

```sh
x hash sha384 file.txt
```

Exemplo: calcular o hash SHA512 do arquivo

```sh
x hash sha512 file.txt
```

Exemplo: imprimir todos os tipos de hash (MD5/SHA1/SHA256/SHA384/SHA512) do arquivo

```sh
x hash info file.txt
```

Exemplo: calcular o hash de um texto por pipe

```sh
echo "hello" | x hash
```

Exemplo: calcular o SHA256 de uma string sem quebra de linha

```sh
echo -n "password" | x hash sha256
```

Exemplo: calcular o MD5 de vários arquivos .txt

```sh
x hash md5 *.txt
```

Exemplo: calcular o SHA256 para vários tipos de arquivo

```sh
x hash sha256 *.py *.sh
```

Exemplo: verificar o hash MD5 do arquivo (mostra a mensagem de correspondência ou divergência)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

Exemplo: verificar o hash do arquivo (alias de assert)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

Exemplo: comparar o hash do arquivo silenciosamente (retorna 0 se corresponder, 1 se não, para scripts)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

Exemplo: verificar se o hash do arquivo mudou em relação ao esperado

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

Exemplo: verificar a integridade de um arquivo ISO baixado

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

Exemplo: instalar as ferramentas de hash do cosmo para um desempenho mais rápido

```sh
x hash speedup
```

Exemplo: calcular o hash de um arquivo do sistema para auditoria

```sh
x hash md5 /etc/passwd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hash md5](/pt-br/mod/hash/md5.md) | Calcular a soma de hash MD5 (128 bits, 32 caracteres hexadecimais) |
| [x hash sha1](/pt-br/mod/hash/sha1.md) | Calcular a soma de hash SHA1 (160 bits, 40 caracteres hexadecimais) |
| [x hash sha256](/pt-br/mod/hash/sha256.md) | Calcular a soma de hash SHA256 (256 bits, 64 caracteres hexadecimais) |
| [x hash sha384](/pt-br/mod/hash/sha384.md) | Calcular a soma de hash SHA384 (384 bits, 96 caracteres hexadecimais) |
| [x hash sha512](/pt-br/mod/hash/sha512.md) | Calcular a soma de hash SHA512 (512 bits, 128 caracteres hexadecimais) |
| [x hash info](/pt-br/mod/hash/info.md) | Imprimir todos os tipos de hash (MD5, SHA1, SHA256, SHA384, SHA512) do arquivo |
| [x hash assert](/pt-br/mod/hash/assert.md) | Verifica o hash do arquivo em relação ao valor esperado (detecta o algoritmo automaticamente pelo comprimento). Mostra a correspondência ou divergência na saída de log. Retorna 0 se corresponder e 1 se não. "verify" é um alias de "assert". |
| [x hash match](/pt-br/mod/hash/match.md) | Comparar o hash do arquivo com o valor esperado silenciosamente (para scripts). Retorna 0 se corresponder, 1 se não e 2 se o algoritmo for desconhecido. Sem saída. |
| [x hash speedup](/pt-br/mod/hash/speedup.md) | Instalar as ferramentas de hash do cosmo para um desempenho mais rápido |
