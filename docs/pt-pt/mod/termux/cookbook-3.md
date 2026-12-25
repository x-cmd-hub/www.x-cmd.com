---
url: /pt-pt/mod/termux/cookbook-3.md
---

# Uso eficiente da Termux API

O [Termux:API](https://github.com/termux/termux-api) oferece uma interface para o Termux aceder funcionalidades do sistema Android, permitindo que o utilizador controlo certos recursos de hardware do aparelho pela linha de comandos, como informações da bateria, vibração, SMS e conversão de texto em voz (TTS). No entanto, os comandos nativos são meio fragmentados, o que representa uma barreira de entrada para os utilizadores.

O `x-cmd` encapsula essas funcionalidades, unificando-as no conjunto de comandos `m`. Isso torna as operações relacionadas mais fáceis de invocar e lembrar, melhorando bastante a facilidade de uso, especialmente para quem está a começar.

## Casos de uso

### 📊 `m info`: obter as informações do ambiente do Termux

Este comando exibe detalhes abrangentes, incluindo a versão do Android, a arquitetura da CPU, as permissões da aplicação e as versões dos pacotes, oferecendo uma visão geral de relance. É ideal para diagnóstico, depuração e para fornecer feedback.
```bash
m info
```
![info](/pt-pt/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: fazer o terminal falar

Este comando invoca o mecanismo de fala do sistema para ler em voz alta o conteúdo especificado (requer que o aparelho ofereça suporte a TTS).
```bash
m say "Hello, Termux user"
```
> Isso é adequado para lembretes por voz, assistentes de prompt ou até scripts de automação "falantes". Desde que o sistema ofereça suporte a voz (a maioria dos aparelhos Android já traz isso instalado), ele consegue falar!

### 💬 `m sms`: controlo de SMS pelo terminal

Sem precisar de uma aplicação de terceiros, tu podes ler e enviar mensagens SMS diretamente pela linha de comandos:

```bash
m sms ls                    # Ler as mensagens SMS recentes
m sms send -n <phone> "Hello"   # Enviar uma mensagem SMS
```

Por defeito, ele lê as 100 mensagens SMS mais recentes, apresentando-as com estrutura clara e saída limpa. Isso é adequado para cenários como backups automáticos, monitorização de conteúdo e automação de testes.
![sms](/pt-pt/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: gerir o status da bateria

Vê o status da bateria em tempo real: o `x-cmd` exibe a porcentagem atual da bateria, o estado de carregamento, a condição de saúde, a voltagem e outras informações num formato estruturado.

```bash
m battery
```

Isso aplica-se a cenários de monitorização remota, deteção de bateria fraca e acionamento de scripts. Por exemplo, tu poderias escrever um script para enviar uma notificação ou executar automaticamente um comando quando o nível da bateria cair abaixo de 15%.
![battery](/pt-pt/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: abrir páginas e ficheiros pelo terminal

Para abrir ficheiros locais ou links online:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

Para uma navegação web focada:
```bash
m br baidu.com
```

### 📳 `m vibrate`: controlar a vibração do telemóvel

Este comando faz o telemóvel vibrar por uma duração especificada (em milissegundos), com o padrão de 200ms.
```bash
m vibrate              # Vibra por 200ms por defeito
m vibrate 1000         # Vibra por 1 segundo
m vibrate -f 3000      # Força a vibração por 3 segundos (mesmo no modo silencioso)
```

## Como instalar a Termux:API

Processo de instalação ideal:

1. **Primeiro, instala a aplicação Termux:API.** (A recomendação oficial do Termux é baixá-lo da loja F-Droid, ou pelas [versões do plugin Termux:API](https://github.com/termux/termux-api/releases)).
2. **Em seguida, instala a aplicação principal do Termux.** (A recomendação oficial do Termux é baixá-lo da loja F-Droid, ou pelas [versões do app principal do Termux](https://github.com/termux/termux-app/releases)).
3. Inicia o **Termux:API** e o **Termux App** nessa ordem específica.
4. Dentro do terminal do Termux, instala o `termux-api` usando o `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Observações importantes:**
1. **Gestão de permissões**
   A aplicação Termux vai solicitar as permissões relevantes conforme necessário para as suas funcionalidades. Conceda-as conforme a necessidade.
2. **Requisitos de operação em segundo plano**
   - Tanto o **Termux:API** quanto a aplicação principal do **Termux** precisam de ficar a correr em segundo plano ao mesmo tempo.
   - **Explicação do mecanismo de funcionamento**:
     - A aplicação principal do Termux (Client) interage com o Termux:API (Server) por meio do kit `termux-api`.
     - O Termux:API funciona como servidor, fornecendo suporte a recursos do nível do sistema.
   - **Requisito crucial**: ao usar as funcionalidades do `termux-api`, é essencial garantir que a aplicação Termux:API permaneça ativo.
> 📌 **Dica**: alguns sistemas Android podem impor restrições a serviços em segundo plano.

## Conclusão: invocar com mais eficiência as funcionalidades do Termux e do Android

Embora o Termux já tenha interfaces para aceder aos recursos do sistema Android, o uso delas pode ser um tanto fragmentado. Por meio do encapsulamento no comando `m` fornecido pelo `x-cmd`, os utilizadores podem invocar rapidamente funcionalidades como fala, SMS, status da bateria e vibração, sem precisar memorizar comandos complicados.

Esta ferramenta é bem adequada para desenvolvedores ou utilizadores de terminal que queiram aproveitar o Termux para scripts de automação, monitorização do sistema, notificações de dados e cenários semelhantes, melhorando bastante a usabilidade prática e a eficiência operacional.
