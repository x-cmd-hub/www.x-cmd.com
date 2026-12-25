---
url: /pt-pt/start/developer.md
---

# Introdução para desenvolvedores

Como alguém apaixonado por scripts, o objetivo do x-cmd pode ser resumido numa frase:

> Como fazer os scripts que escrevemos executarem rápido em diferentes ambientes.

## Problemas a resolver

::::ol
:::li Descarregar o script
:::

:::li Instalar as dependências de runtime
Descarregar a pedido o ambiente de linguagem de script, iniciar a instalação das bibliotecas de dependência e a execução
:::
::::

Continuar com TypeScript/Node.js ou Golang seria bastante fácil. Na verdade, a primeira versão foi escrita em TypeScript, implementando uma funcionalidade parecida com o npx. Depois, por causa de problemas de eficiência no arranque, ela foi reescrita em Go. Até há três anos, começou a explorar possíveis soluções em bash e posix-shell. Depois de três anos de exploração, o x-cmd finalmente ganhou forma.

## O x-cmd de hoje praticamente faz o que o asdf faz

::::ul
:::li Cobertura de recursos
A funcionalidade do asdf (asdf = nvm + pyenv + sdkman + vários gestores de ambientes de linguagem)
:::

:::li Diferenças técnicas
O asdf é escrito em bash, o x-cmd usa posix-shell e awk mais compatíveis. Sendo mais recente, o x-cmd tem uma sobrecarga de carregamento e de arranque muito menor
:::

:::li Número de pacotes
As ferramentas instaláveis pelo asdf (800+) são relativamente mais numerosas do que as do x-cmd (500+). Para garantir a estabilidade e a segurança das fontes de download, o x-cmd reempacota e publica diretamente a maioria das ferramentas, o que dá bastante trabalho
:::

:::li Complementaridade dos ecossistemas
O x-cmd oferece um módulo asdf; quem usa asdf pode usar o módulo asdf para aceder diretamente ao imenso ecossistema do asdf. O asdf depende do git; o x-cmd pode descarregar e instalar automaticamente o git no ambiente local do utilizador quando a instalação global do git não for conveniente, seguindo o princípio da mínima invasão
:::
::::

## Aprimoramentos do Git

::::ul
:::li Módulo git
Oferece aprimoramentos para comandos comuns do domínio git — por exemplo, apagar permanentemente um ficheiro de um repositório
:::

:::li Módulo gitconfig
Oferece funcionalidade de configuração declarativa para projetos
:::

:::li githook
Oferece funcionalidade parecida com a do husky
:::

:::li Ferramentas de CLI
CLIs leves mas altamente interativas para serviços git comuns — [gh](/pt-pt/mod/gh.md), [gt](/pt-pt/mod/gt.md) etc. — implementadas em sh/awk
:::
::::

## IA/LLM

(A ser acrescentado)

## Aprimoramentos para diferentes sistemas de ambiente de desenvolvimento

(A ser acrescentado)

## Acesso rápido a ferramentas de CLI de serviços em nuvem

(A ser acrescentado)
