---
url: /pt-br/mod/osv/scanner.md
---
# x osv scanner

Buscar vulnerabilidades com o osv-scanner

## Exemplo

Verificar com o osv-scanner projetos em Python, Node.js e outros

```sh
x osv scanner project/dir/
```

Verificar com o osv-scanner arquivos específicos para checar pacotes, como requirements.txt ou package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | Verifica as dependências de vários meios e as compara com o banco de dados do OSV |
| [x osv scanner fix](#x-osv-scanner-fix) | [EXPERIMENTAL] Verifica um manifesto e/ou arquivo de lock em busca de vulnerabilidades e sugere alterações para corrigi-las |


### x osv scanner scan

Verifica as dependências de vários meios e as compara com o banco de dados do OSV


- **Uso**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EXPERIMENTAL] Verifica um manifesto e/ou arquivo de lock em busca de vulnerabilidades e sugere alterações para corrigi-las


- **Uso**:

```sh
x osv scanner fix
```