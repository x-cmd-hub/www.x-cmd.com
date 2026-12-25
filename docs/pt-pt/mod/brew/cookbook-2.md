---
url: /pt-pt/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Estatísticas de download do Homebrew e ajustes de privacidade

## Obter as estatísticas oficiais de download de software do Homebrew

O `x brew` permite ver os dados de download e de instalação dos pacotes principais do Homebrew e dos softwares em cask.

```sh
x brew analytics data
```

![x brew analytics data](/pt-pt/image/mod/brew.2_1.webp)

Além disso, ele permite especificar o formato de saída e a quantidade de dias a consultar. Por exemplo, para exibir em CSV os 10 pacotes cask do Homebrew mais descarregados nos últimos 30 dias:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Desativar o rastreio de análise do Homebrew

Por defeito, o Homebrew recolhe dados de uso, como instalação, desinstalação e atualização de software, para otimizar a instalação de software e a experiência do utilizador.

Se tu tens ressalvas quanto a isso, pode executar o comando a seguir para desativar a recolha:

```sh
x brew analytics off
```


---
[Mais] Para mais informações sobre o módulo brew, visita o site do x-cmd - x-cmd.com/mod/brew
