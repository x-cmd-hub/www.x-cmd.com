---
url: /pt-pt/mod/jq.md
---
# x jq

O jq é uma ferramenta leve de processamento de JSON desenvolvida por Stephen Dolan em 2012.

`x jq` é um módulo melhorado baseado no comando jq, concebido para melhorar a experiência de utilização do jq. As melhorias específicas são as seguintes:
1. Instalação simplificada do comando jq: se o jq não for encontrado no ambiente atual, `x jq` irá descarregar e instalar o jq através do sistema de pacotes do x-cmd de uma forma que não afeta o ambiente do utilizador.
2. Fornece o comando `repl`: oferece uma forma interativa de ler e explorar dados JSON usando o fzf.

## Exemplos

Exemplo: Extrair o campo name do ficheiro JSON

```sh
x jq '.name' data.json
```

Exemplo: Iterar sobre cada elemento no array JSON

```sh
x jq '.items[]' data.json
```

Exemplo: Ativa o modo interativo para processar a saída do x ascii

```sh
x ascii --json | x jq r
```

Exemplo: Ativa o modo interativo para processar test.json

```sh
x jq r test.json
```

Exemplo: Criar um novo objeto JSON

```sh
x jq -n '{"key":"value"}'
```

Exemplo: Filtrar utilizadores com idade superior a 18

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x jq open](/pt-pt/mod/jq/open.md) | Abrir o site jqplay.org no teu navegador. |
| [x jq repl](/pt-pt/mod/jq/repl.md) | Ler e explorar dados JSON usando um visualizador JSON interativo |
| [x jq --cmd](/pt-pt/mod/jq/--cmd.md) | Executar o comando jq diretamente |
