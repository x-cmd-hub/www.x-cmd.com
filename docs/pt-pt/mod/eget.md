---
url: /pt-pt/mod/eget.md
---
# x eget

Baixe e instale binários pré-compilados dos Releases do GitHub/GitLab/Codeberg (inspirado em zyedidia/eget); `x eget use <name>` instala em ~/.local/bin em uma única etapa e, para projetos conhecidos, um nome simples (por ex. `x eget use jq`) é completado automaticamente para o repositório de origem via banco de dados do x install; suporta GHPROXY para acelerar downloads do GitHub; em downloads lentos, redireciona automaticamente pelo hospedamento eget do x-cmd (continua funcionando na região da China).


::: tip
Reimplementação em shell puro, 100% compatível com a CLI do zyedidia/eget (inativo). Licença MIT.
:::

::: tip
Recomendado: `x eget use [owner/]<repo>` — baixa do Release oficial e instala em ~/.local/bin (o x-cmd adiciona ~/.local/bin ao PATH automaticamente).
:::

::: tip A compleção por nome simples (por ex. `x eget use jq` → jqlang/jq) vem do banco de dados do x install.
O banco de dados existe apenas para mapear de forma prática nomes de projetos comuns para seus repositórios de origem — ele **NÃO é uma recomendação nem uma verificação de segurança** dos projetos em si. Julgue a confiabilidade antes de instalar.

Veja https://x-cmd.com/install, ou execute `x i` para navegar interativamente.

Se você for o autor do projeto e quiser incluí-lo no banco de dados, veja https://x-cmd.com/install/submit.
:::

::: tip Suporte a múltiplos forges: GitHub, GitLab, Codeberg. Use nomes curtos gh:/gl:/cb: para especificar.
Por exemplo, x eget gl:owner/repo baixa do GitLab. O Gitee não é suportado (exige login).
:::

::: tip
O x eget baixa direto do repositório do autor — todas as versões disponíveis sob demanda. O x pkg é o canal estável curado do x-cmd, entregando apenas releases verificados.
:::

::: tip
Os desenvolvedores empacotam e publicam nas releases seguindo as convenções de nomes; os usuários baixam na hora com x eget e executam na hora com x eget snap.
:::

::: tip Quando um download enfrenta problemas de velocidade (notadamente na região da China), o x-cmd o redireciona automaticamente
pelo seu hospedamento eget para concluí-lo — um recurso, não uma configuração, nada a configurar, então `x eget`

simplesmente funciona em qualquer rede. O motivo da troca aparece no log (por ex. `stalled (connection too slow)`);

desative com --no-mirror.
:::

::: tip Seja você usando seu próprio ghproxy ou o hospedamento eget do x-cmd acima, apenas o download do asset é redirecionado —
a api.github.com permanece sempre direta. Downloads do GitHub são verificados por SHA-256 por padrão, com o digest

obtido diretamente da api.github.com e nunca por meio de hospedagem alguma, de modo que o checksum continua confiável e

pode verificar o asset hospedado, garantindo integridade e segurança do download. As APIs de releases do GitLab / Codeberg

não têm campo digest, então esses links pulam a verificação silenciosamente; use --no-verify para desativar.
:::

::: tip Como os limites de requisições são evitados na api.github.com (60 req/hr sem autenticação). Cadeia de tokens: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — usuários com a CLI `gh` configurada obtêm automaticamente a cota autenticada de 5000/hr, sem exportar variáveis de ambiente.

Se nenhum token estiver disponível (ou a autenticação continuar limitada), recorremos a extrair o HTML da página de releases do GitHub

(`expanded_assets/<tag>`) para obter os links dos assets — esse caminho quase não é estrangulado. Na prática você quase nunca atinge um limite.

Em cenários de CI / conformidade, defina `EGET_NO_GH_AUTH_TOKEN=1` para desativar a busca automática de `gh auth token` — apenas variáveis de ambiente explícitas são respeitadas.
:::

::: info Variável de ambiente `___X_CMD_GHPROXY_ENDPOINT`: roteia downloads lentos do GitHub por um proxy. Vale apenas para downloads de assets de github.com — api.github.com e outros forges (gitlab / codeberg) não são afetados.
Duas formas de endpoint são detectadas automaticamente:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

Barras finais são normalizadas. Uma vez definido, afeta tanto `x eget` quanto `x eget snap`; o log de download imprime `Using GHPROXY: ...`.
:::


## Exemplos

Instalar em ~/.local/bin (recomendado)

```sh
x eget use fzf
```

Remover um binário instalado com use

```sh
x eget unuse fzf
```

Baixe e execute na hora, sem instalar no PATH (como npx)

```sh
x eget snap fzf -- --version
```

Explore todos os pacotes instaláveis com eget indexados pelo x install (~800+)

```sh
x eget ls
```

Listar todas as versões de um repositório

```sh
x eget ls fzf
```

eget original: baixar o binário padrão no diretório atual

```sh
x eget BurntSushi/ripgrep
```

eget original: baixar em um diretório específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

eget original: baixar uma versão específica

```sh
x eget --tag v2.42.1 cli/cli
```

eget original: download multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

eget original: baixar por URL

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

eget original: baixar do GitLab usando nome curto

```sh
x eget gl:owner/repo
```

Leia o JSON da release pelo pipe e rotule cada asset com seu rótulo fit

```sh
< release.json x eget classify --tsv
```

Canalize o JSON de assets direto para o classify; obtenha a lista fit com sha256/sig anexados

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x eget download](/pt-pt/mod/eget/download.md) | Baixar e instalar o binário — o comportamento padrão; o subcomando pode ser omitido (`x eget <repo>`) |
| [x eget snap](/pt-pt/mod/eget/snap.md) | Baixar e executar instantaneamente sem instalar no PATH; como npx |
| [x eget use](/pt-pt/mod/eget/use.md) | Instalar o binário em ~/.local/bin |
| [x eget unuse](/pt-pt/mod/eget/unuse.md) | Remover o binário instalado com use |
| [x eget usels](/pt-pt/mod/eget/usels.md) | Listar todos os registros instalados com use (owner/repo e nome do binário), TSV com cabeçalho |
| [x eget upgrade](/pt-pt/mod/eget/upgrade.md) | Atualizar os binários instalados com use para o release mais recente (o cache snap significa que 'use' repetido não atualiza automaticamente) |
| [x eget which](/pt-pt/mod/eget/which.md) | Encontrar o caminho completo de um binário em cache do snap (sem extrair, sem baixar — apenas retorna o caminho em cache) |
| [x eget ls](/pt-pt/mod/eget/ls.md) | Sem argumentos, lista todos os pacotes instaláveis com eget a partir do banco de dados do x install; com um repo, lista seus releases ou os artefatos de um release específico |
| [x eget fit](/pt-pt/mod/eget/fit.md) | Roteamento para o melhor asset por slot (platform/* + runtime/*) |
| [x eget assetfit](/pt-pt/mod/eget/assetfit.md) | Visão por asset — rotula cada asset com seu rótulo fit |
| [x eget lsasset](/pt-pt/mod/eget/lsasset.md) | Imprimir os assets de um release como JSON unificado (sem pipeline de seleção de assets) |
| [x eget resolve](/pt-pt/mod/eget/resolve.md) | Resolver o asset com melhor correspondência sem baixá-lo |
| [x eget lsassetmap](/pt-pt/mod/eget/lsassetmap.md) | Imprimir o melhor candidato de cada plataforma como TSV (diagnóstico independente — não altera a seleção do download) |
| [x eget extract](/pt-pt/mod/eget/extract.md) | Extrair o binário de um arquivo local |
| [x eget cache](/pt-pt/mod/eget/cache.md) | Gerenciamento unificado dos caches do eget (arquivos raw + binários snap extraídos) |
| [x eget rate](/pt-pt/mod/eget/rate.md) | Mostrar o limite de taxa da API do GitHub |
| [x eget html](/pt-pt/mod/eget/html.md) | Extrair o HTML da página de releases do GitHub para obter informações da release (alternativa quando a API está limitada) |
| [x eget detect-test](/pt-pt/mod/eget/detect-test.md) | Executar o algoritmo de pontuação com saída detalhada, sem baixar |
| [x eget detect-scoring2](/pt-pt/mod/eget/detect-scoring2.md) | Executar BISCORING (pontuação bidirecional entre plataformas) — conta apenas assets projetados para a plataforma de destino e rejeita fallbacks com conflito rígido |
| [x eget detect-orig](/pt-pt/mod/eget/detect-orig.md) | Executar o algoritmo original de tier matching (estilo zyedidia/eget), sem download |
| [x eget parse](/pt-pt/mod/eget/parse.md) | Lê o JSON bruto do release a partir do stdin e emite uma linha por asset (operador apenas-stdin) |
| [x eget classify](/pt-pt/mod/eget/classify.md) | Lê o JSON do release a partir do stdin e rotula cada asset com seu fit (operador apenas-stdin) |
