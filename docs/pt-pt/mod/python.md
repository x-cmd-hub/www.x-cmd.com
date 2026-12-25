---
url: /pt-pt/mod/python.md
---
# x python

Comando python melhorado


::: info Estende as opções de 'python'.
Consulta o site https://docs.python.org/ para mais informações.

Consulta `x python --help` para mais informações.
:::

## Introdução



O módulo Python é dedicado a melhorar a experiência de uso do Python por parte de quem trabalha na linha de comandos.



## Procurar consistência



Nos dedicamos a manter a consistência com o comando Python. No entanto, existem aprimoramentos que podem gerar diferenças, por exemplo:


1. `x python me:hi.py`: o módulo Python tentará descarregar o ficheiro do hub para o diretório local antes de executá-lo.
2. Devido ao melhoramento do ponto 1, se tu quiseres executar o ficheiro `me:hi.py` na pasta atual, só poderá hacerlo adicionando `./` na frente: `x python ./me:hi.py`.
3. Consideramos extremamente raro que nomes de diretório contenham ":" e por isso desenhamos assim.



## Adicionar funcionalidade do GPT



Se tu quiseres saber como obter uma certa funcionalidade usando o comando Python, pode usar o "co" (copilot, abreviado como `,`). Por exemplo, `x python , How to set up an HTTP server to serve all contents located in $HOME` retornará `python -m http.server --directory "$HOME"`.



Se tu precisares consultar o código correspondente, pode usar o "coco" (code copilot, abreviado como `,,`):


1. `x python ,, Put file names in $HOME directory into a dict`.
2. Vamos usar o interpretador Python local para fazer o lint e verificar a correção da sintaxe. Se houver algum problema, o utilizador pode empacotar o problema e o código para devolver ao GPT e perguntar de novo.

## Utilização

```sh
x python <#1> <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Script python |
| `#n` | Estende os subcomandos ou opções do `python` |
