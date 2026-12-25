---
url: /pt-pt/mod/cwe/ls.md
---
# x cwe ls

Transmite todas as linhas CWE em cache. TTY → seletor fzf; pipe → TSV. Atualiza automaticamente se a cache estiver desatualizada (&gt;30 dias).

## Exemplos

Automático: seletor fzf se stdout for um TTY, TSV em bruto se estiver em pipe; atualiza a cache automaticamente se tiver mais de 30 dias

```sh
x cwe ls
```

Forçar TSV em bruto (bom para canalizar para awk/grep/fzf --filter)

```sh
x cwe ls --tsv
```

Transmitir cada linha como blocos legíveis por humanos

```sh
x cwe ls --yml
```

Transmitir cada linha como JSON (um registo por linha)

```sh
x cwe ls --json
```

Transmitir cada linha como CSV

```sh
x cwe ls --csv
```

Tabela bonita de largura fixa (cabeçalho + colunas alinhadas)

```sh
x cwe ls --table
```

Forçar o seletor interativo fzf (painel de pré-visualização = registo completo)

```sh
x cwe ls fz
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | Seletor fzf interativo (painel de pré-visualização = registo completo) |


### x cwe ls fz

Seletor fzf interativo (painel de pré-visualização = registo completo)


- **Utilização**:

```sh
x cwe ls fz|--fz
```