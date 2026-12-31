---
url: /pt-br/mod/coincap.md
---
# x coincap

CoinCap é uma plataforma que fornece preços em tempo real para mais de 1.000 criptomoedas.

Com a API do CoinCap, este módulo traz as fontes de dados extensas do CoinCap diretamente para o terminal.

Oferece uma experiência interativa imersiva (TUI) e capacidades flexíveis de consulta de dados, com saída JSON/CSV para facilitar o desenvolvimento de scripts e a análise automatizada.


::: tip
Obter a apikey do CoinCap: https://pro.coincap.io/dashboard
:::


## Exemplo

Exemplo: obter dados de mercado cripto em tempo real do CoinCap

```sh
x coincap
```

Exemplo: ver dados em tempo real em um app interativo

```sh
x coincap --app
```

Exemplo: exibir dados de mercado em formato JSON

```sh
x coincap --json
```

Exemplo: exibir dados de mercado em formato CSV

```sh
x coincap --csv
```

Exemplo: inicializar a configuração da API interativamente

```sh
x coincap init
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x coincap init](/pt-br/mod/coincap/init.md) | Inicializar a configuração no modo interativo |
| [x coincap --cfg](/pt-br/mod/coincap/--cfg.md) | Gerenciar itens de configuração como apikey, etc. |
| [x coincap --cur](/pt-br/mod/coincap/--cur.md) | Gerenciamento de valores padrão da sessão atual |
