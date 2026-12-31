---
url: /pt-br/mod/env.md
---
# x env

Gerenciar pacotes, runtimes de linguagens de programação e ferramentas de CLI no ambiente do usuário, com suporte à troca entre várias versões, uso temporário, injeção de variáveis de ambiente e coleta de lixo


::: tip
Digite o comando `x env use` para usar o aplicativo interativo do módulo env.
:::


## Exemplo

Usar o aplicativo interativo para ver e baixar pacotes

```sh
x env
```

Listar todas as versões disponíveis do node

```sh
x env ls -a node
```

Usar a versão padrão do node na sessão de shell atual

```sh
x env try node
```

Configurar o uso da versão padrão do node no ambiente do usuário atual

```sh
x env use node
```

Remover o software instalado usando um aplicativo interativo

```sh
x env gc
```

Executar o arquivo helloworld.js usando o node v18.12.0

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Introdução



O módulo `env` é construído sobre a base do módulo `pkg` (o módulo de gerenciamento de pacotes do X). É uma ferramenta para gerenciar ambientes de desenvolvimento e dependências, projetada para gerenciar globalmente as versões e os ambientes de todo software, plugin e linguagem baixados pelo `x`.



Observamos que a maioria das ferramentas de gerenciamento de ambiente do mainstream é feita para uma linguagem específica, como o nvm do node, o rvm do Ruby, o pyenv do Python etc. Linguagens diferentes exigem instalar ferramentas diferentes, o que aumenta a complexidade e a curva de aprendizado.



Nesse contexto, desenvolvemos o nosso próprio módulo de gerenciamento de ambiente. Com o `env`, os desenvolvedores podem gerenciar ao mesmo tempo várias linguagens e softwares baixados pelo `x`. Ele permite trocar facilmente as configurações de ambiente entre projetos diferentes, garantindo o isolamento entre eles e facilitando o compartilhamento das dependências do projeto.



Na implementação do módulo `env`, não só nos concentramos em referência às ferramentas de gerenciamento de ambiente do mainstream atual, mas também em como conseguir o uso e a troca rápidos de diferentes versões em um contexto não global, integrando-se aos módulos `advise` e `tui` para uma experiência de uso melhor.



## Implementação dos ambientes global e não global



**Ambiente global:**

Usamos links simbólicos para garantir que o ambiente seja usado na sessão atual e nas seguintes. Você pode usar `x env use {candidate}` ou `x env use {candidate}={version}` para usá-lo.



**Ambientes não globais:**
1. O primeiro tipo de ambiente não global acrescenta variáveis de ambiente, válidas apenas na sessão atual. Você pode usar `x env try {candidate}` ou `x env try {candidate}={version}` para usá-lo.
2. O segundo modo não global é específico de um projeto ou arquivo, usando um ambiente específico apenas na execução daquele projeto ou arquivo. Ele funciona por meio de registro e restauração. Você pode usar `x env exec {candidate}={version} -- {command}` para usá-lo.
3. Além disso, oferecemos uma forma não global de injetar variáveis de ambiente em funções. Você pode usar `x {candidate}` para usá-lo.



## Outros trabalhos semelhantes (divididos em três tipos)


- **Sem necessidade de privilégio, instala no diretório do usuário:**
   - Exemplos:
      1. `pkg/env` do `x-cmd`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Vantagens:
      1. Sem necessidade de root ou privilégios especiais, o que melhora bastante a segurança do sistema.
      2. Limitado ao usuário atual ou até mesmo à sessão de shell atual, o que aumenta a estabilidade do sistema.
      3. Permite a coexistência de várias versões e combinações de software.
   - Desvantagens:
      1. Se houver vários usuários, o mesmo software precisa ser instalado separadamente para cada um, ocupando mais armazenamento. O `pkg/env` pode oferecer processos adicionais para alcançar um certo grau de compartilhamento sem comprometer a segurança.
      2. Alguns softwares podem ter perdas de performance ou de usabilidade por não dependerem de bibliotecas do sistema e de sistemas específicos.
      3. A compilação usa dependências com caminho relativo, exigindo ajustes para softwares de biblioteca dinâmica tradicional, o que pode introduzir bugs desconhecidos.
   - Vantagens complementares em relação ao Scoop e ao Asdf:
      - Pode ser usado em ash e dash, sendo portanto compatível com o Alpine.
      - Otimizado para baixar das redes da China.
      - Oferece outras vantagens especiais quando combinado com outros módulos do x-cmd.
   - Por isso, apresentamos esses dois módulos, permitindo que o usuário instale e use asdf e scoop rapidamente, e incluímos a completion de comandos.
      1. asdf - Veja os nossos esforços no módulo asdf.
      2. scoop: vale a pena mencionar que o scoop é escrito em PowerShell. Os usuários podem instalar softwares parecidos com os do Windows direto usando o módulo scoop no WSL ou no gitbash.


- **O gerenciador em si exige instalação com privilégio, mas a instalação do software não:**
  1. chocolatey
     - Oferecemos o módulo `choco`, em homenagem ao primeiro gerenciador de pacotes do Windows que usei (2016).
  2. nix, guix, brew:
     - Nix, Guix e Brew são soluções muito bem-sucedidas e influentes, e o x-cmd continuará aprendendo com elas.
     - Experiência de uso aprimorada na região da China por meio do [módulo proxy](/pt-br/mod/proxy.md).
     - Nomeação unificada para pacotes comuns por meio do [módulo install](/pt-br/install/.md), aliviando as preocupações de quem desenvolve entre sistemas.


- **Os gerenciadores de pacotes embutidos no sistema (exigem instalação com privilégio):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - Planejamos estudar essas soluções. Como mencionado antes, vamos ajudar os usuários a usar o [módulo proxy](/pt-br/mod/proxy.md) e o [módulo install](/pt-br/install/.md) para uma experiência melhor.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x env try](/pt-br/mod/env/try.md) | Usar o pacote especificado temporariamente na sessão de shell atual. Com base em `x pkg try`. |
| [x env untry](/pt-br/mod/env/untry.md) | Remover o pacote especificado da sessão de shell atual. Com base em `x pkg untry`. |
| [x env use](/pt-br/mod/env/use.md) | Adicionar o pacote especificado ao ambiente do usuário. Com base em `x pkg use`. |
| [x env unuse](/pt-br/mod/env/unuse.md) | Remover o pacote especificado do ambiente do usuário. Com base em `x pkg unuse`. |
| [x env upgrade](/pt-br/mod/env/upgrade.md) | Atualizar os pacotes no ambiente do usuário para a versão 'default'. Com base em `x pkg upgrade`. |
| [x env boot](/pt-br/mod/env/boot.md) | Injetar as variáveis de ambiente correspondentes no aplicativo pkg especificado. Por exemplo, JAVA_HOME do java |
| [x env unboot](/pt-br/mod/env/unboot.md) | Limpar as variáveis de ambiente injetadas pelo comando `env boot` |
| [x env gc](/pt-br/mod/env/gc.md) | Desinstala o pacote especificado (se houver) sem afetar pacotes ativos ou dependências e, em seguida, remove pacotes órfãos para liberar espaço em disco. |
| [x env --app](/pt-br/mod/env/--app.md) | Usar o aplicativo interativo para ver e instalar pacotes |
| [x env ls](/pt-br/mod/env/ls.md) | Listar as versões candidatas em uso ou disponíveis |
| [x env ll](/pt-br/mod/env/ll.md) | Exibir todos os pacotes de software e suas classificações |
| [x env la](/pt-br/mod/env/la.md) | Listar todas as versões disponíveis do pacote especificado |
| [x env depend](/pt-br/mod/env/depend.md) | Verificar as dependências dos pacotes |
| [x env which](/pt-br/mod/env/which.md) | Exibir o caminho dos comandos instalados |
| [x env exec](/pt-br/mod/env/exec.md) | Executar o arquivo executável usando o aplicativo pkg especificado |
| [x env var](/pt-br/mod/env/var.md) | Fazer backup ou recuperar o ambiente |
