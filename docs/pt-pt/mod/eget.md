---
url: /pt-pt/mod/eget.md
---
# x eget

Descarrega e instala binários pré-compilados das Releases do GitHub/GitLab/Codeberg (inspirado em zyedidia/eget); `x eget use <name>` instala em ~/.local/bin num único passo e, para projetos conhecidos, um nome simples (por ex. `x eget use jq`) é completado automaticamente para o repositório de origem através da base de dados do x install; tem suporte a GHPROXY para acelerar descargas do GitHub; em descargas lentas, redireciona automaticamente através do alojamento eget do x-cmd (continua a funcionar na região da China).


::: tip
Reimplementação em shell pura, 100% compatível com a CLI do zyedidia/eget (inativo). Licença MIT.
:::

::: tip
Recomendado: `x eget use [owner/]<repo>` — descarrega da Release oficial e instala em ~/.local/bin (o x-cmd adiciona ~/.local/bin ao PATH automaticamente).
:::

::: tip O preenchimento por nome simples (por ex. `x eget use jq` → jqlang/jq) vem da base de dados do x install.
A base de dados existe apenas para mapear de forma prática nomes de projetos comuns para os respetivos repositórios de origem — **NÃO é uma recomendação nem uma verificação de segurança** dos projetos em si. Avalia a fiabilidade antes de instalar.

Vê https://x-cmd.com/install, ou executa `x i` para navegar interativamente.

Se fores o autor do projeto e quiseres incluí-lo na base de dados, vê https://x-cmd.com/install/submit.
:::

::: tip Suporte a vários forges: GitHub, GitLab, Codeberg. Usa nomes curtos gh:/gl:/cb: para especificar.
Por exemplo, x eget gl:owner/repo descarrega do GitLab. O Gitee não é suportado (exige início de sessão).
:::

::: tip
O x eget descarrega diretamente do repositório do autor — todas as versões disponíveis a pedido. O x pkg é o canal estável e selecionado do x-cmd, que só disponibiliza releases verificadas.
:::

::: tip
Os programadores empacotam e publicam nas releases seguindo as convenções de nomes; os utilizadores descarregam no momento com x eget e executam no momento com x eget snap.
:::

::: tip Quando uma descarga tem problemas de velocidade (sobretudo na região da China), o x-cmd redireciona-a automaticamente
através do seu alojamento eget para a concluir — é uma funcionalidade, não uma definição, não há nada a configurar, pelo que `x eget`

simplesmente funciona em qualquer rede. O motivo da mudança aparece no log (por ex. `stalled (connection too slow)`);

desativa com --no-mirror.
:::

::: tip Quer uses o teu próprio ghproxy, quer o alojamento eget do x-cmd acima, apenas a descarga do asset é redirecionada —
o api.github.com é sempre contactado diretamente. As descargas do GitHub são verificadas por SHA-256 por defeito, com o digest

obtido diretamente do api.github.com e nunca através de qualquer alojamento, pelo que o checksum continua fiável e

permite verificar o asset alojado, garantindo a integridade e segurança da descarga. As APIs de releases do GitLab / Codeberg

não têm campo digest, por isso essas ligações saltam a verificação silenciosamente; usa --no-verify para desativar.
:::

::: tip Como são evitados os limites de pedidos no api.github.com (60 req/hr sem autenticação). Cadeia de tokens: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — os utilizadores com a CLI `gh` configurada obtêm automaticamente a quota autenticada de 5000/hr, sem exportar variáveis de ambiente.

Se não houver nenhum token disponível (ou a autenticação continuar limitada), recorre-se à extração do HTML da página de releases do GitHub

(`expanded_assets/<tag>`) para obter as ligações dos assets — esse caminho quase não é estrangulado. Na prática, quase nunca atinges um limite.

Em cenários de CI / conformidade, define `EGET_NO_GH_AUTH_TOKEN=1` para desativar a obtenção automática de `gh auth token` — apenas são respeitadas as variáveis de ambiente explícitas.
:::

::: info Variável de ambiente `___X_CMD_GHPROXY_ENDPOINT`: encaminha descargas lentas do GitHub através de um proxy. Aplica-se apenas a descargas de assets do github.com — o api.github.com e outros forges (gitlab / codeberg) não são afetados.
São detetadas automaticamente duas formas de endpoint:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

As barras finais são normalizadas. Uma vez definida, afeta tanto `x eget` como `x eget snap`; o log de descarga imprime `Using GHPROXY: ...`.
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

Descarrega e executa no momento, sem instalar no PATH (como npx)

```sh
x eget snap fzf -- --version
```

Explora todos os pacotes instaláveis com eget indexados pelo x install (~800+)

```sh
x eget ls
```

Listar todas as versões de um repositório

```sh
x eget ls fzf
```

eget original: descarregar o binário predefinido para o diretório atual

```sh
x eget BurntSushi/ripgrep
```

eget original: descarregar para um diretório específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

eget original: descarregar uma versão específica

```sh
x eget --tag v2.42.1 cli/cli
```

eget original: descarga multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

eget original: descarregar por URL

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

eget original: descarregar do GitLab com um nome curto

```sh
x eget gl:owner/repo
```

Lê o JSON da release pelo pipe e rotula cada asset com o respetivo rótulo fit

```sh
< release.json x eget classify --tsv
```

Canaliza o JSON de assets diretamente para o classify; obtém a lista fit com sha256/sig anexado

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x eget download](/pt-pt/mod/eget/download.md) | Descarregar e instalar o binário — o comportamento predefinido; o subcomando pode ser omitido (`x eget <repo>`) |
| [x eget snap](/pt-pt/mod/eget/snap.md) | Descarregar e executar instantaneamente sem instalar no PATH; como npx |
| [x eget use](/pt-pt/mod/eget/use.md) | Instalar o binário em ~/.local/bin |
| [x eget unuse](/pt-pt/mod/eget/unuse.md) | Remover o binário instalado com use |
| [x eget usels](/pt-pt/mod/eget/usels.md) | Listar todos os registos instalados com use (owner/repo e nome do binário), TSV com cabeçalho |
| [x eget upgrade](/pt-pt/mod/eget/upgrade.md) | Atualizar os binários instalados com use para a release mais recente (a cache snap faz com que repetir 'use' não atualize automaticamente) |
| [x eget which](/pt-pt/mod/eget/which.md) | Encontrar o caminho completo de um binário na cache do snap (sem extrair, sem descarregar — apenas devolve o caminho em cache) |
| [x eget ls](/pt-pt/mod/eget/ls.md) | Sem argumentos, lista todos os pacotes instaláveis com eget a partir da base de dados do x install; com um repo, lista as suas releases ou os artefactos de uma release específica |
| [x eget fit](/pt-pt/mod/eget/fit.md) | Encaminhamento para o melhor asset por slot (platform/* + runtime/*) |
| [x eget assetfit](/pt-pt/mod/eget/assetfit.md) | Vista por asset — rotula cada asset com o respetivo rótulo fit |
| [x eget lsasset](/pt-pt/mod/eget/lsasset.md) | Imprimir os assets de uma release como JSON unificado (sem pipeline de seleção de assets) |
| [x eget resolve](/pt-pt/mod/eget/resolve.md) | Resolver o asset com melhor correspondência sem o descarregar |
| [x eget lsassetmap](/pt-pt/mod/eget/lsassetmap.md) | Imprimir o melhor candidato de cada plataforma como TSV (diagnóstico independente — não altera a seleção da descarga) |
| [x eget extract](/pt-pt/mod/eget/extract.md) | Extrair o binário de um arquivo local |
| [x eget cache](/pt-pt/mod/eget/cache.md) | Gestão unificada das caches do eget (arquivos raw + binários snap extraídos) |
| [x eget rate](/pt-pt/mod/eget/rate.md) | Mostrar o limite de pedidos da API do GitHub |
| [x eget html](/pt-pt/mod/eget/html.md) | Extrair o HTML da página de releases do GitHub para obter informações da release (alternativa quando a API está limitada) |
| [x eget detect-test](/pt-pt/mod/eget/detect-test.md) | Executar o algoritmo de pontuação com saída detalhada, sem descarregar |
| [x eget detect-scoring2](/pt-pt/mod/eget/detect-scoring2.md) | Executar BISCORING (pontuação bidirecional entre plataformas) — conta apenas assets projetados para a plataforma de destino e rejeita fallbacks com conflito rígido |
| [x eget detect-orig](/pt-pt/mod/eget/detect-orig.md) | Executar o algoritmo original de tier matching (estilo zyedidia/eget), sem descarregar |
| [x eget parse](/pt-pt/mod/eget/parse.md) | Lê o JSON em bruto do release a partir do stdin e emite uma linha por asset (operador apenas-stdin) |
| [x eget classify](/pt-pt/mod/eget/classify.md) | Lê o JSON do release a partir do stdin e rotula cada asset com o seu fit (operador apenas-stdin) |
