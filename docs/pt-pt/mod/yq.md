---
url: /pt-pt/mod/yq.md
---
# x yq

yq (YAML Query) é um processador leve para YAML, JSON e XML, usado principalmente para consultar e extrair dados YAML.

`x yq` é um módulo de melhoria baseado no comando yq, concebido para melhorar a experiência de utilização do yq. As melhorias específicas são as seguintes:
1. Instalação simplificada do comando yq: Se o yq não for encontrado no ambiente atual, o `x yq` irá descarregar e instalar o yq através do sistema de pacotes do x-cmd de uma forma que não afeta o ambiente do utilizador.
2. Fornece o comando `repl`: oferece uma forma interativa de ler e explorar dados YAML com o fzf.

## Exemplos

Ativar o modo interativo para processar os resultados do comando `x ascii --yml`

```sh
x ascii --yml | x yq r
```

Ativar o modo interativo para processar test.yml

```sh
x yq r test.yml
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x yq repl](/pt-pt/mod/yq/repl.md) | Ler e explorar dados YAML com um visualizador YAML interativo |
| [x yq --cmd](/pt-pt/mod/yq/--cmd.md) | Executar o comando yq diretamente |
