---
url: /pt-pt/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - Aprimore a experiência no terminal

## Adicionar emojis ao prompt da linha de comandos

O módulo `x theme` permite que os utilizadores adicionem vários `emojis` ao prompt da linha de comandos, deixando o terminal mais personalizado e divertido.

Por exemplo, adiciona um emoji de joinha (👍) ao prompt da linha de comandos da sessão atual ou exibe o clima em Zhongshan no dia atual:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/pt-pt/image/mod/theme.2_1.webp)

Se quiseres adicionar certos `emojis` ao prompt da linha de comandos no ambiente global, usa um comando parecido com o seguinte:

```sh
x theme feature use emoji 👍
```

## Ajustar os símbolos do prompt da linha de comandos

O módulo `x theme` oferece a função de modificar os símbolos do prompt da linha de comandos. Se tu te interessas por certas culturas ou símbolos e queres exibir símbolos culturais específicos no prompt, pode experimentar os comandos abaixo.

Por exemplo, tenta trocar o símbolo do prompt da linha de comandos na sessão atual por caracteres da cultura taoísta ou da cultura egípcia:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/pt-pt/image/mod/theme.2_2.webp)

## Usar o recurso transient

Para permitir que os utilizadores se concentrem mais na operação atual ao usar o terminal e evitar distrações com informações redundantes, o módulo `x theme` também oferece um recurso poderoso — o `transient`.

Depois de ativar a função transient, o conteúdo antigo do prompt da linha de comandos é limpo automaticamente a cada comando executado, reduzindo a exibição de informações irrelevantes.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/pt-pt/image/mod/theme.2_3.webp)

---
[Mais] Se quiser saber mais sobre o módulo theme, visita o site oficial do x-cmd - x-cmd.com/mod/theme
