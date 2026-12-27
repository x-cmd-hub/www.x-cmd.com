---
url: /pt-pt/mod/nano.md
---
# x nano

Encapsula o editor nano com instalação automática sob demanda. No macOS, ao detectar o pico do sistema (disfarçado de nano), muda automaticamente para o GNU nano mais completo. Suporta todos os argumentos de linha de comando nativos do nano.


::: tip Para posicionar o cursor em uma linha específica de um arquivo, coloque o número da linha com
'+' antes do nome do arquivo. O número da coluna pode ser adicionado após uma vírgula.

Quando o nome do arquivo é '-', o nano lê os dados da entrada padrão.
:::

::: tip No macOS, o "nano" do sistema é na verdade pico, que não consegue carregar arquivos de
configuração nanorc. Este comando detecta o pico automaticamente e baixa o GNU nano para

uso direto sem afetar o sistema.
:::


## Exemplos

Editar myfile.txt com nano

```sh
x nano myfile.txt
```

Abrir o arquivo e posicionar o cursor na linha 10

```sh
x nano +10 myfile.txt
```

Abrir o arquivo e posicionar o cursor na linha 10, coluna 5

```sh
x nano +10,5 myfile.txt
```

Abrir menu com documentação do nano e links de recursos

```sh
x nano --open
```

## Utilização

```sh
x nano <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o comando `nano` e suas opções |
