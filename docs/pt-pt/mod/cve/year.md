---
url: /pt-pt/mod/cve/year.md
---
# x cve year

Navegar pelos CVEs publicados num determinado ano

## Exemplos

Transmitir todos os CVE publicados em 2024 (TSV em bruto)

```sh
x cve year --tsv 2024
```

Apenas CVEs com pontuação CVSS ≥ 9

```sh
x cve year --tsv 2024 --score 9
```

Filtrar linhas cujo cve / ghsa / desc contenha 'chromium' (sem distinção entre maiúsculas e minúsculas)

```sh
x cve year --tsv 2024 --grep chromium
```

Transmitir três anos de uma vez

```sh
x cve year --tsv 2023 2024 2025
```

## Utilização

```sh
x cve year
```