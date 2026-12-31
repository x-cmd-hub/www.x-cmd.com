---
url: /pt-br/mod/termux.md
---
# x termux

Utilitário completo do Termux para Android. Recursos incluídos:
- Gerenciamento de pacotes (wrapper do pkg)
- Visualizador de propriedades do sistema (wrapper do getprop)
- Integração com o Termux:API (sms, bateria, volume etc.)
- Gerenciamento de distribuições com PRoot (executar distribuições Linux sem root)



Observação: os recursos do Termux:API exigem a instalação do aplicativo Termux:API e do pacote termux-api.


::: tip Atalhos:
- m = x termux (alias padrão)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Exemplo

No ambiente termux, o x-cmd usa m como abreviatura de x termux por padrão; m é a primeira letra da palavra machine

```sh
m
```

Instalar a distribuição Ubuntu

```sh
x termux pd install ubuntu
```

Executar bash na distribuição Ubuntu

```sh
x termux prun ubuntu bash
```

Ler e listar o conteúdo das mensagens SMS

```sh
x termux sms ls
```

Enviar uma mensagem de texto

```sh
x termux sms send -n <telephone number> <content>
```

Ler em voz alta o texto digitado

```sh
x termux say <read content>
```

Faz o dispositivo vibrar por uma duração especificada em milissegundos (padrão 200 ms).

```sh
x termux vibrate <number>
```

No ambiente termux, o x-cmd usa m como abreviatura de x termux por padrão; m é a primeira letra da palavra machine

```sh
m
```

Instalar a distribuição Ubuntu

```sh
x termux pd install ubuntu
```

Executar bash na distribuição Ubuntu

```sh
x termux prun ubuntu bash
```

Ler e listar o conteúdo das mensagens SMS

```sh
x termux sms ls
```

Enviar uma mensagem de texto

```sh
x termux sms send -n <telephone number> <content>
```

Ler em voz alta o texto digitado

```sh
x termux say <read content>
```

Faz o dispositivo vibrar por uma duração especificada em milissegundos (padrão 200 ms).

```sh
x termux vibrate <number>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x termux pkg](/pt-br/mod/termux/pkg.md) | Uma versão aprimorada do comando pkg do Termux. |
| [x termux info](/pt-br/mod/termux/info.md) | Exibe informações relacionadas ao Termux, formatadas com base na saída do comando termux-info. |
| [x termux prop](/pt-br/mod/termux/prop.md) | Exibe informações detalhadas das propriedades de sistema do Termux (quase mil itens), formatadas com base na saída do comando getprop. |
| [x termux vibrate](/pt-br/mod/termux/vibrate.md) | Faz o dispositivo vibrar por uma duração especificada em milissegundos (padrão 200 ms). |
| [x termux change-repo](/pt-br/mod/termux/change-repo.md) | Altera o espelho da fonte de software do Termux para acelerar os downloads de pacotes ou resolver problemas de conexão. |
| [x termux say](/pt-br/mod/termux/say.md) | Chama o mecanismo de síntese de voz do sistema para ler o texto especificado. |
| [x termux battery](/pt-br/mod/termux/battery.md) | Ver o estado da bateria |
| [x termux sms](/pt-br/mod/termux/sms.md) | Gerenciamento de SMS no celular. |
| [x termux vol](/pt-br/mod/termux/vol.md) | Obtém ou define o nível de volume do dispositivo Android (como volume de mídia, de chamada etc.). |
| [x termux open](/pt-br/mod/termux/open.md) | Abre arquivos ou links de rede. Observe que só é possível abrir o gerenciador de arquivos ou o navegador e exibir os recursos correspondentes quando você o estiver usando no Termux. |
| [x termux browse](/pt-br/mod/termux/browse.md) | Abre links de rede; observe que só é possível abrir o navegador e ir para a página quando você o estiver usando no Termux. |
| [x termux prepare](/pt-br/mod/termux/prepare.md) | Instala os pacotes necessários para um melhor funcionamento do x-cmd no Termux |
| [x termux proot](/pt-br/mod/termux/proot.md) | Implementação de `chroot` em espaço de usuário, permitindo que usuários sem privilégios executem distribuições Linux ou sistemas de arquivos isolados no Termux. |
| [x termux proot-distro](/pt-br/mod/termux/proot-distro.md) | Um gerenciador de distribuições Linux baseado em PRoot para o Termux, permitindo instalar e iniciar facilmente distribuições como Ubuntu e Debian. |
| [x termux alpine](/pt-br/mod/termux/alpine.md) | Distribuição Alpine Linux, atalho para 'x termux alp' |
| [x termux archlinux](/pt-br/mod/termux/archlinux.md) | Distribuição Arch Linux, atalho para 'x termux arch' |
| [x termux debian](/pt-br/mod/termux/debian.md) | Distribuição Debian Linux, atalho para 'x termux deb' |
| [x termux fedora](/pt-br/mod/termux/fedora.md) | Distribuição Fedora Linux, atalho para 'x termux fed' |
| [x termux ubuntu](/pt-br/mod/termux/ubuntu.md) | Distribuição Ubuntu Linux, atalho para 'x termux ubu' |
| [x termux suse](/pt-br/mod/termux/suse.md) | Distribuição SUSE Linux, atalho para 'x termux suse' |
| [x termux prun](/pt-br/mod/termux/prun.md) | Executa um comando dentro da distribuição especificada, equivalente a `x termux pd run`. |
