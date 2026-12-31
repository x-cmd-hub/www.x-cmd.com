---
url: /pt-br/mod/termux/cookbook-3.md
---

# Uso eficiente da Termux API

O [Termux:API](https://github.com/termux/termux-api) oferece uma interface para o Termux acessar funcionalidades do sistema Android, permitindo que o usuário controle certos recursos de hardware do aparelho pela linha de comando, como informações da bateria, vibração, SMS e conversão de texto em voz (TTS). No entanto, os comandos nativos são meio fragmentados, o que representa uma barreira de entrada para os usuários.

O `x-cmd` encapsula essas funcionalidades, unificando-as no conjunto de comandos `m`. Isso torna as operações relacionadas mais fáceis de invocar e lembrar, melhorando bastante a facilidade de uso, especialmente para quem está começando.

## Casos de uso

### 📊 `m info`: obtendo as informações do ambiente do Termux

Este comando exibe detalhes abrangentes, incluindo a versão do Android, a arquitetura da CPU, as permissões do aplicativo e as versões dos pacotes, oferecendo uma visão geral de relance. É ideal para diagnóstico, depuração e para fornecer feedback.
```bash
m info
```
![info](/pt-br/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: fazendo o terminal falar

Este comando invoca o mecanismo de fala do sistema para ler em voz alta o conteúdo especificado (requer que o aparelho ofereça suporte a TTS).
```bash
m say "Hello, Termux user"
```
> Isso é adequado para lembretes por voz, assistentes de prompt ou até scripts de automação "falantes". Desde que o sistema ofereça suporte a voz (a maioria dos aparelhos Android já traz isso instalado), ele consegue falar!

### 💬 `m sms`: controle de SMS pelo terminal

Sem precisar de um aplicativo de terceiros, você pode ler e enviar mensagens SMS diretamente pela linha de comando:

```bash
m sms ls                    # Ler as mensagens SMS recentes
m sms send -n <phone> "Hello"   # Enviar uma mensagem SMS
```

Por padrão, ele lê as 100 mensagens SMS mais recentes, apresentando-as com estrutura clara e saída limpa. Isso é adequado para cenários como backups automáticos, monitoramento de conteúdo e automação de testes.
![sms](/pt-br/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: gerenciando o status da bateria

Veja o status da bateria em tempo real: o `x-cmd` exibe a porcentagem atual da bateria, o estado de carregamento, a condição de saúde, a voltagem e outras informações em um formato estruturado.

```bash
m battery
```

Isso se aplica a cenários de monitoramento remoto, detecção de bateria fraca e acionamento de scripts. Por exemplo, você poderia escrever um script para enviar uma notificação ou executar automaticamente um comando quando o nível da bateria cair abaixo de 15%.
![battery](/pt-br/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: abrindo páginas e arquivos pelo terminal

Para abrir arquivos locais ou links online:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

Para uma navegação web focada:
```bash
m br baidu.com
```

### 📳 `m vibrate`: controlando a vibração do celular

Este comando faz o celular vibrar por uma duração especificada (em milissegundos), com o padrão de 200ms.
```bash
m vibrate              # Vibra por 200ms por padrão
m vibrate 1000         # Vibra por 1 segundo
m vibrate -f 3000      # Força a vibração por 3 segundos (mesmo no modo silencioso)
```

## Como instalar a Termux:API

Processo de instalação ideal:

1. **Primeiro, instale o aplicativo Termux:API.** (A recomendação oficial do Termux é baixá-lo da loja F-Droid, ou pelas [versões do plugin Termux:API](https://github.com/termux/termux-api/releases)).
2. **Em seguida, instale o aplicativo principal do Termux.** (A recomendação oficial do Termux é baixá-lo da loja F-Droid, ou pelas [versões do app principal do Termux](https://github.com/termux/termux-app/releases)).
3. Inicie o **Termux:API** e o **Termux App** nessa ordem específica.
4. Dentro do terminal do Termux, instale o `termux-api` usando o `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Observações importantes:**
1. **Gerenciamento de permissões**
   O aplicativo Termux vai solicitar as permissões relevantes conforme necessário para as suas funcionalidades. Conceda-as conforme a necessidade.
2. **Requisitos de operação em segundo plano**
   - Tanto o **Termux:API** quanto o aplicativo principal do **Termux** precisam ficar rodando em segundo plano ao mesmo tempo.
   - **Explicação do mecanismo de funcionamento**:
     - O aplicativo principal do Termux (Client) interage com o Termux:API (Server) por meio do kit `termux-api`.
     - O Termux:API funciona como servidor, fornecendo suporte a recursos do nível do sistema.
   - **Requisito crucial**: ao usar as funcionalidades do `termux-api`, é essencial garantir que o aplicativo Termux:API permaneça ativo.
> 📌 **Dica**: alguns sistemas Android podem impor restrições a serviços em segundo plano.

## Conclusão: invocando com mais eficiência as funcionalidades do Termux e do Android

Embora o Termux já tenha interfaces para acessar os recursos do sistema Android, o uso delas pode ser um tanto fragmentado. Por meio do encapsulamento no comando `m` fornecido pelo `x-cmd`, os usuários podem invocar rapidamente funcionalidades como fala, SMS, status da bateria e vibração, sem precisar memorizar comandos complicados.

Esta ferramenta é bem adequada para desenvolvedores ou usuários de terminal que queiram aproveitar o Termux para scripts de automação, monitoramento do sistema, notificações de dados e cenários semelhantes, melhorando bastante a usabilidade prática e a eficiência operacional.
