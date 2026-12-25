---
url: /pt-pt/mod/osv/scanner.md
---
# x osv scanner

Procurar vulnerabilidades com o osv-scanner

## Exemplos

Verificar com o osv-scanner projetos em Python, Node.js e outros

```sh
x osv scanner project/dir/
```

Verificar com o osv-scanner ficheiros específicos para analisar pacotes, como requirements.txt ou package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | Verifica as dependências de vários meios e compara-as com a base de dados do OSV |
| [x osv scanner fix](#x-osv-scanner-fix) | [EXPERIMENTAL] Verifica um manifesto e/ou ficheiro de lock à procura de vulnerabilidades e sugere alterações para as corrigir |


### x osv scanner scan

Verifica as dependências de vários meios e compara-as com a base de dados do OSV


- **Utilização**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EXPERIMENTAL] Verifica um manifesto e/ou ficheiro de lock à procura de vulnerabilidades e sugere alterações para as corrigir


- **Utilização**:

```sh
x osv scanner fix
```