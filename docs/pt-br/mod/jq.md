---
url: /pt-br/mod/jq.md
---
# x jq

O jq é uma ferramenta leve de processamento de JSON desenvolvida por Stephen Dolan em 2012.

`x jq` é um módulo aprimorado baseado no comando jq, projetado para melhorar a experiência do usuário com jq. Os aprimoramentos específicos são os seguintes:
1. Instalação simplificada do comando jq: se o jq não for encontrado no ambiente atual, `x jq` irá baixar e instalar o jq por meio do sistema de pacotes do x-cmd de uma forma que não afeta o ambiente do usuário.
2. Fornece o comando `repl`: oferece uma maneira interativa de ler e explorar dados JSON usando o fzf.

## Exemplo

Exemplo: Extrair o campo name do arquivo JSON

```sh
x jq '.name' data.json
```

Exemplo: Iterar sobre cada elemento no array JSON

```sh
x jq '.items[]' data.json
```

Exemplo: Ative o modo interativo para processar a saída do x ascii

```sh
x ascii --json | x jq r
```

Exemplo: Ative o modo interativo para processar test.json

```sh
x jq r test.json
```

Exemplo: Criar um novo objeto JSON

```sh
x jq -n '{"key":"value"}'
```

Exemplo: Filtrar usuários com idade superior a 18

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x jq open](/pt-br/mod/jq/open.md) | Abrir o site jqplay.org no seu navegador. |
| [x jq repl](/pt-br/mod/jq/repl.md) | Ler e explorar dados JSON usando um visualizador JSON interativo |
| [x jq --cmd](/pt-br/mod/jq/--cmd.md) | Executar o comando jq diretamente |
