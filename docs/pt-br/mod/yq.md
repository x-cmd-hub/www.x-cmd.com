---
url: /pt-br/mod/yq.md
---
# x yq

yq (YAML Query) é um processador leve para YAML, JSON e XML, usado principalmente para consultar e extrair dados YAML.

`x yq` é um módulo de aprimoramento baseado no comando yq, projetado para melhorar a experiência de uso do yq. Os aprimoramentos específicos são os seguintes:
1. Instalação simplificada do comando yq: Se o yq não for encontrado no ambiente atual, o `x yq` irá baixar e instalar o yq através do sistema de pacotes do x-cmd de uma forma que não afeta o ambiente do usuário.
2. Fornece o comando `repl`: oferece uma forma interativa de ler e explorar dados YAML usando o fzf.

## Exemplo

Ativar o modo interativo para processar os resultados do comando `x ascii --yml`

```sh
x ascii --yml | x yq r
```

Ativar o modo interativo para processar test.yml

```sh
x yq r test.yml
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x yq repl](/pt-br/mod/yq/repl.md) | Ler e explorar dados YAML usando um visualizador YAML interativo |
| [x yq --cmd](/pt-br/mod/yq/--cmd.md) | Executar o comando yq diretamente |
