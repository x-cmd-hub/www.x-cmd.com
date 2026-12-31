---
url: /pt-br/mod/termux/cookbook-1.md
---

# Termux - Construa um ambiente de terminal portátil

O Termux é um aplicativo de terminal que roda em sistemas Android com suporte a um ambiente parecido com o Linux. Por meio dele, os usuários podem usar shell padrão, gerenciadores de pacotes, linguagens de programação (como Python e Node.js), ferramentas de controle de versão (como Git) e ferramentas de conexão remota (como SSH) em dispositivos móveis.

Para desenvolvedores que precisam resolver tarefas a qualquer hora, administradores de sistema e usuários de scripts de automação, o Termux oferece uma plataforma móvel leve e flexível que não exige privilégios de root.

---

## Use o `x termux` para otimizar a experiência no Termux

O `x termux` é um conjunto de comandos aprimorado criado pelo [x-cmd](https://x-cmd.com) especificamente para o ambiente Termux, comprometido com simplificar os processos de operação, melhorar a eficiência de configuração e oferecer uma experiência de terminal mais amigável e acessível para quem está começando.

::: tip
Além disso, o x-cmd oferece uma forma mais concisa de rodar em ambientes Termux usando o m, onde o m é mapeado por padrão para x termux. Esse alias de comando vem da palavra "machine", enfatizando que você está usando uma máquina de terminal programável e controlável remotamente
:::

---

## Visão geral dos recursos aprimorados mais comuns do x termux

### Aprimoramento do gerenciamento de pacotes: processo de instalação simplificado

O comando pkg embutido do Termux pode ajudar rapidamente os usuários a encontrar e instalar programas. O x-cmd oferece um wrapper de mais alto nível sobre essa base:

::::ul
:::li Instalação automática de dependências
Quando você roda um comando que não está instalado, o x-cmd chama o pkg install automaticamente para instalá-lo, sem precisar buscar manualmente o nome do pacote
:::

:::li Estratégia de isolamento de ambiente
Em sistemas de desktop, as ferramentas são instaladas no diretório do usuário, sem poluir o ambiente do sistema
:::

:::li Interface interativa de seleção de pacotes
Usando o comando m pkg, você consegue buscar e selecionar pacotes pelo fzf, melhorando a experiência de uso
:::

:::li Comportamento consistente entre plataformas
Seja no Android, no Linux ou no macOS, o x-cmd mantém uma lógica de chamada consistente, permitindo que você tenha a mesma experiência em diferentes plataformas
:::
::::

- Use o x-cmd para rodar ambientes de linguagem
```bash
x python  # Instalar e rodar o Python automaticamente
x node
```

- Gerenciamento visual de pacotes com fzf: usando o comando m pkg, você pode abrir uma interface interativa no terminal para navegar, buscar, selecionar e instalar pacotes do Termux sem digitar comandos manualmente nem memorizar nomes de pacotes complicados.
```bash
m pkg
```
![pkg_image](/pt-br/image/mod/termux_pkg_image.webp)

---

### Troque rapidamente os mirrors da fonte de programas

Devido às diferenças no ambiente de rede, a fonte oficial de programas do Termux pode ter acesso lento em algumas regiões. Nesse caso, você pode usar o comando `termux-change-repo` para trocar para mirrors chineses como TUNA, USTC ou Alibaba Cloud. Os usuários do x-cmd podem usar direto o m cr para selecionar e aplicar rapidamente as fontes de mirror.
```bash
m cr
```

::: tip
Este comando oferece uma interface interativa para a seleção de mirror e faz backup, atualiza e renova a configuração das fontes automaticamente, sem precisar editar arquivos manualmente
:::

![cr](/pt-br/image/mod/termux_cr.webp)

### Visualizador de informações do sistema (wrapper baseado em `getprop`)

O comando getprop do Android pode ser usado para ver informações do sistema. No entanto, por causa da grande quantidade de dados, ele leva a uma exibição incompleta das informações no celular, o que não é prático para o usuário.

O comando pp fornecido pelo x-cmd embeleza e encapsula o getprop, combinando-o com o fzf para oferecer capacidades de filtragem interativa, facilitando que desenvolvedores, usuários de terminal e scripts de automação consultem rapidamente as propriedades importantes do sistema.

1. Use a visão interativa do fzf para as propriedades do sistema
```bash
m pp
```
![m_pp](/pt-br/image/mod/termux_pp.webp)

2. Exemplos de uso avançado
- Filtre as propriedades por regex (começando com `sms`)
```bash
m pp ^sms
```
- Saída no formato JSON + filtro por regex
```bash
m pp -j ^gsm
```
- Consulte o valor de uma propriedade específica (como a operadora do SIM)
```bash
m pp get gsm.sim.operator.alpha
```

## Resumo: complementos de ferramentas para deixar o Termux mais eficiente e amigável

Com o `x termux`, os usuários do Termux podem ter uma experiência de terminal mais amigável e eficiente por cima dos recursos nativos. Seja simplificando a instalação de dependências ou vendo informações do sistema interativamente, esses aprimoramentos foram pensados para baixar a barreira de entrada e melhorar a eficiência do uso diário.

**Os públicos-alvo incluem:**

- Usuários que precisam configurar rapidamente ambientes de desenvolvimento/remotos
- Pessoas de operações que executam scripts diários e se conectam a servidores em dispositivos móveis
- Usuários iniciantes que querem melhorar a experiência interativa e evitar a configuração manual

O `x termux` não muda a estrutura subjacente do Termux, mas funciona como um complemento funcional, adequado à maioria dos ambientes sem root, ajudando você a usar dispositivos Android como terminais portáteis com mais facilidade.

Para mais uso e suporte, visite [x-cmd.com](https://x-cmd.com).
