---
url: /pt-pt/mod/termux/cookbook-2.md
---

# Construir um ambiente de desenvolvimento Linux portátil com o Termux
## Termux + PRoot: a correr um subsistema Linux em dispositivos móveis
Com o apoio do Termux e da ferramenta `proot-distro`, os utilizadores podem executar várias distribuições Linux principais (como Ubuntu, Debian, Alpine etc.) em sistemas Android. Isso oferece um ambiente Linux relativamente completo, sem exigir privilégios de root. Por meio da tecnologia PRoot, que simula `chroot`, essas distribuições operam dentro do espaço do utilizador, oferecendo um certo grau de isolamento e portabilidade.

Para reduzir a complexidade operacional, o `x-cmd` encapsula os processos de instalação, inicialização e gestão. Isso permite que os utilizadores implantem subsistemas Linux rapidamente, usando comandos mais simples.

---
## O que é o proot-distro?

O `proot-distro` é a ferramenta de gestão de subsistemas Linux recomendada para o Termux. Ela usa principalmente a tecnologia **PRoot** para criar um ambiente de contentor Linux em modo de utilizador, adequada para dispositivos sem acesso root.

### Recursos:
- **Suporte a múltiplas distribuições**: incluindo Ubuntu, Debian, Fedora, Alpine e outras.
- **Isolamento do sistema de ficheiros**: cada distribuição possui o seu próprio diretório raiz independente.
- **Operação em espaço de utilizador**: não afeta o próprio sistema Android e não exige modificação das partições do sistema.
- **Facilidade de gestão**: todos os dados das distribuições ficam no diretório do utilizador do Termux, permitindo migração e limpeza flexíveis.

### O x-cmd aprimora a experiência do utilizador do proot-distro
O `x-cmd` oferece comandos encapsulados como `m pd` (para gestão de distribuições) e `m prun` (para execução de distribuições), ajudando os utilizadores a interagir com subsistemas Linux de forma mais intuitiva.

- Instalação ou remoção de distribuições num clique.
- Configuração automática de fontes de mirror chineses (quando aplicável).
- Estrutura de comandos simplificada e experiência de comandos unificada.

> No Termux, o `x-cmd` por defeito fornece o comando `m` como alias para `x termux`, facilitando a chamada rápida. Todos os exemplos de comando a seguir usam o prefixo `m`.

**Exemplo: instalando e a correr o Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Instala e inicia o subsistema Ubuntu
```
**Iniciar outros ambientes Linux**
```bash
m alp   # Inicia o Alpine
m fed   # Inicia o Fedora
```

## Explicação dos comandos principais: a série `m pd`

O `m pd` é a abreviação de `x termux pd`, servindo como ponto de entrada de gestão do proot-distro. Ele tem suporte a funcionalidades como ver, instalar e remover distribuições:
1. Ver a lista de distribuições Linux compatíveis.
```bash
m pd ls
```
2. Instalar o subsistema Debian.
```bash
m pd install debian
```
3. Remover o subsistema Ubuntu (ou seja, limpar o rootfs descarregado e a configuração do ambiente).
```bash
m pd remove ubuntu
```
> Tu podes pensar nisso como um "gestor de pacotes", mas em vez de pacotes individuais, ele gere distribuições inteiras.

---
## Aceleração de mirror do proot-distro para a região da China

Como alguns mirrors do proot-distro ficam alojados em plataformas no exterior, como o GitHub, o acesso dentro da China pode ser lento. Para resolver isso, o x-cmd implementou os seguintes esforços:
```bash
# Usa o subcomando `cnpatch` para acelerar a velocidade de download na região da China
m pd cnpatch
```
1. **alojamento de mirror**: o x-cmd aloja um mirror do `proot-distro` no Codeberg.
2. **Downloads otimizados**: como o proot-distro não oferece um mecanismo embebido para trocar as fontes, o x-cmd copia e modifica o script do proot-distro em tempo de execução. Isso permite downloads a partir do **Codeberg** e, ao mesmo tempo, usa o `aria2` para garantir downloads retomáveis e manter a qualidade do download.

---
## Acesso a ficheiros: como partilhar dados?
O `proot-distro` monta automaticamente os seguintes diretórios por defeito:
* `~/storage`: o armazenamento externo do Android autorizado pelo Termux (por exemplo, Downloads, Pictures, DCIM etc.)
* `~`: o teu diretório home do Termux

Isso permite manipular diretamente os ficheiros do telemóvel de dentro da distribuição. Por exemplo:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
Dessa forma, tu podes editar ficheiros descarregados no telemóvel de dentro do Ubuntu, ou até usar o `python` para processar fotos, o `ffmpeg` para transcodificar vídeos ou o `awk` para processar logs.

## Resumo: um conjunto de ferramentas prático para estender as capacidades do Termux
Combinando o Termux com os comandos encapsulados fornecidos pelo x-cmd, os utilizadores podem implantar e executar rapidamente múltiplos subsistemas Linux em dispositivos Android. Essa configuração é adequada a cenários de desenvolvimento móvel, operações remotas, aprendizagem e testes. Todo o processo não depende de privilégios de root, e o fluxo de configuração é simplificado, o que a torna ideal para quem precisa de um ambiente de terminal funcional.
