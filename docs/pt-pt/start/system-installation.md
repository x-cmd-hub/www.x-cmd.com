---
url: /pt-pt/start/system-installation.md
---

# Instalar o x-cmd pelo gestor de pacotes do sistema

O x-cmd pode ser instalado pelo gestor de pacotes embebido no sistema.

:::warning
O método de instalar o `x-cmd` pelo gestor de pacotes do sistema ainda é experimental. Usa com cuidado.
:::

## Características da instalação pelo gestor de pacotes do sistema

1. O x-cmd é desenhado para funcionar sem privilégios, por isso, por defeito, é instalado apenas no espaço do utilizador atual. A versão atual ainda não implementa a partilha de dados entre múltiplos utilizadores. Para as instâncias do `x-cmd` instaladas pelo gestor de pacotes do sistema, cada utilizador precisa de ativar e configurar separadamente.

2. Embora o `x-cmd` possa ser invocado como comando externo, a sua vantagem está na personalização profunda e na integração com o shell interativo. Carregar o `x-cmd` no arranque do shell maximiza as vantagens dos módulos (arranque mais rápido, alteração automática das variáveis de ambiente etc.).

## Processo de instalação e princípios

Instalar o `x-cmd` pelo gestor de pacotes coloca, no essencial, uma versão estável do código-fonte do `x-cmd` num diretório legível por todos (por exemplo, `/usr/share/x-cmd`) e coloca um script executável chamado `x-cmd` em `/usr/bin`.

Como a instalação pelo gestor de pacotes do sistema não é adequada a alterar o diretório HOME de um utilizador específico, depois da instalação bem-sucedida o utilizador precisa de chamar explicitamente o comando `x-cmd` para concluir a ativação. Essa etapa copia o código-fonte de `/usr/share/x-cmd` para o diretório `$HOME/.x-cmd.root` do utilizador.

:::tip Por que usar cópia em vez de symlinks?
Para evitar problemas de código em falta ou de inconsistência de versões no ambiente do utilizador, quando o gestor de pacotes do sistema atualizar ou remover o `x-cmd` no futuro. Este método garante a independência e a estabilidade de cada ambiente de utilizador.
:::

<!-- :::info Sobre versões
Devido aos ciclos de revisão das submissões, a versão do x-cmd nos gestores de pacotes do sistema pode ser uma versão estável mais antiga (normalmente 5 a 10 versões atrás). Os utilizadores podem atualizar para a versão mais recente com `x upgrade` depois da ativação.
::: -->

:::

## Gestores de pacotes do sistema compatíveis no momento

::::ol
:::li Passo 1: escolhe a instalação pelo gestor de pacotes conforme o sistema

| Gestor de pacotes | Comando de instalação |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` ou `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = aguardando revisão da comunidade
:::

:::li Passo 2: ativa no ambiente do utilizador atual depois da instalação bem-sucedida
```bash
x-cmd
```

O comando de ativação instala o `x-cmd` no diretório do utilizador (`$HOME/.x-cmd.root`) e configura o ambiente do shell.

**Não te esqueças de executar este passo!**
:::

:::li Passo 3: (opcional) configura o shell não-POSIX

O passo 2 não configura automaticamente o carregamento dos shells não-POSIX. Os utilizadores precisam de definir explicitamente:

| Shell não-POSIX | Comando de configuração |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

Se o shell já carregou o x-cmd, podes usar diretamente o `x` em vez do `x-cmd`.
:::
::::

## Direções para o desenvolvimento futuro

::::ul
:::li Código-fonte do x-cmd partilhado entre múltiplos utilizadores
A estratégia atual de instalação e ativação pelo sistema é bem conservadora, com estabilidade e disponibilidade como objetivos principais. O código-fonte do x-cmd é pequeno (só 1,5 MB comprimido), por isso a necessidade de otimização de armazenamento não é significativa.
:::
:::li [x-cmd pkg](/pt-pt/pkg.md) partilhado para evitar downloads duplicados (alta prioridade)
1. **Otimização primária — Rede**: priorizar a otimização do mecanismo de cache de download partilhado entre utilizadores, evitando downloads duplicados dos pacotes de instalação. Usa uma verificação rigorosa do hash para impedir que a cache do utilizador seja adulterada ou falsificada.
2. **Otimização secundária — Armazenamento**: considerar o uso de symlinks ou hard links para realizar uma instalação de software partilhada entre múltiplos utilizadores. Isto exige que os utilizadores usem o modo privilegiado ou utilizadores/grupos específicos para gerir o espaço de software partilhado.
:::
::::

## Perguntas frequentes

:::details Por que oferecer a instalação pelo gestor de pacotes do sistema se já existe um script de instalação? {open}

Os gestores de pacotes do sistema ajustam-se melhor aos hábitos dos utilizadores de distribuições, integram-se de forma natural ao fluxo de trabalho de gestão de software do sistema e unificam instalação, atualização, desinstalação e gestão de versões. Também são mais adequados a Docker, CI/CD e ambientes corporativos. Além disso, os gestores de pacotes do sistema oferecem instalação em nível de sistema: instala uma vez para todos os utilizadores do sistema. Portanto, oferecer suporte aos gestores de pacotes do sistema não pretende substituir o script de instalação, e sim ajudar o x-cmd a se integrar melhor ao ecossistema de cada distribuição.

:::

:::details Não consigo usar o comando `x` depois da instalação? {open}
Certifica-te de ter executado o comando `x-cmd` para ativar no utilizador atual.

Se ainda não funcionar, verifica se o ficheiro de configuração do teu shell (por exemplo, `.bashrc`, `.zshrc` etc.) está corretamente configurado com as variáveis de ambiente e as funções de shell do x-cmd. Tenta reiniciar o shell ou carregar manualmente o ficheiro de configuração do shell.
:::

<!-- :::details A versão do `x-cmd` instalada pelo gestor de pacotes do sistema está muito antiga? {open}
A versão do `x-cmd` nos gestores de pacotes do sistema costuma ficar um pouco atrás da versão estável mais recente. Depois de ativar o `x-cmd`, podes usar o comando `x upgrade` para atualizar para a versão mais recente.

Nota que isto atualiza apenas a versão do `x-cmd` no diretório do utilizador atual; a versão no diretório global do sistema continua antiga.
::: -->

:::details Como desinstalar o `x-cmd` instalado pelo gestor de pacotes do sistema? {open}
Usa o comando do gestor de pacotes correspondente para desinstalar o `x-cmd`. Por exemplo, sistemas que usam `apt` podem usar o comando `sudo apt remove x-cmd`.

Depois da desinstalação, pode ser preciso apagar manualmente o diretório `$HOME/.x-cmd.root` e limpar as configurações relacionadas com o `x-cmd` nos ficheiros de configuração do shell.
:::

:::details Por que é necessário copiar o código-fonte do `x-cmd` para o diretório do utilizador? {open}
Como mencionado acima, é para não afetar o ambiente `x-cmd` do utilizador quando o gestor de pacotes do sistema atualizar ou remover o `x-cmd`. Copiar o código-fonte garante a independência e a estabilidade do ambiente `x-cmd` de cada utilizador.
:::

:::details Qual a diferença entre a instalação pelo gestor de pacotes do sistema e a instalação manual? {open}
As principais diferenças estão no local de instalação e na gestão de versões:
- A instalação pelo gestor de pacotes do sistema instala o `x-cmd` no diretório global do sistema e gere as versões pelo gestor de pacotes do sistema
- A instalação manual instala o `x-cmd` no diretório do utilizador e as versões são geridas pelo utilizador
- A instalação pelo gestor de pacotes do sistema exige a ativação manual do utilizador, enquanto a instalação manual costuma completar a ativação automaticamente
:::

:::
