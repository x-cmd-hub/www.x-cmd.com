---
url: /pt-pt/mod/termux.md
---
# x termux

Utilitário completo do Termux para Android. Recursos incluídos:
- Gestão de pacotes (wrapper do pkg)
- Visualizador de propriedades do sistema (wrapper do getprop)
- Integração com o Termux:API (sms, bateria, volume etc.)
- Gestão de distribuições com PRoot (executar distribuições Linux sem root)



Observação: os recursos do Termux:API exigem a instalação da aplicação Termux:API e do pacote termux-api.


::: tip Atalhos:
- m = x termux (alias predefinido)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Exemplos

No ambiente termux, o x-cmd usa m como abreviatura de x termux por defeito; m é a primeira letra da palavra machine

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

Faz o dispositivo vibrar por uma duração especificada em milissegundos (por defeito 200 ms).

```sh
x termux vibrate <number>
```

No ambiente termux, o x-cmd usa m como abreviatura de x termux por defeito; m é a primeira letra da palavra machine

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

Faz o dispositivo vibrar por uma duração especificada em milissegundos (por defeito 200 ms).

```sh
x termux vibrate <number>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x termux pkg](/pt-pt/mod/termux/pkg.md) | Uma versão melhorada do comando pkg do Termux. |
| [x termux info](/pt-pt/mod/termux/info.md) | Mostra informações relacionadas com o Termux, formatadas com base na saída do comando termux-info. |
| [x termux prop](/pt-pt/mod/termux/prop.md) | Mostra informações detalhadas das propriedades de sistema do Termux (quase mil itens), formatadas com base na saída do comando getprop. |
| [x termux vibrate](/pt-pt/mod/termux/vibrate.md) | Faz o dispositivo vibrar por uma duração especificada em milissegundos (por defeito 200 ms). |
| [x termux change-repo](/pt-pt/mod/termux/change-repo.md) | Altera o espelho da fonte de software do Termux para acelerar as transferências de pacotes ou resolver problemas de ligação. |
| [x termux say](/pt-pt/mod/termux/say.md) | Chama o mecanismo de síntese de voz do sistema para ler o texto especificado. |
| [x termux battery](/pt-pt/mod/termux/battery.md) | Ver o estado da bateria |
| [x termux sms](/pt-pt/mod/termux/sms.md) | Gestão de SMS no telemóvel. |
| [x termux vol](/pt-pt/mod/termux/vol.md) | Obtém ou define o nível de volume do dispositivo Android (como volume de mídia, de chamada etc.). |
| [x termux open](/pt-pt/mod/termux/open.md) | Abre ficheiros ou ligações de rede. Repara que só é possível abrir o gestor de ficheiros ou o navegador e mostrar os recursos correspondentes quando o estiveres a usar no Termux. |
| [x termux browse](/pt-pt/mod/termux/browse.md) | Abre ligações de rede; repara que só é possível abrir o navegador e ir para a página quando o estiveres a usar no Termux. |
| [x termux prepare](/pt-pt/mod/termux/prepare.md) | Instala os pacotes necessários para um melhor funcionamento do x-cmd no Termux |
| [x termux proot](/pt-pt/mod/termux/proot.md) | Implementação de `chroot` em espaço de utilizador, permitindo que utilizadores sem privilégios executem distribuições Linux ou sistemas de ficheiros isolados no Termux. |
| [x termux proot-distro](/pt-pt/mod/termux/proot-distro.md) | Um gestor de distribuições Linux baseado em PRoot para o Termux, permitindo instalar e iniciar facilmente distribuições como Ubuntu e Debian. |
| [x termux alpine](/pt-pt/mod/termux/alpine.md) | Distribuição Alpine Linux, atalho para 'x termux alp' |
| [x termux archlinux](/pt-pt/mod/termux/archlinux.md) | Distribuição Arch Linux, atalho para 'x termux arch' |
| [x termux debian](/pt-pt/mod/termux/debian.md) | Distribuição Debian Linux, atalho para 'x termux deb' |
| [x termux fedora](/pt-pt/mod/termux/fedora.md) | Distribuição Fedora Linux, atalho para 'x termux fed' |
| [x termux ubuntu](/pt-pt/mod/termux/ubuntu.md) | Distribuição Ubuntu Linux, atalho para 'x termux ubu' |
| [x termux suse](/pt-pt/mod/termux/suse.md) | Distribuição SUSE Linux, atalho para 'x termux suse' |
| [x termux prun](/pt-pt/mod/termux/prun.md) | Executa um comando dentro da distribuição especificada, equivalente a `x termux pd run`. |
