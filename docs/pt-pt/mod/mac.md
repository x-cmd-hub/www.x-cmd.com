---
url: /pt-pt/mod/mac.md
---
# x mac

O módulo Mac é uma coleção de ferramentas úteis concebidas especificamente para utilizadores do macOS. O seu objetivo é facilitar a automatização de tarefas com scripts ou a gestão remota do Mac.

## Exemplos

Usar a impressão digital (touchid) para a verificação do sudo e voltar à verificação por palavra-passe em caso de falha

```sh
x mac tidsudo enable
```

Abrir claudecode, negar acesso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Ativar a funcionalidade de alias; se não for fornecido nenhum parâmetro, a predefinição é m, e podes usar m em vez de x mac no futuro

```sh
x mac alias enable
```

Apresentar informações do sistema

```sh
x mac info
```

Obter informações da bateria

```sh
x mac b
```

Ajustar o volume de saída para 24%

```sh
x mac vol set 24
```

Testar a qualidade da rede

```sh
x mac net test
```

Bloqueio de ecrã do ambiente de trabalho

```sh
x mac lock
```

Entrar no modo de suspensão

```sh
x mac sleep
```

Ignorando os avisos, o computador foi forçado a encerrar

```sh
x mac shutdown -y
```

Esvaziar o Lixo

```sh
x mac trash empty
```

Exibir a lista de discos

```sh
x mac disk ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac info](/pt-pt/mod/mac/info.md) | Apresentar informações do sistema |
| [x mac mem](/pt-pt/mod/mac/mem.md) | Apresentar a utilização de memória do sistema (com base em vm_stat) |
| [x mac battery](/pt-pt/mod/mac/battery.md) | Obter informações da bateria |
| [x mac alias](/pt-pt/mod/mac/alias.md) | Definir um alias para o comando `x mac` |
| [x mac note](/pt-pt/mod/mac/note.md) | Interface de linha de comandos para o Apple Notes |
| [x mac re](/pt-pt/mod/mac/re.md) | Uma CLI para gerir os lembretes da Apple |
| [x mac lock](/pt-pt/mod/mac/lock.md) | Bloqueio de ecrã do ambiente de trabalho |
| [x mac screensave](/pt-pt/mod/mac/screensave.md) | Ativar a proteção de ecrã |
| [x mac sleep](/pt-pt/mod/mac/sleep.md) | A entrar no modo de suspensão |
| [x mac restart](/pt-pt/mod/mac/restart.md) | A reiniciar o sistema |
| [x mac logout](/pt-pt/mod/mac/logout.md) | Terminar a sessão do utilizador atual |
| [x mac shutdown](/pt-pt/mod/mac/shutdown.md) | A encerrar o sistema |
| [x mac sysctl](/pt-pt/mod/mac/sysctl.md) | Acesso interativo rápido aos dados do sysctl |
| [x mac vol](/pt-pt/mod/mac/vol.md) | Gerir o volume de saída |
| [x mac disk](/pt-pt/mod/mac/disk.md) | Gestão de discos |
| [x mac bluetooth](/pt-pt/mod/mac/bluetooth.md) | Gestão do Bluetooth |
| [x mac proxy](/pt-pt/mod/mac/proxy.md) | Gerir as definições de proxy da rede Wi-Fi. Atalho para 'x mac wifi proxy'. |
| [x mac wifi](/pt-pt/mod/mac/wifi.md) | Gestão do Wi-Fi |
| [x mac net](/pt-pt/mod/mac/net.md) | Gestão de rede |
| [x mac sshd](/pt-pt/mod/mac/sshd.md) | Gerir o servidor OpenSSH |
| [x mac fw](/pt-pt/mod/mac/fw.md) | Gerir a firewall |
| [x mac ntp](/pt-pt/mod/mac/ntp.md) | Gerir as definições do Protocolo de Tempo de Rede (NTP) |
| [x mac airdrop](/pt-pt/mod/mac/airdrop.md) | Gerir o AirDrop |
| [x mac vpn](/pt-pt/mod/mac/vpn.md) | Gerir ligações VPN |
| [x mac dock](/pt-pt/mod/mac/dock.md) | Gerir a Dock |
| [x mac wallpaper](/pt-pt/mod/mac/wallpaper.md) | Gestão do papel de parede do ambiente de trabalho |
| [x mac launchpad](/pt-pt/mod/mac/launchpad.md) | Gestão da interface do Launchpad |
| [x mac appid](/pt-pt/mod/mac/appid.md) | Listar todas as aplicações instaladas no diretório /Applications com os respetivos App ID |
| [x mac trash](/pt-pt/mod/mac/trash.md) | Gerir o Lixo |
| [x mac as](/pt-pt/mod/mac/as.md) | Gerir a Mac App Store |
| [x mac tidsudo](/pt-pt/mod/mac/tidsudo.md) | Gerir o suporte a TouchID para autenticação do sudo |
| [x mac systemsetup](/pt-pt/mod/mac/systemsetup.md) | Definições do Sistema |
| [x mac name](/pt-pt/mod/mac/name.md) | Gerir nomes de dispositivos |
| [x mac lang](/pt-pt/mod/mac/lang.md) | Gerir definições de idioma do sistema |
| [x mac sandbox](/pt-pt/mod/mac/sandbox.md) | Sandbox, um wrapper para o sandbox-exec do macOS; os utilizadores já podem usar `-0|-1|-3|-5|-9` para definir permissões básicas e adicionar/remover permissões. |
