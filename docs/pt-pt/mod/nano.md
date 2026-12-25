---
url: /pt-pt/mod/nano.md
---
# x nano

Encapsula o editor nano com instalação automática a pedido. No macOS, ao detetar o pico do sistema (disfarçado de nano), muda automaticamente para o GNU nano, mais completo. Tem suporte a todos os argumentos de linha de comandos nativos do nano.


::: tip Para posicionar o cursor numa linha específica de um ficheiro, coloca o número da linha com
'+' antes do nome do ficheiro. O número da coluna pode ser acrescentado após uma vírgula.

Quando o nome do ficheiro é '-', o nano lê os dados da entrada padrão.
:::

::: tip No macOS, o "nano" do sistema é na verdade o pico, que não consegue carregar ficheiros de
configuração nanorc. Este comando deteta o pico automaticamente e descarrega o GNU nano para

utilização direta sem afetar o sistema.
:::


## Exemplos

Editar myfile.txt com o nano

```sh
x nano myfile.txt
```

Abrir o ficheiro e posicionar o cursor na linha 10

```sh
x nano +10 myfile.txt
```

Abrir o ficheiro e posicionar o cursor na linha 10, coluna 5

```sh
x nano +10,5 myfile.txt
```

Abrir menu com documentação do nano e ligações para recursos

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
| `#n` | Estende o comando `nano` e as suas opções |
