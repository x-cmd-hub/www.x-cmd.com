---
url: /pt-pt/pkg/diff-install-method.md
---

# x-cmd pkg

## A intenção original do x-cmd pkg

1. Falando sem rodeios, eu não queria desenvolver um gestor de pacotes porque a tarefa é pesada demais. Mas, pensando na experiência do utilizador — o mod precisa de correr de forma leve em vários shells POSIX e em várias regiões —, reinventar a roda era a única opção.
2. O objetivo mais importante do x-cmd pkg é dar suporte aos mods — as várias necessidades de desenvolvimento, manutenção e teste representadas pelos vários módulos do x-cmd.
3. Com base em 1 e 2, o pkg sempre teve uma meta bem pequena (de outro ponto de vista, bem ingrata):
    - No início, o plano era oferecer só os 20 pacotes mais usados, e achava-se que 100 já bastariam.
    - Inicialmente, o plano era oferecer só pacotes que ficassem abaixo de 1MB depois da compressão com xz, o que mais tarde foi ampliado para 5MB e, a contragosto, aceite em 30MB.
4. Mas, do início ao fim, acreditamos que, enquanto for um pacote oferecido pelo x-cmd, tem de ser de alta qualidade, atendendo aos seguintes requisitos:
    - Todos devem suportar Linux/Mac/Windows ao mesmo tempo (mais tarde, FreeBSD/OpenBSD/NetBSD também passaram a ser compatíveis).
    - Oferecer a versão mais recente — não deixar de fora os recursos mais poderosos; oferecer várias versões estáveis — para atender às possíveis combinações estranhas que podem acontecer em instalações reais, no cliente.
    - O mais importante: seguro, com código-fonte claro e fiável.
    - Insistimos em escrever uma recomendação para cada pacote e oferecer demonstrações correspondentes — para baixar a barreira de uso de pacotes novos, deixar o utilizador começar a usá-los mais depressa e deixar as boas ferramentas brilharem.
5. Hoje são 536, e ainda há uma lista de tarefas considerável:
    - O mundo é incrível demais e os nossos utilizadores são curiosos demais — embora seja trabalhoso, também vale a pena, não é?
    - Porém, os recursos de desenvolvimento atuais do x-cmd são limitados. Portanto, pode haver problemas em vários links; se encontrares algum, és bem-vindo a abrir uma [issue](https://github.com/x-cmd/x-cmd/issues) — vamos tratá-la o quanto antes.

## O que o sistema de pacotes do x-cmd não vai fazer

1. O x-cmd/pkg não será compatível com ficheiros de configuração antigos, como o `.nvmrc`:
    - Os recursos de desenvolvimento são limitados.
    - Descobrimos que o asdf já é compatível, então deixamos isso por conta do asdf — o x-cmd oferece o módulo asdf e um método de instalação com um clique para o asdf (o x-cmd resolve automaticamente a dependência de git do asdf).
2. O x-cmd/pkg não se vai tornar um gestor de pacotes do sistema inteiro:
    - Na minha visão, o trabalho mais importante e trabalhoso de uma distribuição de sistema operativo é o sistema de pacotes de software — no fim das contas, o que o utilizador precisa mesmo é do valor do software.
    - Uma distribuição de sistema operativo séria faz muito teste no sistema de pacotes e pode até ponderar a adaptação do hardware.
    - Muitas dessas preocupações estão além da capacidade do x-cmd.
    - Este trabalho não é o valor central do x-cmd — o x-cmd é só um script elf leve e feliz que ajuda o utilizador a injetar o poder dos scripts no ambiente de que precisa.
    - Por isso, desde o início, pensamos em como integrar melhor gestores de pacotes como apt/dnf/apk/brew/asdf/scoop/winget/choco e oferecer algumas interações e empacotamento em módulos, para que o comportamento deles seja o mais consistente possível.
3. O x-cmd/pkg não se vai tornar um gestor de software de desktop:
    - A carga de trabalho é grande demais.
    - Além do gestor de pacotes do sistema, existem também flatpak/snap/appimage.

## Como usamos isto — como programador que trabalha bastante e como utilizador feliz

1. Normalmente uso `x jq`, `x yq`, `x tmux` sem pensar; nunca me preocupo se o software relacionado está instalado ou não.
2. Se quiseres manter um projeto em node, podes usar `x nvm` ou `x asdf`.
3. Para instalar software de uso comum, usa `x install brew` para instalar o brew, ou `x install docker`, ou `x install sdkman`.
4. Em Debian/Ubuntu, se esbarrares com uma cadeia de compilação ou software de nível de sistema, usa `x apt` para encontrar o software correspondente e confirmar a instalação num clique; o mesmo vale para os outros sistemas (sistema RedHat ou sistema Alpine).
5. Usa `x scoop` ou `x asdf` para explorar software novo.

## asdf, scoop e choco de terceiros são boas escolhas

1. O [asdf](/pt-pt/mod/asdf.md) tem uma enorme quantidade de pacotes da comunidade — nós contamos, perto de 900. É uma comunidade vibrante; o pkg do x-cmd adota o modelo de o utilizador submeter pedidos, o x-cmd os rever e escrever o empacotamento e depois o integrar, o que é relativamente conservador e, claro, tem um número menor.
2. O [scoop](/pt-pt/mod/scoop.md) integra diferentes pacotes de software no Windows; mais importante, a maior parte do software do scoop não exige privilégios para instalar e usar.
3. O [choco](/pt-pt/mod/choco.md) é o gestor de pacotes dos sistemas Windows. Também foi o primeiro gestor de software do Windows que eu usei. Tem uma enorme quantidade de pacotes de software.

## Gestores de pacotes no nível do sistema

1. O [apt](/pt-pt/mod/apt.md) é o gestor de pacotes dos sistemas Debian/Ubuntu.
2. O [pacman](/pt-pt/mod/pacman.md) é o gestor de pacotes dos sistemas Alpine.
3. O [dnf](/pt-pt/mod/dnf.md) é o gestor de pacotes dos sistemas Fedora.
4. O [apk](/pt-pt/mod/apk.md) é o gestor de pacotes dos sistemas Alpine.
5. O [brew](/pt-pt/mod/brew.md) é o gestor de pacotes dos sistemas Mac.
6. O [winget](/pt-pt/mod/winget.md) é o gestor de pacotes dos sistemas Windows.
