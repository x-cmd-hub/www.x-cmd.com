---
url: /pt-pt/mod/termux/cookbook-1.md
---

# Termux - Constrói um ambiente de terminal portátil

O Termux é uma aplicação de terminal que executa em sistemas Android com suporte a um ambiente parecido com o Linux. Por meio dele, os utilizadores podem usar shell predefinido, gestores de pacotes, linguagens de programação (como Python e Node.js), ferramentas de controlo de versão (como Git) e ferramentas de ligação remota (como SSH) em dispositivos móveis.

Para desenvolvedores que precisam de resolver tarefas a qualquer hora, administradores de sistema e utilizadores de scripts de automação, o Termux oferece uma plataforma móvel leve e flexível que não exige privilégios de root.

---

## Usa o `x termux` para otimizar a experiência no Termux

O `x termux` é um conjunto de comandos melhorado criado pelo [x-cmd](https://x-cmd.com) especificamente para o ambiente Termux, comprometido com simplificar os processos de operação, melhorar a eficiência de configuração e oferecer uma experiência de terminal mais amigável e acessível para quem está a começar.

::: tip
Além disso, o x-cmd oferece uma forma mais concisa de executar em ambientes Termux usando o m, onde o m é mapeado por defeito para x termux. Esse alias de comando vem da palavra "machine", enfatizando que tu estás a usar uma máquina de terminal programável e controlável remotamente
:::

---

## Visão geral dos recursos aprimorados mais comuns do x termux

### Melhoramento da gestão de pacotes: processo de instalação simplificado

O comando pkg embebido do Termux pode ajudar rapidamente os utilizadores a encontrar e instalar programas. O x-cmd oferece um wrapper de mais alto nível sobre essa base:

::::ul
:::li Instalação automática de dependências
Quando tu executas um comando que não está instalado, o x-cmd chama o pkg install automaticamente para instalá-lo, sem precisar procurar manualmente o nome do pacote
:::

:::li Estratégia de isolamento de ambiente
Em sistemas de desktop, as ferramentas são instaladas no diretório do utilizador, sem poluir o ambiente do sistema
:::

:::li Interface interativa de seleção de pacotes
Usando o comando m pkg, tu consegues procurar e selecionar pacotes pelo fzf, melhorando a experiência de uso
:::

:::li Comportamento consistente entre plataformas
Seja no Android, no Linux ou no macOS, o x-cmd mantém uma lógica de chamada consistente, permitindo que tu tenhas a mesma experiência em diferentes plataformas
:::
::::

- Usa o x-cmd para executar ambientes de linguagem
```bash
x python  # Instalar e executar o Python automaticamente
x node
```

- Gestão visual de pacotes com fzf: usando o comando m pkg, tu podes abrir uma interface interativa no terminal para navegar, procurar, selecionar e instalar pacotes do Termux sem digitar comandos manualmente nem memorizar nomes de pacotes complicados.
```bash
m pkg
```
![pkg_image](/pt-pt/image/mod/termux_pkg_image.webp)

---

### Troca rapidamente os mirrors da fonte de programas

Devido às diferenças no ambiente de rede, a fonte oficial de programas do Termux pode ter acesso lento em algumas regiões. Nesse caso, tu podes usar o comando `termux-change-repo` para trocar para mirrors chineses como TUNA, USTC ou Alibaba Cloud. Os utilizadores do x-cmd podem usar direto o m cr para selecionar e aplicar rapidamente as fontes de mirror.
```bash
m cr
```

::: tip
Este comando oferece uma interface interativa para a seleção de mirror e faz backup, atualiza e renova a configuração das fontes automaticamente, sem precisar editar ficheiros manualmente
:::

![cr](/pt-pt/image/mod/termux_cr.webp)

### Visualizador de informações do sistema (wrapper baseado em `getprop`)

O comando getprop do Android pode ser usado para ver informações do sistema. No entanto, por causa da grande quantidade de dados, ele leva a uma exibição incompleta das informações no telemóvel, o que não é prático para o utilizador.

O comando pp fornecido pelo x-cmd embeleza e encapsula o getprop, combinando-o com o fzf para oferecer capacidades de filtragem interativa, facilitando que desenvolvedores, utilizadores de terminal e scripts de automação consultem rapidamente as propriedades importantes do sistema.

1. Usa a visão interativa do fzf para as propriedades do sistema
```bash
m pp
```
![m_pp](/pt-pt/image/mod/termux_pp.webp)

2. Exemplos de uso avançado
- Filtra as propriedades por regex (começando com `sms`)
```bash
m pp ^sms
```
- Saída no formato JSON + filtro por regex
```bash
m pp -j ^gsm
```
- Consulta o valor de uma propriedade específica (como a operadora do SIM)
```bash
m pp get gsm.sim.operator.alpha
```

## Resumo: complementos de ferramentas para deixar o Termux mais eficiente e amigável

Com o `x termux`, os utilizadores do Termux podem ter uma experiência de terminal mais amigável e eficiente por cima dos recursos nativos. Seja simplificando a instalação de dependências ou vendo informações do sistema interativamente, esses aprimoramentos foram pensados para baixar a barreira de entrada e melhorar a eficiência do uso diário.

**Os públicos-alvo incluem:**

- utilizadores que precisam de configurar rapidamente ambientes de desenvolvimento/remotos
- Pessoas de operações que executam scripts diários e se conectam a servidores em dispositivos móveis
- utilizadores iniciantes que querem melhorar a experiência interativa e evitar a configuração manual

O `x termux` não muda a estrutura subjacente do Termux, mas funciona como um complemento funcional, adequado à maioria dos ambientes sem root, ajudando-te a usar dispositivos Android como terminais portáteis com mais facilidade.

Para mais uso e suporte, visita [x-cmd.com](https://x-cmd.com).
