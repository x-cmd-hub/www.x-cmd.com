---
url: /pt-pt/start/dependency.md
---

# Dependências de runtime

O `x-cmd` segue uma filosofia de **dependência mínima** desde o início da sua conceção, para garantir que os utilizadores possam instalar e executar sem atrito em vários ambientes de sistema, sem precisar de instalar componentes complexos adicionais.

## Dependências centrais: ferramentas já pré-instaladas no sistema

O runtime do x-cmd depende de ferramentas básicas que já vêm com o sistema (como ls, cat, mkdir, find, curl, awk). Para outras ferramentas que estendem as funcionalidades (como `7za`, `yq`, `fzf`), o x-cmd vai procurá-las no ambiente atual na primeira utilização. Se não as encontrar, vai descarregá-las da fonte oficial do pkg do x-cmd (ou da fonte oficial do conda, para as poucas que usam o esquema do pixi), sem exigir que os utilizadores as instalem manualmente antes.

::::ul
:::li `curl`/`wget`
A funcionalidade de requisições de rede do x-cmd depende principalmente do `curl`. Se o curl não estiver disponível no ambiente, o x-cmd usará automaticamente o `wget` para descarregar o curl.
:::
:::li `awk`
A funcionalidade de processamento de texto do x-cmd depende fortemente do awk.
:::
::::

## Sobre o AWK

As versões de `awk` em ambientes diferentes podem ter diferenças, como expressões regulares, suporte a UTF-8, estratégias de cache no processamento de streams etc. Fizemos tudo o possível para otimizar a compatibilidade. Se encontrares algum problema, envia uma [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip Para facilitar a reprodução e a localização do problema, informa na issue os **logs de erro/capturas de ecrã**, o **ambiente do sistema**, a **versão do AWK** e outras informações relevantes.
:::

### Implementações comuns de AWK

| awk | Sistema | Versão |
| --- | --- | --- |
| mawk | séries debian/ubuntu | 1.3.3/1.3.4 |
| nawk | macos | versão do nawk pré-instalada no macos 11 (Big Sur, lançado em 2020) e em sistemas posteriores |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora e outros sistemas | |

### MacOS e o nawk

**A biblioteca de awk do x-cmd é organizada por ficheiro**, enquanto o awk que vem com o MacOS 10 (Catalina) é uma versão mais antiga do nawk que não aceita vários argumentos `-f <awk-filepath>`. Usar o x-cmd nesse ambiente gera o erro: `/usr/bin/awk: too many -f options`.

:::warning Por que não há compatibilidade com as versões mais antigas do nawk?
Ao desenhar o módulo de awk em 2022, várias soluções alternativas foram experimentadas (como gerar ficheiros de awk mesclados em tempo de execução), mas as desvantagens eram evidentes:
1. Em tempo de execução são criados ficheiros temporários, o que traz sobrecarga adicional no sistema de ficheiros e custos de gestão
2. Cada partida precisa de detetar se os ficheiros de dependência foram atualizados, o que traz um custo de arranque
3. Várias versões do x-cmd sob o mesmo utilizador aumentam os custos de gestão dos ficheiros gerados

Considerando que as versões de awk que não têm suporte a esse recurso serão cada vez mais raras, a decisão foi abandonar o suporte a essa versão do nawk.
:::

**Soluções**:

::::ol
:::li Opção 1: Atualizar o AWK
Os utilizadores podem usar o comando `x cosmo use awk` para obter o binário de awk fornecido pelo cosmo. Depois de o x-cmd ser carregado no ambiente, esse awk passa a ter a preferência; ou podem usar o Homebrew para instalar o GAWK (`brew install gawk`).
:::
:::li Opção 2: Atualizar o sistema MacOS
É fortemente recomendado que os utilizadores atualizem a versão do macOS; por um lado, as versões mais novas do MacOS a partir de 2024 ainda têm suporte às versões Intel; por outro, a atualização permite receber as correções de segurança atempadamente.
:::
::::
