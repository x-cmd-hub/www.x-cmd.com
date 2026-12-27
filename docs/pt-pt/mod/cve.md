---
url: /pt-pt/mod/cve.md
---
# x cve

A interface de linha de comando do CVE, movida pelo x-cmd, busca índices CVE de x-cmd/cve via curl.


::: tip x cve                          # navegar / fzf por todos os CVEs em cache (mais novos primeiro)
- **Os 4 comandos que você realmente vai usar:**
  ```sh
  x cve info CVE-2024-0001       # consultar por id (ou `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # obter o registro upstream COMPLETO (afetados, CWE, referências, ADP)
  x shodan cve CVE-2024-0001     # enriquecer com Shodan: EPSS, KEV, exploits, avisos de fabricantes
  ```

  Veja &lt;https://x-cmd.com/mod/cve&gt; e &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- Sem chave de API, sem sudo, sem serviços em segundo plano. `x cve` é um módulo shell leve, apoiado em TSVs comprimidos com xz por ano, publicados diariamente em `github.com/x-cmd/cve/releases/download/data/`.
- **`x shodan cve` vale o salto extra** quando você precisa saber «isso é explorável, quem é afetado, qual é a correção» — o Shodan agrega EPSS, a lista KEV, análises de exploração e avisos de fabricantes que o próprio registro CVE não traz.
- Acerto de cache a partir da segunda chamada: o ano corrente é atualizado a cada 1 dia, anos anteriores ficam em cache por 180 dias.
- Abreviações: `x cve 2026` equivale a `x cve year --tsv 2026`; `x cve 2026-9999` equivale a `x cve info CVE-2026-9999`; `x cve 2026-05` equivale a `x cve year 2026 | grep CVE-2026-05`.
- Para o registro upstream completo (produtos afetados, CWE, referências, cronologia, ADP), use `x cve detail CVE-YYYY-NNNN`.
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve info](/pt-pt/mod/cve/info.md) | Consultar um ou mais registros CVE por id (cache por ano enxuto; apenas campos rápidos) |
| [x cve detail](/pt-pt/mod/cve/detail.md) | Obter o registro upstream COMPLETO do CVEProject/cvelistV5 (produtos afetados, CWE, referências, métricas, cronologia, ADP) |
| [x cve year](/pt-pt/mod/cve/year.md) | Navegar pelos CVEs publicados em um determinado ano |
| [x cve recent](/pt-pt/mod/cve/recent.md) | Mostrar os CVEs publicados mais recentemente |
| [x cve ls](/pt-pt/mod/cve/ls.md) | Transmite todas as linhas de CVE em cache. TTY → seletor fzf; pipe → TSV. Atualiza automaticamente o ano corrente e o anterior se estiverem desatualizados (&gt;1h). |
| [x cve fz](/pt-pt/mod/cve/fz.md) | Seletor fzf interativo sobre todos os CVEs em cache |
| [x cve update](/pt-pt/mod/cve/update.md) | Atualizar o cache local de CVE (manifesto + todos os arquivos de ano) |
| [x cve data](/pt-pt/mod/cve/data.md) | Gerenciar o cache local de CVE; consultar sua localização, status e URL base |
| [x cve repo](/pt-pt/mod/cve/repo.md) | Gerenciar um clone local completo do CVEProject/cvelistV5 (legado) |
| [x cve --](/pt-pt/mod/cve/--.md) | Atalho de `x cve info`: trata argumento sem opção como um id de CVE |
