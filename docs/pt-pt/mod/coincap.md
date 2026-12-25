---
url: /pt-pt/mod/coincap.md
---
# x coincap

CoinCap é uma plataforma que fornece preços em tempo real de mais de 1.000 criptomoedas.

Com a API do CoinCap, este módulo traz as extensas fontes de dados do CoinCap diretamente para o terminal.

Oferece uma experiência interativa imersiva (TUI) e capacidades flexíveis de consulta de dados, com saída JSON/CSV para facilitar o desenvolvimento de scripts e a análise automatizada.


::: tip
Obter a apikey do CoinCap: https://pro.coincap.io/dashboard
:::


## Exemplos

Exemplo: obter dados do mercado cripto em tempo real do CoinCap

```sh
x coincap
```

Exemplo: ver dados em tempo real numa aplicação interativa

```sh
x coincap --app
```

Exemplo: apresentar dados de mercado em formato JSON

```sh
x coincap --json
```

Exemplo: apresentar dados de mercado em formato CSV

```sh
x coincap --csv
```

Exemplo: inicializar a configuração da API interativamente

```sh
x coincap init
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x coincap init](/pt-pt/mod/coincap/init.md) | Inicializar a configuração no modo interativo |
| [x coincap --cfg](/pt-pt/mod/coincap/--cfg.md) | Gerir itens de configuração como apikey, etc. |
| [x coincap --cur](/pt-pt/mod/coincap/--cur.md) | Gestão dos valores predefinidos da sessão atual |
