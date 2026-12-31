---
{}
---
# X-CMD

> O X-CMD é um kit de ferramentas para shell POSIX: 333+ módulos, 500+ pacotes portáteis, 1200+ receitas de instalação de software.

## 1. Instalação e configuração

### Instalação

**Instalação rápida (Linux/macOS/BSD/Windows WSL/GitBash, bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**Shells fora do padrão POSIX (Fish, Elvish, Nushell, xonsh, tcsh):**
- Documentação do Fish: https://x-cmd.com/start/fish.md
- Documentação do Elvish: https://x-cmd.com/start/elvish.md
- Documentação do Nushell: https://x-cmd.com/start/nushell.md
- Documentação do xonsh: https://x-cmd.com/start/xonsh.md
- Documentação do tcsh: https://x-cmd.com/start/tcsh.md

**Gerenciadores de pacotes do sistema:**
- Homebrew: `brew install x-cmd`, depois execute `x-cmd` para ativar
- AUR: `sudo yay -S x-cmd`, depois execute `x-cmd` para ativar

**Windows PowerShell:**
- Documentação do PowerShell: https://x-cmd.com/start/powershell.md

**Contêineres Docker (ambientes mínimos sem curl/wget):**
- A partir do host: `x docker run -x -it <container>` ou `x docker setup <container>`

**Verifique a instalação**: confira se `~/.x-cmd.root/X` e `~/.x-cmd.root/bin/x-cmd` existem.
**Atualizar**: `x upgrade` ou execute novamente o script de instalação.
**Desinstalar**: `x uninstall self`

### Carregamento e alternativas

1.  **Carregamento**: antes de usar os comandos `x`, execute:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Alternativa**: se `x` não estiver disponível (sessão de shell não persistente), use o comando isolado `x-cmd <module> [args]` (fica em `~/.x-cmd.root/bin/x-cmd` e não exige carregar funções do shell).
3.  **Alternativa final**: se `x-cmd` também não for encontrado, use o caminho absoluto: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. Regras de uso da IA

- **Disponibilidade de ferramentas**: `x <tool>` (por exemplo, `x jq`, `x python`) detecta automaticamente se a ferramenta está instalada; se faltar, instala silenciosamente uma versão portátil. Use quando precisar garantir que uma ferramenta esteja disponível.
- **Módulos aprimorados**: alguns módulos oferecem funcionalidades extras e se comportam de forma diferente dos comandos nativos (por exemplo, `x docker` ≠ `docker`, que extrai metadados e monitora o status). Rode `x <module> --help` antes de usar.
- **Saída estruturada**: os módulos `x` emitem TSV, JSON ou o formato `key: value` no modo pipe. Prefira a flag `--json` quando ela existir.
- **Sem exigência de TTY**: NÃO execute comandos de aplicativos interativos ou TUI em ambientes de IA.

## 3. Arquitetura do X-CMD

### Tipos de módulo

A funcionalidade do X-CMD está organizada em módulos lógicos, divididos em duas categorias:

1. **Wrappers que reforçam comandos**: `x id`, `x uname`, `x df`, `x docker` etc. melhoram os comandos nativos do sistema.
   - Modo TTY: TUI interativa ou saída estruturada colorida, para leitura humana.
   - Modo pipe: saída de dados estruturada (TSV ou JSON) para análise por programas ou IA.
   - Observação: módulos aprimorados (por exemplo, `x docker`) se comportam de forma diferente dos comandos nativos — não são substitutos imediatos.

2. **Módulos de função de shell**: `x str` (manipulação de strings), `x tldr` (navegador de documentação), `x ccal` (calendário chinês) etc. oferecem funcionalidades que não existem nativamente.

### Detecção inteligente (por exemplo, `x jq`)

- Se o sistema já tem o jq instalado → usa direto a versão existente.
- Se o sistema não tem o jq → baixa automaticamente uma versão portátil via `x snap jq` e a executa.
- Para a IA: basta chamar `x jq` de forma uniforme — não se preocupe em saber se a ferramenta já veio instalada.

### Sistema de pacotes (`x env`)

O X-CMD gerencia um sistema de pacotes portátil com pacotes ligados de forma estática/dinâmica, sem exigir privilégios de root e sem afetar o ambiente do sistema.

Três modos de uso:
- `x env use jq`: instalação global no ambiente do usuário — o comando `jq` fica disponível depois de carregar o x-cmd.
- `x env try jq`: instalação temporária — só vale na sessão de shell atual e não é mantida ao sair.
- `x snap jq`: download sob demanda e execução direta — sem alterar variáveis de ambiente.

Outros comandos: `x env ls` (ver os instalados), `x env ll` (ver todos os pacotes disponíveis), `x env unuse <pkg>` (desinstalar), `x env gc` (recuperar espaço).

Lista completa de pacotes: `x env ll` ou https://x-cmd.com/pkg.md

### Instalação de software (`x install`)

Cada sistema usa gerenciadores de pacotes com nomes e sintaxes diferentes (apt, dnf, brew, scoop etc.), e alguns softwares só podem ser instalados via `curl | sh`. O `x install` abstrai todas essas diferenças atrás de um único alias:

- `x install docker`, `x install git` — um único comando que escolhe automaticamente o melhor caminho de instalação para o sistema atual.
- Abrange 1200+ receitas de instalação dos softwares mais usados.

Receitas de instalação completas: `x install ll` ou https://x-cmd.com/install.md

## 4. Sistema de ajuda

Explore o uso por conta própria em três níveis:
1. `x --help` — ver todos os módulos disponíveis.
2. `x <module> --help` — ver as funções do módulo e seus subcomandos.
3. `x <module> <subcommand> --help` — obter exemplos TLDR de um subcomando específico.

## 5. Referência rápida de módulos comuns

> Rode `x <module> --help` para ver os detalhes.
> Todos os módulos: `x --help` ou https://x-cmd.com/mod.md
> Todos os pacotes: `x env ll` ou https://x-cmd.com/pkg.md

- **Processamento de dados**:
  - `x jq`, `x yq` — processamento de JSON/YAML/TOML.
  - `x csv` — consultar e converter dados CSV/TSV.
  - `x str` — manipulação de strings (Base64, codificação/decodificação de URL, substituição por regex, string aleatória).
  - `x sed`, `x sd`, `x grep`, `x rg` — edição de streams e busca de alto desempenho.
- **Sistema e rede**:
  - `x id`, `x df`, `x free`, `x ps`, `x stat`, `x hash` — status do sistema e impressão digital de arquivos (saída estruturada no modo pipe).
  - `x ip`, `x dns`, `x ping`, `x curl`, `x ssh` — diagnóstico de rede, geolocalização e gestão de conexões.
- **Mensageria**:
  - `x feishu`, `x dingtalk`, `x telegram`, `x discord` — envio de notificações por bot.
- **Ambientes de execução**:
  - `x python`, `x node`, `x go`, `x bun`, `x java`, `x deno` — configuração do ambiente de execução.
- **DevOps e contêineres**:
  - `x docker` — gerenciamento de Docker aprimorado (atenção: o comportamento difere do `docker` nativo).
  - `x gh`, `x gl`, `x git` — wrappers de CLI para plataformas de hospedagem de código.
- **Repositório de scripts na nuvem (`x hub`)**:
  - `x hub login` — entrar na conta ou registrar uma conta (a IA pode rodar este comando direto para fazer login).
  - `x hub file put/get/ls/cat` — enviar, baixar, listar e ver arquivos na nuvem.
  - `x hub file share <cloud_path>` — criar um link de compartilhamento para um arquivo na nuvem; aceita `--expires` para definir a validade.
  - `x hub file share zip <cloud_zip_path>` — descompactar um zip na nuvem e gerar um link de compartilhamento de site com vários arquivos, útil para hospedar sites estáticos (o zip precisa conter index.html); aceita `--entry` para indicar o arquivo de entrada.
  - `x hub file share ls` / `x hub file share rm` — ver e apagar links de compartilhamento.
  - `x hub cc` — compilação na nuvem de scripts em Go/Zig/Rust.
  - `x hub rag ask/upload` — busca na base de conhecimento da IA e envio de documentos.
  - `x hub account/access/org` — gestão de contas, controle de acesso e organizações.
- **Plataformas e ferramentas**:
  - `x mac` — informações do sistema macOS e bateria; `x termux` — aprimoramentos para o ambiente Android.
  - `x zuz` — descompactação inteligente (detecta o formato automaticamente); `x gram`, `x writer` — orquestração de fluxos de trabalho da IA.
  - `x tldr`, `x man`, `x cht` — exemplos de comandos rápidos e folhas de consulta.

## 6. Skills de IA

O X-CMD oferece mais de 200 skills para ampliar a consciência de contexto do Agente:
- `x skill ll`: liste todas as skills disponíveis ou veja todas as skills coletadas (https://x-cmd.com/ai.md).
- `x skill suggest`: obtenha recomendações com base no diretório atual (útil ao montar um projeto ou escolher ferramentas).
- `x skill add <skill-id>`: ative uma skill específica.
- `x agent setup`: instale os prompts e as skills do x-cmd no Agente atual.

## 7. Recuperação de erros

- Se um comando falhar, rode `x <module> --help` para conferir o uso correto.
- Se um módulo não for encontrado, rode `x --help` para procurar os módulos disponíveis.
- Se o download de um pacote der timeout, tente de novo uma vez ou use `x install <pkg>` para tentar pelo gerenciador de pacotes do sistema.

## 8. Referências

- Oficial: https://x-cmd.com
- Todos os módulos (333+): https://x-cmd.com/mod.md (ou `x --help`)
- Todos os pacotes (500+): https://x-cmd.com/pkg.md (ou `x env ll`)
- Skills de IA / MCP coletadas (140+): https://x-cmd.com/ai.md (ou `x skill ll`)
- Receitas de instalação de software coletadas (1200+): https://x-cmd.com/install.md (ou `x install ll`)
- Documentação local: `x nihao --llmstxt`
