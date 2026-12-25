---
url: /pt-pt/mod/env.md
---
# x env

Gerir pacotes, runtimes de linguagens de programação e ferramentas de CLI no ambiente do utilizador, com suporte à troca entre várias versões, utilização temporária, injeção de variáveis de ambiente e recolha de lixo


::: tip
Escreve o comando `x env use` para usar a aplicação interativa do módulo env.
:::


## Exemplos

Usar a aplicação interativa para ver e descarregar pacotes

```sh
x env
```

Listar todas as versões disponíveis do node

```sh
x env ls -a node
```

Usar a versão predefinida do node na sessão de shell atual

```sh
x env try node
```

Configurar a utilização da versão predefinida do node no ambiente do utilizador atual

```sh
x env use node
```

Remover o software instalado usando uma aplicação interativa

```sh
x env gc
```

Executar o ficheiro helloworld.js usando o node v18.12.0

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Introdução



O módulo `env` é construído sobre a base do módulo `pkg` (o módulo de gestão de pacotes do X). É uma ferramenta para gerir ambientes de desenvolvimento e dependências, projetada para gerir globalmente as versões e os ambientes de todo software, plugin e linguagem descarregados pelo `x`.



Observamos que a maioria das ferramentas de gestão de ambiente do mainstream é feita para uma linguagem específica, como o nvm do node, o rvm do Ruby, o pyenv do Python etc. Linguagens diferentes exigem instalar ferramentas diferentes, o que aumenta a complexidade e a curva de aprendizagem.



Nesse contexto, desenvolvemos o nosso próprio módulo de gestão de ambiente. Com o `env`, os desenvolvedores podem gerir ao mesmo tempo várias linguagens e software descarregados pelo `x`. Ele permite trocar facilmente as configurações de ambiente entre projetos diferentes, garantindo o isolamento entre eles e facilitando a partilha das dependências do projeto.



Na implementação do módulo `env`, não só nos concentramos em referência às ferramentas de gestão de ambiente do mainstream atual, mas também em como conseguir o uso e a troca rápidos de diferentes versões num contexto não global, integrando-se aos módulos `advise` e `tui` para uma experiência de uso melhor.



## Implementação dos ambientes global e não global



**Ambiente global:**

Usamos links simbólicos para garantir que o ambiente seja usado na sessão atual e nas seguintes. Tu podes usar `x env use {candidate}` ou `x env use {candidate}={version}` para usá-lo.



**Ambientes não globais:**
1. O primeiro tipo de ambiente não global acrescenta variáveis de ambiente, válidas apenas na sessão atual. Tu podes usar `x env try {candidate}` ou `x env try {candidate}={version}` para usá-lo.
2. O segundo modo não global é específico de um projeto ou ficheiro, usando um ambiente específico apenas na execução daquele projeto ou ficheiro. Ele funciona por meio de registo e restauração. Tu podes usar `x env exec {candidate}={version} -- {command}` para usá-lo.
3. Além disso, oferecemos uma forma não global de injetar variáveis de ambiente em funções. Tu podes usar `x {candidate}` para usá-lo.



## Outros trabalhos semelhantes (divididos em três tipos)


- **Sem necessidade de privilégio, instala no diretório do utilizador:**
   - Exemplos:
      1. `pkg/env` do `x-cmd`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Vantagens:
      1. Sem necessidade de root ou privilégios especiais, o que melhora bastante a segurança do sistema.
      2. Limitado ao utilizador atual ou até mesmo à sessão de shell atual, o que aumenta a estabilidade do sistema.
      3. Permite a coexistência de várias versões e combinações de software.
   - Desvantagens:
      1. Se houver vários utilizadores, o mesmo software precisa de ser instalado separadamente para cada um, ocupando mais armazenamento. O `pkg/env` pode oferecer processos adicionais para alcançar um certo grau de partilha sem comprometer a segurança.
      2. Alguns softwares podem ter perdas de desempenho ou de usabilidade por não dependerem de bibliotecas do sistema e de sistemas específicos.
      3. A compilação usa dependências com caminho relativo, exigindo ajustes para software de biblioteca dinâmica tradicional, o que pode introduzir bugs desconhecidos.
   - Vantagens complementares em relação ao Scoop e ao Asdf:
      - Pode ser usado em ash e dash, sendo portanto compatível com o Alpine.
      - Otimizado para descarregar das redes da China.
      - Oferece outras vantagens especiais quando combinado com outros módulos do x-cmd.
   - Por isso, apresentamos esses dois módulos, permitindo que o utilizador instale e use asdf e scoop rapidamente, e incluímos a completion de comandos.
      1. asdf - Vê os nossos esforços no módulo asdf.
      2. scoop: vale a pena mencionar que o scoop é escrito em PowerShell. Os utilizadores podem instalar software parecidos com os do Windows direto usando o módulo scoop no WSL ou no gitbash.


- **O gestor em si exige instalação com privilégio, mas a instalação do software não:**
  1. chocolatey
     - Oferecemos o módulo `choco`, em homenagem ao primeiro gestor de pacotes do Windows que usei (2016).
  2. nix, guix, brew:
     - Nix, Guix e Brew são soluções muito bem-sucedidas e influentes, e o x-cmd continuará a aprender com elas.
     - Experiência de uso melhorada na região da China por meio do [módulo proxy](/pt-pt/mod/proxy.md).
     - Nomeação unificada para pacotes comuns por meio do [módulo install](/pt-pt/install/.md), aliviando as preocupações de quem desenvolve entre sistemas.


- **Os gestores de pacotes embebidos no sistema (exigem instalação com privilégio):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - Planeamos estudar essas soluções. Como mencionado antes, vamos ajudar os utilizadores a usar o [módulo proxy](/pt-pt/mod/proxy.md) e o [módulo install](/pt-pt/install/.md) para uma experiência melhor.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x env try](/pt-pt/mod/env/try.md) | Usar temporariamente o pacote especificado na sessão de shell atual. Com base em `x pkg try`. |
| [x env untry](/pt-pt/mod/env/untry.md) | Remover o pacote especificado da sessão de shell atual. Com base em `x pkg untry`. |
| [x env use](/pt-pt/mod/env/use.md) | Adicionar o pacote especificado ao ambiente do utilizador. Com base em `x pkg use`. |
| [x env unuse](/pt-pt/mod/env/unuse.md) | Remover o pacote especificado do ambiente do utilizador. Com base em `x pkg unuse`. |
| [x env upgrade](/pt-pt/mod/env/upgrade.md) | Atualizar os pacotes no ambiente do utilizador para a versão 'default'. Com base em `x pkg upgrade`. |
| [x env boot](/pt-pt/mod/env/boot.md) | Injetar as variáveis de ambiente correspondentes na aplicação pkg especificada. Por exemplo, JAVA_HOME do java |
| [x env unboot](/pt-pt/mod/env/unboot.md) | Limpar as variáveis de ambiente injetadas pelo comando `env boot` |
| [x env gc](/pt-pt/mod/env/gc.md) | Desinstala o pacote especificado (se existir) sem afetar pacotes ativos ou dependências e, em seguida, remove pacotes órfãos para libertar espaço em disco. |
| [x env --app](/pt-pt/mod/env/--app.md) | Usar a aplicação interativa para ver e instalar pacotes |
| [x env ls](/pt-pt/mod/env/ls.md) | Listar as versões candidatas em uso ou disponíveis |
| [x env ll](/pt-pt/mod/env/ll.md) | Apresentar todos os pacotes de software e as respetivas classificações |
| [x env la](/pt-pt/mod/env/la.md) | Listar todas as versões disponíveis do pacote especificado |
| [x env depend](/pt-pt/mod/env/depend.md) | Verificar as dependências dos pacotes |
| [x env which](/pt-pt/mod/env/which.md) | Apresentar o caminho dos comandos instalados |
| [x env exec](/pt-pt/mod/env/exec.md) | Executar o ficheiro executável usando a aplicação pkg especificada |
| [x env var](/pt-pt/mod/env/var.md) | Fazer uma cópia de segurança ou recuperar o ambiente |
