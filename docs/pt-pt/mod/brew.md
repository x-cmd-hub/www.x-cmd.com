---
url: /pt-pt/mod/brew.md
---
# x brew

Wrapper aprimorado do comando Homebrew para gerenciamento de pacotes no macOS e Linux.

Fornece subcomandos convenientes para instalar e listar pacotes,

gerenciar espelhos, proxies e análises.

## Exemplos

Exemplo: selecionar os softwares a instalar usando o aplicativo TUI

```sh
x brew
```

Exemplo: instalar vários pacotes com brew

```sh
x brew install curl wget git
```

Exemplo: listar todos os pacotes instalados

```sh
x brew ls
```

Exemplo: listar todos os casks instaláveis do Homebrew

```sh
x brew lr --casks
```

Exemplo: configurar a fonte Tsinghua para o Homebrew

```sh
x brew mirror set tuna
```

Exemplo: desativar as análises do brew para reduzir riscos de privacidade

```sh
x brew analytics off
```
## Introdução



O módulo brew é dedicado a melhorar a experiência de uso do Homebrew na linha de comandos. Ele oferece recursos adicionais úteis, como trocar as fontes de download do Homebrew, configurar proxies e ver os dados de download.



## Proteja a privacidade desativando as análises do Homebrew



Por defeito, o Homebrew [recolhe dados de uso do utilizador](https://docs.brew.sh/Analytics) (como dados de instalação, desinstalação e atualização de software) para otimizar melhor a instalação e a experiência de uso. Recomendamos que os utilizadores desativem esse recurso para proteger a própria privacidade.


```bash
x brew a off
```



## Recursos aprimorados


1. `x brew mirror` : gere as fontes de mirror do Homebrew e ajuda-te a alternar entre mirrors como Alibaba, Tsinghua e USTC.
2. `x brew proxy` : diferente do mirror, o proxy é usado para configurar proxies do Homebrew. Tu podes definir um proxy global ou um proxy válido apenas para a sessão atual do Shell.
3. `x brew analytics data` :
   - obtém os dados de download de software das estatísticas oficiais do Homebrew pelo site [Homebrew Formulae](https://formulae.brew.sh/analytics/).
   - os dados podem ser exibidos nos formatos JSON ou CSV usando os parâmetros `--json|--csv`.
   - Por defeito, ele abre o app CSV específico do x-cmd no formato TUI, apresentando os dados numa tabela ordenada pelo volume de downloads em ordem decrescente.
4. `x brew` | `x brew analytics` : alternativamente, tu podes simplesmente usar `x brew` ou `x brew analytics` para selecionar interativamente as aplicações a instalar e ver os dados de download por meio de uma interface interativa.

## Utilização

```sh
x brew
```