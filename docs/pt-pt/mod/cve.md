---
url: /pt-pt/mod/cve.md
---
# x cve

A interface de linha de comandos do CVE, baseada no x-cmd, obtém índices CVE de x-cmd/cve via curl.


::: tip x cve                          # navegar / fzf por todos os CVEs em cache (mais recentes primeiro)
- **Os 4 comandos que vais realmente usar:**
  ```sh
  x cve info CVE-2024-0001       # consultar por id (ou `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # obter o registo upstream COMPLETO (afetados, CWE, referências, ADP)
  x shodan cve CVE-2024-0001     # enriquecer com Shodan: EPSS, KEV, exploits, avisos de fabricantes
  ```

  Vê &lt;https://x-cmd.com/mod/cve&gt; e &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- Sem chave de API, sem sudo, sem serviços em segundo plano. `x cve` é um módulo shell leve, apoiado em TSVs comprimidos com xz por ano, publicados diariamente em `github.com/x-cmd/cve/releases/download/data/`.
- **`x shodan cve` vale o passo extra** quando precisas de saber «isto é explorável, quem é afetado, qual é a correção» — o Shodan agrega EPSS, a lista KEV, análises de exploração e avisos de fabricantes que o próprio registo CVE não inclui.
- Acerto de cache a partir da segunda chamada: o ano corrente é atualizado a cada 1 dia, os anos anteriores ficam em cache durante 180 dias.
- Abreviaturas: `x cve 2026` equivale a `x cve year --tsv 2026`; `x cve 2026-9999` equivale a `x cve info CVE-2026-9999`; `x cve 2026-05` equivale a `x cve year 2026 | grep CVE-2026-05`.
- Para o registo upstream completo (produtos afetados, CWE, referências, cronologia, ADP), usa `x cve detail CVE-YYYY-NNNN`.
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cve info](/pt-pt/mod/cve/info.md) | Consultar um ou mais registos CVE por id (cache por ano enxuta; apenas campos rápidos) |
| [x cve detail](/pt-pt/mod/cve/detail.md) | Obter o registo upstream COMPLETO do CVEProject/cvelistV5 (produtos afetados, CWE, referências, métricas, cronologia, ADP) |
| [x cve year](/pt-pt/mod/cve/year.md) | Navegar pelos CVEs publicados num determinado ano |
| [x cve recent](/pt-pt/mod/cve/recent.md) | Mostrar os CVEs publicados mais recentemente |
| [x cve ls](/pt-pt/mod/cve/ls.md) | Transmite todas as linhas de CVE em cache. TTY → seletor fzf; pipe → TSV. Atualiza automaticamente o ano corrente e o anterior se estiverem desatualizados (&gt;1h). |
| [x cve fz](/pt-pt/mod/cve/fz.md) | Seletor fzf interativo sobre todos os CVEs em cache |
| [x cve update](/pt-pt/mod/cve/update.md) | Atualizar a cache local de CVE (manifesto + todos os ficheiros de ano) |
| [x cve data](/pt-pt/mod/cve/data.md) | Gerir a cache local de CVE; consultar a sua localização, estado e URL base |
| [x cve repo](/pt-pt/mod/cve/repo.md) | Gerir um clone local completo do CVEProject/cvelistV5 (legado) |
| [x cve --](/pt-pt/mod/cve/--.md) | Atalho de `x cve info`: trata um argumento sem opção como um id de CVE |
