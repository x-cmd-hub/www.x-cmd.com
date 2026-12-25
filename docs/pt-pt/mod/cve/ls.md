---
url: /pt-pt/mod/cve/ls.md
---
# x cve ls

Transmite todas as linhas de CVE em cache. TTY → seletor fzf; pipe → TSV. Atualiza automaticamente o ano corrente e o anterior se estiverem desatualizados (&gt;1h).

## Exemplos

Automático: seletor fzf se stdout for um TTY, TSV em bruto se estiver em pipe; atualiza automaticamente este ano e o anterior se tiverem mais de 1 hora

```sh
x cve ls
```

Forçar TSV em bruto (bom para canalizar para awk/grep/fzf --filter)

```sh
x cve ls --tsv
```

Transmitir cada linha como blocos legíveis por humanos

```sh
x cve ls --yml
```

Transmitir cada linha como JSON (um registo por linha)

```sh
x cve ls --json
```

Transmitir cada linha como CSV

```sh
x cve ls --csv
```

Tabela bonita de largura fixa (cabeçalho + colunas alinhadas)

```sh
x cve ls --table
```

Forçar o seletor interativo fzf (com painel de pré-visualização --yml)

```sh
x cve ls fz
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | Seletor fzf interativo (painel de pré-visualização = x cve info --yml &lt;id&gt;) |


### x cve ls fz

Seletor fzf interativo (painel de pré-visualização = x cve info --yml &lt;id&gt;)


- **Utilização**:

```sh
x cve ls fz|--fz
```