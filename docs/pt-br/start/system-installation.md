---
url: /pt-br/start/system-installation.md
---

# Instalando o x-cmd pelo gerenciador de pacotes do sistema

O x-cmd pode ser instalado pelo gerenciador de pacotes embutido no sistema.

:::warning
O método de instalar o `x-cmd` pelo gerenciador de pacotes do sistema ainda é experimental. Use com cuidado.
:::

## Características da instalação pelo gerenciador de pacotes do sistema

1. O x-cmd é desenhado para funcionar sem privilégios, então por padrão ele é instalado apenas no espaço de usuário do usuário atual. A versão atual ainda não implementa o compartilhamento de dados entre múltiplos usuários. Para as instâncias do `x-cmd` instaladas pelo gerenciador de pacotes do sistema, cada usuário precisa ativar e configurar separadamente.

2. Embora o `x-cmd` possa ser chamado como comando externo, a vantagem dele está na customização profunda e na integração com o shell interativo. Carregar o `x-cmd` na partida do shell maximiza as vantagens dos módulos (partida mais rápida, modificação automática de variáveis de ambiente etc.).

## Processo de instalação e princípios

Instalar o `x-cmd` pelo gerenciador de pacotes essencialmente coloca uma versão estável do código-fonte do `x-cmd` em um diretório legível globalmente (por exemplo, `/usr/share/x-cmd`) e coloca um script executável chamado `x-cmd` em `/usr/bin`.

Como a instalação pelo gerenciador de pacotes do sistema não é adequada para modificar o diretório HOME de um usuário específico, depois da instalação bem-sucedida o usuário precisa chamar explicitamente o comando `x-cmd` para concluir a ativação. Essa etapa copia o código-fonte de `/usr/share/x-cmd` para o diretório `$HOME/.x-cmd.root` do usuário.

:::tip Por que usar cópia em vez de symlinks?
Para evitar problemas de código faltando ou de inconsistência de versão no ambiente do usuário quando o gerenciador de pacotes do sistema atualizar ou remover o `x-cmd` no futuro. Esse método garante a independência e a estabilidade de cada ambiente de usuário.
:::

<!-- :::info Sobre versões
Por causa dos ciclos de revisão de submissão, a versão do x-cmd nos gerenciadores de pacotes do sistema pode ser uma versão estável mais antiga (normalmente 5 a 10 versões minor atrás). Os usuários podem atualizar para a versão mais recente com `x upgrade` depois da ativação.
::: -->

:::

## Gerenciadores de pacotes do sistema suportados no momento

::::ol
:::li Passo 1: escolha a instalação pelo gerenciador de pacotes conforme o sistema

| Gerenciador de pacotes | Comando de instalação |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` ou `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = aguardando revisão da comunidade
:::

:::li Passo 2: ative no ambiente do usuário atual depois da instalação bem-sucedida
```bash
x-cmd
```

O comando de ativação instala o `x-cmd` no diretório do usuário (`$HOME/.x-cmd.root`) e configura o ambiente do shell.

**Não esqueça de executar este passo!**
:::

:::li Passo 3: (opcional) configure o shell não-POSIX

O passo 2 não configura automaticamente o carregamento dos shells não-POSIX. Os usuários precisam definir explicitamente:

| Shell não-POSIX | Comando de configuração |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

Se o shell já carregou o x-cmd, você pode usar direto o `x` em vez do `x-cmd`.
:::
::::

## Direções de desenvolvimento futuro

::::ul
:::li Código-fonte do x-cmd compartilhado entre múltiplos usuários
A estratégia atual de instalação e ativação pelo sistema é bem conservadora, com estabilidade e disponibilidade como objetivos principais. O código-fonte do x-cmd é pequeno (só 1.5MB compactado), então a necessidade de otimização de armazenamento não é significativa.
:::
:::li [x-cmd pkg](/pt-br/pkg.md) compartilhado para evitar downloads duplicados (alta prioridade)
1. **Otimização primária — Rede**: priorizar a otimização do mecanismo de cache de download compartilhado entre usuários, evitando downloads duplicados de pacotes de instalação. Use verificação rigorosa de hash para impedir adulteração ou falsificação do cache do usuário.
2. **Otimização secundária — Armazenamento**: considerar o uso de symlinks ou hard links para realizar a instalação de softwares compartilhada entre múltiplos usuários. Isso exige que os usuários usem o modo privilegiado ou usuários/grupos específicos para gerenciar o espaço de software compartilhado.
:::
::::

## Perguntas frequentes

:::details Por que oferecer a instalação pelo gerenciador de pacotes do sistema se já existe um script de instalação? {open}

Os gerenciadores de pacotes do sistema se ajustam melhor aos hábitos dos usuários de distribuições, se integram de forma natural ao fluxo de trabalho de gestão de software do sistema e unificam instalação, atualização, desinstalação e gerenciamento de versões. Também são mais adequados a Docker, CI/CD e ambientes corporativos. Além disso, os gerenciadores de pacotes do sistema oferecem instalação em nível de sistema: instale uma vez para todos os usuários do sistema. Portanto, oferecer suporte aos gerenciadores de pacotes do sistema não pretende substituir o script de instalação, e sim ajudar o x-cmd a se integrar melhor ao ecossistema de cada distribuição.

:::

:::details Não consigo usar o comando `x` depois da instalação? {open}
Certifique-se de ter executado o comando `x-cmd` para ativar no usuário atual.

Se ainda não funcionar, verifique se o arquivo de configuração do seu shell (por exemplo, `.bashrc`, `.zshrc` etc.) está corretamente configurado com as variáveis de ambiente e as funções de shell do x-cmd. Tente reiniciar o shell ou carregar manualmente o arquivo de configuração do shell.
:::

<!-- :::details A versão do `x-cmd` instalada pelo gerenciador de pacotes do sistema está muito antiga? {open}
A versão do `x-cmd` nos gerenciadores de pacotes do sistema costuma ficar um pouco atrás da versão estável mais recente. Depois de ativar o `x-cmd`, você pode usar o comando `x upgrade` para atualizar para a versão mais recente.

Observe que isso atualiza apenas a versão do `x-cmd` no diretório do usuário atual; a versão no diretório global do sistema continua antiga.
::: -->

:::details Como desinstalar o `x-cmd` instalado pelo gerenciador de pacotes do sistema? {open}
Use o comando do gerenciador de pacotes correspondente para desinstalar o `x-cmd`. Por exemplo, sistemas que usam `apt` podem usar o comando `sudo apt remove x-cmd`.

Depois da desinstalação, pode ser preciso apagar manualmente o diretório `$HOME/.x-cmd.root` e limpar as configurações relacionadas ao `x-cmd` nos arquivos de configuração do shell.
:::

:::details Por que é necessário copiar o código-fonte do `x-cmd` para o diretório do usuário? {open}
Como mencionado acima, é para não afetar o ambiente `x-cmd` do usuário quando o gerenciador de pacotes do sistema atualizar ou remover o `x-cmd`. Copiar o código-fonte garante a independência e a estabilidade do ambiente `x-cmd` de cada usuário.
:::

:::details Qual a diferença entre a instalação pelo gerenciador de pacotes do sistema e a instalação manual? {open}
As principais diferenças estão no local de instalação e no gerenciamento de versões:
- A instalação pelo gerenciador de pacotes do sistema instala o `x-cmd` no diretório global do sistema e gerencia as versões pelo gerenciador de pacotes do sistema
- A instalação manual instala o `x-cmd` no diretório do usuário e as versões são gerenciadas pelo usuário
- A instalação pelo gerenciador de pacotes do sistema exige a ativação manual do usuário, enquanto a instalação manual costuma completar a ativação automaticamente
:::

:::
