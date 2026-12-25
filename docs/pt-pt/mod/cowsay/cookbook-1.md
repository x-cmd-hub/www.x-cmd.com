---
url: /pt-pt/mod/cowsay/cookbook-1.md
---

# x cowsay - Faz o teu terminal falar

Ainda usas aquela saída de texto monótona? Queres dar um pouco de graça e personalidade à tua interface de linha de comandos? O comando `x cowsay` é a tua arma secreta! É um módulo divertido de ASCII art que deixa uma vaquinha ASCII (ou o Tux, o pinguim que tu vais conhecer mais adiante!) falar a tua mensagem num balão de fala no terminal. Para surpreender colegas ou colocar humor na saída de scripts, o `x cowsay` resolve fácil.

## A vaca clássica, fale!

O uso mais básico e clássico é fazer uma vaca ASCII dizer o que tu indicares. Por exemplo, quer que ela diz "Hello world!"? Simples assim:

```sh
x cowsay 'Hello world!'
```

Depois de executar, tu verás isso no teu terminal:

![cowsay.1_1](/pt-pt/image/mod/cowsay.1_1.webp)

::: tip
Quando executa em terminais com suporte a cor, o x-cmd se preocupa em adicionar cores de arco-íris à vaca
:::

Não é divertido? A expressão da vaca junto com o balão de fala deixa as mensagens de texto simples imediatas e vibrantes. E, se tu executares direto num terminal com suporte a cor, o `x-cmd` se preocupa em adicionar cores de arco-íris à vaca, deixando-a ainda mais chamativa!

## Não só vacas, chegou o pinguim Tux!

Se as vacas te parecem um pouco monótonas, ou se tu és fã de Linux, o `x cowsay` também prepara o fofo pinguim Tux para ti! É só acrescentar o parâmetro `tux` antes da mensagem:

```sh
x cowsay tux 'Hello world!'
```

Agora o pinguim Tux aparece no teu terminal com a tua mensagem "Hello world!":

![cowsay.1_2](/pt-pt/image/mod/cowsay.1_2.webp)

::: tip
Do mesmo jeito, o Tux também fica vestido de arco-íris nos terminais com suporte a cor
:::

Na hora, o teu terminal ganha cara de geek!

## Resumo

O `x cowsay` é um comando simples e divertido. Ele não só dá cor ao teu trabalho diário na linha de comandos, como também oferece um jeito único de chamar a atenção de quem lê a saída de scripts. Vai experimentar e faz o teu terminal "falar" também!
