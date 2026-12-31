---
url: /pt-br/mod/cowsay/cookbook-1.md
---

# x cowsay - Faça o seu terminal falar

Ainda usa aquela saída de texto monótona? Quer dar um pouco de graça e personalidade à sua interface de linha de comando? O comando `x cowsay` é a sua arma secreta! É um módulo divertido de ASCII art que deixa uma vaquinha ASCII (ou o Tux, o pinguim que você vai conhecer mais adiante!) falar a sua mensagem num balão de fala no terminal. Para surpreender colegas ou colocar humor na saída de scripts, o `x cowsay` resolve fácil.

## A vaca clássica, fale!

O uso mais básico e clássico é fazer uma vaca ASCII dizer o que você indicar. Por exemplo, quer que ela diga "Hello world!"? Simples assim:

```sh
x cowsay 'Hello world!'
```

Depois de executar, você verá isso no seu terminal:

![cowsay.1_1](/pt-br/image/mod/cowsay.1_1.webp)

::: tip
Quando roda em terminais com suporte a cor, o x-cmd se preocupa em adicionar cores de arco-íris à vaca
:::

Não é divertido? A expressão da vaca junto com o balão de fala deixa as mensagens de texto simples imediatas e vibrantes. E, se você rodar direto em um terminal com suporte a cor, o `x-cmd` se preocupa em adicionar cores de arco-íris à vaca, deixando-a ainda mais chamativa!

## Não só vacas, chegou o pinguim Tux!

Se as vacas te parecem um pouco monótonas, ou se você é fã de Linux, o `x cowsay` também prepara o fofo pinguim Tux para você! É só acrescentar o parâmetro `tux` antes da mensagem:

```sh
x cowsay tux 'Hello world!'
```

Agora o pinguim Tux aparece no seu terminal com a sua mensagem "Hello world!":

![cowsay.1_2](/pt-br/image/mod/cowsay.1_2.webp)

::: tip
Do mesmo jeito, o Tux também fica vestido de arco-íris nos terminais com suporte a cor
:::

Na hora, o seu terminal ganha cara de geek!

## Resumo

O `x cowsay` é um comando simples e divertido. Ele não só dá cor ao seu trabalho diário na linha de comando, como também oferece um jeito único de chamar a atenção de quem lê a saída de scripts. Vá experimentar e faça o seu terminal "falar" também!
