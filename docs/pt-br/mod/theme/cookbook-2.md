---
url: /pt-br/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - Aprimore a experiência no terminal

## Adicionar emojis ao prompt da linha de comando

O módulo `x theme` permite que os usuários adicionem vários `emojis` ao prompt da linha de comando, deixando o terminal mais personalizado e divertido.

Por exemplo, adicione um emoji de joinha (👍) ao prompt da linha de comando da sessão atual ou exiba o clima em Zhongshan no dia atual:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/pt-br/image/mod/theme.2_1.webp)

Se quiser adicionar certos `emojis` ao prompt da linha de comando no ambiente global, use um comando parecido com o seguinte:

```sh
x theme feature use emoji 👍
```

## Ajustar os símbolos do prompt da linha de comando

O módulo `x theme` oferece a função de modificar os símbolos do prompt da linha de comando. Se você se interessa por certas culturas ou símbolos e quer exibir símbolos culturais específicos no prompt, pode experimentar os comandos abaixo.

Por exemplo, tente trocar o símbolo do prompt da linha de comando na sessão atual por caracteres da cultura taoísta ou da cultura egípcia:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/pt-br/image/mod/theme.2_2.webp)

## Usar o recurso transient

Para permitir que os usuários se concentrem mais na operação atual ao usar o terminal e evitar distrações com informações redundantes, o módulo `x theme` também oferece um recurso poderoso — o `transient`.

Depois de habilitar a função transient, o conteúdo antigo do prompt da linha de comando é limpo automaticamente a cada comando executado, reduzindo a exibição de informações irrelevantes.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/pt-br/image/mod/theme.2_3.webp)

---
[Mais] Se quiser saber mais sobre o módulo theme, visite o site oficial do x-cmd - x-cmd.com/mod/theme
