---
url: /pt-br/start/dependency.md
---

# Dependências de runtime

O `x-cmd` segue uma filosofia de **dependência mínima** desde o início do seu design, para garantir que os usuários possam instalar e rodar sem atrito em vários ambientes de sistema, sem precisar instalar componentes complexos adicionais.

## Dependências centrais em ferramentas já pré-instaladas no sistema

O runtime do x-cmd depende de ferramentas básicas que já vêm com o sistema (como ls, cat, mkdir, find, curl, awk). Para outras ferramentas de extensão de funcionalidades (como `7za`, `yq`, `fzf`), o x-cmd vai procurá-las no ambiente atual no primeiro uso. Se não encontrar, vai baixá-las da fonte oficial do pkg do x-cmd (ou da fonte oficial do conda, para as poucas que usam o esquema do pixi), sem exigir que os usuários as instalem manualmente antes.

::::ul
:::li `curl`/`wget`
A funcionalidade de requisições de rede do x-cmd depende principalmente do `curl`. Se o curl não estiver disponível no ambiente, o x-cmd usará automaticamente o `wget` para baixar o curl.
:::
:::li `awk`
A funcionalidade de processamento de texto do x-cmd depende fortemente do awk.
:::
::::

## Sobre o AWK

As versões de `awk` em ambientes diferentes podem ter diferenças, como expressões regulares, suporte a UTF-8, estratégias de cache no processamento de streams etc. Fizemos o possível para otimizar a compatibilidade. Se você encontrar algum problema, envie uma [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip Para facilitar a reprodução e a localização do problema, informe na issue os **logs de erro/capturas de tela**, o **ambiente do sistema**, a **versão do AWK** e outras informações relevantes.
:::

### Implementações comuns de AWK

| awk | Sistema | Versão |
| --- | --- | --- |
| mawk | séries debian/ubuntu | 1.3.3/1.3.4 |
| nawk | macos | versão do nawk pré-instalada no macos 11 (Big Sur, lançado em 2020) e sistemas posteriores |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora e outros sistemas | |

### MacOS e o nawk

**A biblioteca de awk do x-cmd é organizada por arquivo**, enquanto o awk que vem no MacOS 10 (Catalina) é uma versão mais antiga do nawk que não aceita vários argumentos `-f <awk-filepath>`. Usar o x-cmd nesse ambiente gera o erro: `/usr/bin/awk: too many -f options`.

:::warning Por que não há compatibilidade com as versões mais antigas do nawk?
Ao desenhar o módulo de awk em 2022, várias soluções alternativas foram experimentadas (como gerar arquivos de awk mesclados em tempo de execução), mas as desvantagens eram evidentes:
1. Em tempo de execução são criados arquivos temporários, o que traz sobrecarga adicional no sistema de arquivos e custos de gerenciamento
2. Cada partida precisa detectar se os arquivos de dependência foram atualizados, o que traz custo de partida
3. Várias versões do x-cmd sob o mesmo usuário aumentam os custos de gerenciamento dos arquivos gerados

Considerando que as versões de awk que não suportam esse recurso serão cada vez mais raras, a decisão foi abandonar o suporte a essa versão do nawk.
:::

**Soluções**:

::::ol
:::li Opção 1: Atualizar o AWK
Os usuários podem usar o comando `x cosmo use awk` para obter o binário de awk fornecido pelo cosmo. Depois que o x-cmd é carregado no ambiente, esse awk tem a preferência; ou use o Homebrew para instalar o GAWK (`brew install gawk`).
:::
:::li Opção 2: Atualizar o sistema MacOS
É fortemente recomendado que os usuários atualizem a versão do macOS; por um lado, as versões mais novas do MacOS a partir de 2024 ainda suportam as versões Intel; por outro, a atualização permite receber as correções de segurança em tempo hábil.
:::
::::
