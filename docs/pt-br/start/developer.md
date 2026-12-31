---
url: /pt-br/start/developer.md
---

# Introdução para desenvolvedores

Como alguém apaixonado por scripts, o objetivo do x-cmd pode ser resumido em uma frase:

> Como fazer os scripts que escrevemos rodarem rápido em diferentes ambientes.

## Problemas a resolver

::::ol
:::li Baixar o script
:::

:::li Instalar as dependências de runtime
Baixar sob demanda o ambiente de linguagem de script, disparar a instalação das bibliotecas de dependência e disparar a execução
:::
::::

Seguir com TypeScript/Node.js ou Golang seria bem fácil. Na verdade, a primeira versão foi escrita em TypeScript, implementando uma funcionalidade parecida com o npx. Depois, por causa de problemas de eficiência de partida, ela foi reescrita em Go. Até três anos atrás, começou a explorar possíveis soluções em bash e posix-shell. Depois de três anos de exploração, o x-cmd finalmente ganhou forma.

## O x-cmd de hoje praticamente faz o que o asdf faz

::::ul
:::li Cobertura de recursos
A funcionalidade do asdf (asdf = nvm + pyenv + sdkman + vários gerenciadores de ambientes de linguagem)
:::

:::li Diferenças técnicas
O asdf é escrito em bash, o x-cmd usa posix-shell e awk mais compatíveis. Como novato, o x-cmd tem uma sobrecarga de carregamento e partida muito menor
:::

:::li Número de pacotes
As ferramentas instaláveis pelo asdf (800+) são relativamente mais que as do x-cmd (500+). Para garantir a estabilidade e a segurança da fonte de download, o x-cmd reempacota e publica diretamente a maioria das ferramentas, o que dá bastante trabalho
:::

:::li Complementaridade dos ecossistemas
O x-cmd oferece um módulo asdf; quem usa asdf pode usar o módulo asdf para acessar diretamente o imenso ecossistema do asdf. O asdf depende do git; o x-cmd pode baixar e instalar automaticamente o git no ambiente local do usuário quando a instalação global do git não for conveniente, seguindo o princípio da menor invasão
:::
::::

## Aprimoramentos do Git

::::ul
:::li Módulo git
Oferece aprimoramentos para comandos comuns do domínio git — por exemplo, apagar permanentemente um arquivo de um repositório
:::

:::li Módulo gitconfig
Oferece funcionalidade de configuração declarativa para projetos
:::

:::li githook
Oferece funcionalidade parecida com a do husky
:::

:::li Ferramentas de CLI
CLIs leves mas altamente interativas para serviços git comuns — [gh](/pt-br/mod/gh.md), [gt](/pt-br/mod/gt.md) etc. — implementadas em sh/awk
:::
::::

## IA/LLM

(A ser acrescentado)

## Aprimoramentos para diferentes sistemas de ambiente de desenvolvimento

(A ser acrescentado)

## Acesso rápido a ferramentas de CLI de serviços em nuvem

(A ser acrescentado)
