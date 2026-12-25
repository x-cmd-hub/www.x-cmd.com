---
url: /pt-pt/mod/cwe.md
---
# x cwe

A interface de linha de comandos do CWE, impulsionada pelo x-cmd, obtém o catálogo MITRE CWE via curl.


::: tip
- Não é necessária nenhuma chave de API. Os dados vêm diretamente do catálogo público do MITRE CWE.
- A primeira chamada descarrega `2000.csv.zip` (~640 KB) e armazena-o em cache localmente.
- O catálogo em cache muda raramente (TTL de 30 dias); força uma atualização com `x cwe update`.
- O catálogo é grande (969+ entradas) — usa `x cwe fz` para navegação interativa ou `x cwe ls --tsv | grep <pattern>` para scripts.
- Para o registo completo (descrição, fraquezas relacionadas, mitigações, consequências, exemplos observados), usa `x cwe info CWE-NNN`.
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cwe info](/pt-pt/mod/cwe/info.md) | Consultar um ou mais registos CWE por id (descrição completa, fraquezas relacionadas, mitigações, consequências, etc.) |
| [x cwe ls](/pt-pt/mod/cwe/ls.md) | Transmite todas as linhas CWE em cache. TTY → seletor fzf; pipe → TSV. Atualiza automaticamente se a cache estiver desatualizada (&gt;30 dias). |
| [x cwe fz](/pt-pt/mod/cwe/fz.md) | Seletor fzf interativo sobre todos os CWE em cache |
| [x cwe update](/pt-pt/mod/cwe/update.md) | Atualizar a cache local do CWE a partir do MITRE |
| [x cwe data](/pt-pt/mod/cwe/data.md) | Gerir a cache local do CWE; consultar o seu local, estado e URL base |
| [x cwe --](/pt-pt/mod/cwe/--.md) | atalho de `x cwe info` — tratar o argumento solto como um id de CWE |
