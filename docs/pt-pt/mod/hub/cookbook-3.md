---
url: /pt-pt/mod/hub/cookbook-3.md
---

# Auto-hospedagem do x hub

O hub é o serviço de sincronização e partilha na nuvem do [x-cmd](https://x-cmd.com). O x-cmd traz um **pacote de auto-hospedagem**: implanta o backend + frontend do x-hub na tua própria conta Cloudflare, com todos os dados ficando dentro da tua própria conta CF (D1 / R2 / KV).

::: info Vantagens do auto-hospedagem
- **O plano gratuito dá conta**: o plano gratuito da Cloudflare + a cota gratuita do R2 (10 GB de armazenamento) cobrem o uso do dia a dia de pessoas e equipas pequenos
- **Os teus dados ficam na tua conta**: cada recurso é criado na tua própria conta CF, visível e gerível pelo dashboard a qualquer momento
:::

## 1. Pré-requisitos

::::ol
:::li Ter uma conta Cloudflare
O plano gratuito serve. Se tu não tens uma, regista-te na Cloudflare em [dash.cloudflare.com](https://dash.cloudflare.com).
:::

:::li Ativar o armazenamento R2 (uma vez, cerca de 1 minuto)
O hub guarda os ficheiros no R2, então uma conta nova precisa de ativá-lo uma única vez — depois tu nunca mais precisas pensar nisso:

1. Entra em [dash.cloudflare.com](https://dash.cloudflare.com) e, na barra lateral à esquerda, abre **Storage & Databases → R2 Object Storage**
2. Segue as instruções para ativar. — **A cota gratuita inclui 10 GB de armazenamento + 1 milhão de operações Classe A por mês, mais do que suficiente para uso pessoal**
:::
::::

## 2. Início rápido

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip Quer revisar o script antes, ou está com dificuldade para descarregar?
Obtém o pacote para a tua plataforma (`vX.Y.Z_<os>_<arch>.tar.gz`) nos [Releases](https://github.com/x-cmd-hub/x-hub/releases), extrai e executa `bash deploy.sh` — o resto do fluxo é idêntico.
:::

## 3. Verificação depois da implantação

```bash
# Verificação de saúde do backend (a URL é impressa quando a implantação termina)
curl https://<worker-url>/ping
# deve devolver {"ping":"pong"}

# Frontend: abre no navegador a URL do Pages impressa no final da implantação
```

Se as duas verificações passarem, a implantação está completa — lê o resto das secções conforme a necessidade.

## Não consegue abrir um navegador para entrar? (Contentores / Servidores)

Uma implantação normal abre o teu navegador para entrar no Cloudflare e autorizar; contentores / VMs / servidores não têm navegador, então troca por um **API token**.

::::ol
:::li Abrir a página de gestão de tokens
Entra em [dash.cloudflare.com](https://dash.cloudflare.com) → barra lateral à esquerda **Manage Account → Account API Tokens** → **Create Token** no canto superior direito.
:::

:::li Criar um token personalizado
Salta a lista de templates no topo, desloca até **Create Custom Token → Get started** e dá um nome ao token (por exemplo, `x-hub-deploy`).
:::

:::li Definir as permissões
Jeito rápido: escolhe **Read/Write all resources** (leitura/escrita total). O token é temporário — apaga-o assim que a implantação terminar (vê a observação abaixo).
:::

:::li Gerar e usar o token
Depois de criar o token, copia o API token (ele só aparece uma vez). Depois, no contentor / VM:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details Avançado: permissões de menor privilégio
Preferes não conceder acesso total? Na secção de Permissões, acrescenta cada linha desta tabela (a última só é necessária com um domínio personalizado):

| # | Escopo | Recurso | Ação |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (opcional) | Zone | Workers Routes | Edit |

Deixar qualquer linha de fora causa um erro de permissão na etapa correspondente (sem D1, por exemplo, não há base de dados).
:::

::: warning
Um token vazado equivale a permissões da conta vazadas. Revogue-o ou apaga-o pela página de gestão de tokens assim que terminar.
:::

## 4. Configuração personalizada

Antes de implantar, edita o `deploy.conf` dentro do pacote (e depois executa `bash deploy.sh` de novo para aplicar):

| Opção | Predefinição | Descrição |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | Nome do serviço Worker do backend (letras minúsculas, dígitos e hifens) |
| `SHARE_DOMAIN` | vazio | Domínio raiz alojado na Cloudflare; vazio = perguntado durante a implantação |
| `PAGES_PROJECT` | vazio | Nome do projeto Pages do frontend; vazio = perguntado durante a implantação (padrão `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | Limite de tráfego mensal por utilizador (1 GB) |
| `R2_BUCKET` | `x-hub-files` | Nome do bucket R2 (um bucket existente com o mesmo nome é reaproveitado) |
| `D1_NAME` | `x-hub-db` | Nome do banco D1 (um banco existente com o mesmo nome é reaproveitado) |

### Sobre o domínio (SHARE_DOMAIN)

**Por que configurar um domínio**: a única feature que ele afeta é o **partilha por subdomínio** — uma vez configurado, cada utilizador ganha uma página pessoal de partilha em `username.your-domain` (por exemplo, `alice.example.com`). Isso exige vincular uma rota curinga `*.domain` ao Worker, o que só funciona com um domínio alojado na Cloudflare; o `workers.dev` não suporta. Um domínio personalizado também deixa os endereços mais limpos (`api.domain` / `hub.domain`) e elimina a dependência de domínios públicos como `workers.dev` / `pages.dev` (que são bloqueados em algumas redes).

**Sem domínio**: tudo funciona. O backend executa em `<worker>.workers.dev` e o frontend em `<project>.pages.dev`; sincronização, ficheiros, partilha de caminho via `/s/:id` e todas as outras features centrais funcionam bem — só a partilha por subdomínio fica indisponível. Se tu comprares um domínio depois, hospede-o na Cloudflare, define o `SHARE_DOMAIN` e executa `bash deploy.sh` de novo para habilitá-lo.

**Com domínio**: primeiro hospede o domínio na Cloudflare (dashboard → Add a Site e segue as instruções para apontar os nameservers do registrador para os que a CF atribuir), depois define o `SHARE_DOMAIN` com o domínio raiz — o script de deploy configura a rota curinga e os endereços de subdomínio automaticamente.

## 5. Atualização

Descarrega o pacote novo nos [Releases](https://github.com/x-cmd-hub/x-hub/releases), extrai e executa o deploy de novo no diretório novo:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # quando o Worker existente é detetado, escolha "update code" — todos os dados são preservados
```

Não tem problema se o diretório novo não tiver a configuração antiga: o script encontra sozinho a implantação existente na tua conta e reaproveita todos os recursos.

## 6. Perguntas frequentes

:::details Erros de CORS no frontend {open}
Verifica se `ALLOWED_ORIGINS` no `wrangler.toml` do diretório de implantação inclui o domínio do frontend; acrescente-o se faltar e executa `bash deploy.sh` de novo.
:::

:::details O link de verificação por e-mail retorna 404 {open}
Executa `grep FRONT_END_URL wrangler.toml`; o valor deve ser `https://<pages-project>.pages.dev` (o endereço do frontend, não o da API). Corrige se estiver errado e executa `bash deploy.sh` de novo.
:::

:::details Erro do R2 10042 / ativar o R2 {open}
O R2 ainda não foi ativado na tua conta CF: dashboard → R2 Object Storage → ative-o e executa o script de deploy de novo.
:::

## Suporte e feedback

- Reporta problemas: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- Mais documentação em `deploy/docs/` e `docs/` dentro do pacote de implantação
