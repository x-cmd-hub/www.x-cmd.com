---
url: /pt-br/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Estatísticas de download do Homebrew e ajustes de privacidade

## Obtendo as estatísticas oficiais de download de softwares do Homebrew

O `x brew` permite ver os dados de download e de instalação dos pacotes principais do Homebrew e dos softwares em cask.

```sh
x brew analytics data
```

![x brew analytics data](/pt-br/image/mod/brew.2_1.webp)

Além disso, ele permite especificar o formato de saída e a quantidade de dias a consultar. Por exemplo, para exibir em CSV os 10 pacotes cask do Homebrew mais baixados nos últimos 30 dias:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Desativando o rastreamento de análise do Homebrew

Por padrão, o Homebrew coleta dados de uso, como instalação, desinstalação e atualização de softwares, para otimizar a instalação de softwares e a experiência do usuário.

Se você tem ressalvas quanto a isso, pode rodar o comando a seguir para desativar a coleta:

```sh
x brew analytics off
```


---
[Mais] Para mais informações sobre o módulo brew, visite o site do x-cmd - x-cmd.com/mod/brew
