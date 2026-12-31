---
url: /pt-br/mod/python.md
---
# x python

Comando python aprimorado


::: info Estende as opções de 'python'.
Consulte o site https://docs.python.org/ para mais informações.

Consulte `x python --help` para mais informações.
:::

## Introdução



O módulo Python é dedicado a aprimorar a experiência de uso do Python por parte de quem trabalha na linha de comando.



## Buscando consistência



Nos dedicamos a manter a consistência com o comando Python. No entanto, existem aprimoramentos que podem gerar diferenças, por exemplo:


1. `x python me:hi.py`: o módulo Python tentará baixar o arquivo do hub para o diretório local antes de executá-lo.
2. Devido ao aprimoramento do ponto 1, se você quiser executar o arquivo `me:hi.py` na pasta atual, só poderá hacerlo adicionando `./` na frente: `x python ./me:hi.py`.
3. Consideramos extremamente raro que nomes de diretório contenham ":" e por isso desenhamos assim.



## Adicionando funcionalidade do GPT



Se você quiser saber como obter uma certa funcionalidade usando o comando Python, pode usar o "co" (copilot, abreviado como `,`). Por exemplo, `x python , How to set up an HTTP server to serve all contents located in $HOME` retornará `python -m http.server --directory "$HOME"`.



Se você precisar consultar o código correspondente, pode usar o "coco" (code copilot, abreviado como `,,`):


1. `x python ,, Put file names in $HOME directory into a dict`.
2. Vamos usar o interpretador Python local para fazer o lint e verificar a correção da sintaxe. Se houver algum problema, o usuário pode empacotar o problema e o código para devolver ao GPT e perguntar de novo.

## Uso

```sh
x python <#1> <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Script python |
| `#n` | Estende os subcomandos ou opções do `python` |
