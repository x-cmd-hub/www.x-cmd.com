---
url: /pt-pt/mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - Comando yum melhorado

O `yum` é um gestor de pacotes amplamente usado em distribuições Linux como CentOS, Fedora e RHEL. O módulo `yum` do `x-cmd` aprimora o comando `yum` nativo com uma interface interativa mais amigável, troca de fonte de mirror, configuração de proxy e outros recursos que tornam a gestão de pacotes mais conveniente e eficiente. Sejas tu um iniciante no Linux ou um administrador de sistema experiente, o `x yum` ajuda-te a fazer mais com menos esforço.

## Principais recursos

::::ul
:::li Instalação interativa de pacotes (x yum)
Diz adeus à digitação tediosa de comandos! O x yum oferece uma lista interativa intuitiva, onde tu podes navegar e procurar pacotes disponíveis com facilidade. Depois de selecionar um pacote, tu podes escolher instalar (install), reinstalar (reinstall), ver informações (info) ou navegar pelo repositório de software. Essa abordagem interativa reduz muito a curva de aprendizagem para quem está a começar, ao mesmo tempo em que melhora a eficiência para utilizadores avançados
:::

:::li Troca rápida de fonte de mirror (x yum mirror)
O x yum mirror deixa-te trocar facilmente para fontes de mirror chineses (como Alibaba Cloud, USTC, Universidade Tsinghua etc.), melhorando significativamente a velocidade de download dos pacotes
- `x yum mirror ls`: lista todas as fontes de mirror disponíveis, mostrando claramente os seus nomes, URLs e códigos
- `x yum mirror current`: vê a fonte de mirror em uso para entender a configuração atual
- `x yum mirror set <mirror-code>`: troca para a fonte de mirror especificada (ex.: x yum mirror set ali)
- `x yum mirror unset`: restaura a fonte oficial padrão, garantindo que tu possas voltar às configurações originais quando precisar
:::

:::li Configuração flexível de proxy (x yum proxy)
O x yum proxy ajuda-te a gerir com facilidade as configurações de proxy do yum, seja numa intranet corporativa ou quando precisa de aceder recursos externos por meio de um proxy
- `x yum proxy use <proxy-address>`: define o proxy global para encaminhar todas as operações do yum pelo proxy especificado
- x yum proxy unuse: remove a configuração do proxy global e restaura a ligação direta
- `x yum proxy try <proxy-address>`: define um proxy temporário válido apenas para a sessão de shell atual, conveniente para testes ou necessidades pontuais
- `x yum proxy untry`: cancela o proxy temporário e volta à configuração de rede anterior
- `x yum proxy run <command>`: executa os comandos especificados no ambiente de proxy, garantindo que sejam executados corretamente por meio dele
:::

:::li Integração perfeita com os comandos nativos do yum
O x yum é totalmente compatível com todos os comandos e opções nativos do yum, então tu não precisas mudar os teus hábitos atuais. Para os comandos que exigem privilégios de root (como install, remove etc.), o x yum usa o sudo automaticamente — tu só precisas digitar a tua palavra-passe, sem trocar de utilizador nem adicionar o prefixo sudo
:::
::::

## Instalação e configuração

Para usar o módulo yum do x-cmd, tu precisas instalar o x-cmd primeiro. Consulta a documentação oficial do x-cmd para as instruções de instalação. Depois de instalado, o x yum já está pronto para uso, sem configuração adicional.

## Exemplos de uso detalhados

1. **Instalação interativa de pacotes**:

    ```bash
    x yum
    ```

    Isso abre uma lista interativa. Tu podes usar as setas do teclado para navegar, digitar palavras-chave para procurar e pressionar Enter para selecionar pacotes. Depois tu podes escolher instalar, reinstalar, ver informações e muito mais.

2. **Trocar para o mirror da Alibaba Cloud**:

    ```bash
    x yum mirror set ali
    ```

    Isso troca a tua fonte de mirror do yum para a Alibaba Cloud, acelerando o download dos pacotes.

3. **Ver a fonte de mirror atual**:

    ```bash
    x yum mirror current
    ```
    Vê a configuração da fonte de mirror atualmente usada pelo yum.

4. **Definir o proxy global**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    Encaminha todo o tráfego do yum pelo proxy http://127.0.0.1:8234.

5. **Instalar o pacote curl**:

    ```bash
    x yum install curl
    ```

    Isso tem o mesmo efeito que o `sudo yum install curl` nativo, mas é mais conciso.

6. **Ver as informações de ajuda do yum**:

    ```bash
    x yum --help
    ```
    ou
    ```bash
    x yum -h
    ```

## Perguntas frequentes

::::ul
:::li Por que alguns comandos pedem a palavra-passe?
Porque certas operações do yum (como instalar ou remover pacotes) exigem privilégios de root. O x yum usa o sudo internamente para executar esses comandos, então tu precisas digitar a tua palavra-passe
:::

:::li Quais distribuições o x yum mirror suporta?
Atualmente, o x yum mirror tem suporte a principalmente CentOS, Fedora e RHEL. Mais distribuições estão planeadas para suporte futuro
:::

:::li Como atualizo o x-cmd e o módulo yum?
O x-cmd normalmente oferece o próprio mecanismo de atualização. Consulta a documentação do x-cmd para as instruções de atualização
:::
::::

## Resumo

O módulo yum do x-cmd aprimora bastante a usabilidade e a conveniência do yum, oferecendo uma interface interativa, troca de fonte de mirror, configuração de proxy e outros recursos. Sejas tu um iniciante no Linux ou um administrador de sistema experiente, o x yum deixa o teu trabalho de gestão de pacotes mais fácil e eficiente. Este guia deve ajudar-te a começar rápido com o x yum e aproveitar uma experiência de linha de comandos melhor!
