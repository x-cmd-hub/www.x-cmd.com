---
url: /pt-br/pkg/diff-install-method.md
---

# x-cmd pkg

## A intenção original do x-cmd pkg

1. Falando sem rodeios, eu não queria desenvolver um gerenciador de pacotes porque a tarefa é pesada demais. Mas, pensando na experiência do usuário — o mod precisa rodar de forma leve em vários shells posix e em várias regiões —, recriar a roda era a única opção.
2. O objetivo mais importante do x-cmd pkg é dar suporte aos mods — as várias demandas de desenvolvimento, manutenção e teste representadas pelos vários módulos do x-cmd.
3. Com base em 1 e 2, o pkg sempre teve uma meta bem pequena (de outro ponto de vista, bem ingrata):
    - No começo, o plano era oferecer só os 20 pacotes mais usados, e achava-se que 100 já bastariam.
    - Inicialmente, o plano era oferecer só pacotes que ficassem abaixo de 1MB depois da compressão com xz, o que mais tarde foi ampliado para 5MB e, a contragosto, aceito em 30MB.
4. Mas, do começo ao fim, acreditamos que, enquanto for um pacote oferecido pelo x-cmd, ele tem de ser de alta qualidade, atendendo aos seguintes requisitos:
    - Todos devem suportar Linux/Mac/Windows ao mesmo tempo (mais tarde, FreeBSD/OpenBSD/NetBSD também serão suportados).
    - Oferecer a versão mais recente — não deixar de fora os recursos mais poderosos; oferecer várias versões estáveis — para atender às possíveis combinações estranhas que podem acontecer em instalações reais, no cliente.
    - O mais importante: seguro, com código-fonte claro e confiável.
    - Insistimos em escrever uma recomendação para cada pacote e oferecer demonstrações correspondentes — para baixar a barreira de uso de pacotes novos, deixar o usuário começar a usá-los mais rápido e dar espaço às boas ferramentas.
5. Hoje são 536, e ainda há uma lista de tarefas considerável:
    - O mundo é incrível demais e os nossos usuários são curiosos demais — embora seja trabalhoso, também vale a pena, não é?
    - Porém, os recursos de desenvolvimento atuais do x-cmd são limitados. Portanto, pode haver problemas em vários links; se você encontrar algum, seja bem-vindo a abrir uma [issue](https://github.com/x-cmd/x-cmd/issues) — vamos processá-la o quanto antes.

## O que o sistema de pacotes do x-cmd não vai fazer

1. O x-cmd/pkg não será compatível com arquivos de configuração antigos, como o `.nvmrc`:
    - Os recursos de desenvolvimento são limitados.
    - Descobrimos que o asdf já é suportado, então deixamos isso por conta do asdf — o x-cmd oferece o módulo asdf e um método de instalação em um clique para o asdf (o x-cmd resolve automaticamente a dependência de git do asdf).
2. O x-cmd/pkg não vai virar um gerenciador de pacotes do sistema inteiro:
    - Na minha visão, o trabalho mais importante e trabalhoso de uma distribuição de sistema operacional é o sistema de pacotes de software — no fim das contas, o que o usuário precisa mesmo é do valor do software.
    - Uma distribuição de sistema operacional séria faz muito teste no sistema de pacotes e pode até considerar o hardware a ser adaptado.
    - Muitas dessas preocupações estão além da capacidade do x-cmd.
    - Esse trabalho não é o valor central do x-cmd — o x-cmd é só um script elf leve e feliz que ajuda o usuário a injetar o poder dos scripts no ambiente de que ele precisa.
    - Por isso, desde o começo, pensamos em como integrar melhor a gerenciadores de pacotes como apt/dnf/apk/brew/asdf/scoop/winget/choco e oferecer algumas interações e empacotamento em módulos, para que o comportamento deles seja o mais consistente possível.
3. O x-cmd/pkg não vai virar um gerenciador de software de desktop:
    - A carga de trabalho é grande demais.
    - Além do gerenciador de pacotes do sistema, existem também flatpak/snap/appimage.

## Como um desenvolvedor que trabalha bastante, mas também é um usuário feliz, a gente usa

1. Normalmente uso `x jq`, `x yq`, `x tmux` sem pensar; nunca me preocupo se o software relacionado está instalado ou não.
2. Se você quiser manter um projeto em node, pode usar `x nvm` ou `x asdf`.
3. Para instalar software de uso comum, use `x install brew` para instalar o brew, ou `x install docker`, ou `x install sdkman`.
4. Em Debian/Ubuntu, se você esbarrar com uma cadeia de compilação ou software de nível de sistema, use `x apt` para achar o software correspondente, confirmar a instalação com um clique; o mesmo vale para os outros sistemas (sistema RedHat ou sistema Alpine).
5. Use `x scoop` ou `x asdf` para explorar software novo.

## asdf, scoop e choco de terceiros são boas escolhas

1. O [asdf](/pt-br/mod/asdf.md) tem uma enorme quantidade de pacotes da comunidade — nós contamos, perto de 900. É uma comunidade vibrant; o pkg do x-cmd adota o modelo de o usuário submeter demandas, o x-cmd revisar e escrever o empacotamento e depois integrá-lo, o que é relativamente conservador e, claro, tem um número menor.
2. O [scoop](/pt-br/mod/scoop.md) integra diferentes pacotes de software no Windows; mais importante, a maior parte do software do scoop não exige privilégios para instalar e usar.
3. O [choco](/pt-br/mod/choco.md) é o gerenciador de pacotes dos sistemas Windows. Também foi o primeiro gerenciador de software do Windows que eu usei. Tem uma enorme quantidade de pacotes de software.

## Gerenciadores de pacotes no nível do sistema

1. O [apt](/pt-br/mod/apt.md) é o gerenciador de pacotes dos sistemas Debian/Ubuntu.
2. O [pacman](/pt-br/mod/pacman.md) é o gerenciador de pacotes dos sistemas Alpine.
3. O [dnf](/pt-br/mod/dnf.md) é o gerenciador de pacotes dos sistemas Fedora.
4. O [apk](/pt-br/mod/apk.md) é o gerenciador de pacotes dos sistemas Alpine.
5. O [brew](/pt-br/mod/brew.md) é o gerenciador de pacotes dos sistemas Mac.
6. O [winget](/pt-br/mod/winget.md) é o gerenciador de pacotes dos sistemas Windows.
