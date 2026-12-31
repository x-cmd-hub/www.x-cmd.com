---
url: /pt-br/mod/mac.md
---
# x mac

O módulo Mac é uma coleção de ferramentas úteis projetadas especificamente para usuários do macOS. Seu objetivo é facilitar a automação de tarefas com scripts ou o gerenciamento remoto do Mac.

## Exemplo

Usar impressão digital (touchid) para a verificação do sudo e voltar à verificação por senha em caso de falha

```sh
x mac tidsudo enable
```

Abrir claudecode, negar acesso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Ativar o recurso de alias, se nenhum parâmetro for fornecido o padrão é m, e você pode usar m no lugar de x mac no futuro

```sh
x mac alias enable
```

Exibir informações do sistema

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

Bloqueio de tela da área de trabalho

```sh
x mac lock
```

Entrar no modo de suspensão

```sh
x mac sleep
```

Ignorando os avisos, o computador foi forçado a desligar

```sh
x mac shutdown -y
```

Esvaziar a Lixeira

```sh
x mac trash empty
```

Exibir a lista de discos

```sh
x mac disk ls
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac info](/pt-br/mod/mac/info.md) | Exibir informações do sistema |
| [x mac mem](/pt-br/mod/mac/mem.md) | Exibir o uso de memória do sistema (com base em vm_stat) |
| [x mac battery](/pt-br/mod/mac/battery.md) | Obter informações da bateria |
| [x mac alias](/pt-br/mod/mac/alias.md) | Definir um alias para o comando `x mac` |
| [x mac note](/pt-br/mod/mac/note.md) | Interface de linha de comando para o Apple Notes |
| [x mac re](/pt-br/mod/mac/re.md) | Uma CLI para gerenciar os lembretes do Apple |
| [x mac lock](/pt-br/mod/mac/lock.md) | Bloqueio de tela da área de trabalho |
| [x mac screensave](/pt-br/mod/mac/screensave.md) | Ativar o protetor de tela |
| [x mac sleep](/pt-br/mod/mac/sleep.md) | Entrando no modo de suspensão |
| [x mac restart](/pt-br/mod/mac/restart.md) | Reiniciando o sistema |
| [x mac logout](/pt-br/mod/mac/logout.md) | Sair do usuário atual |
| [x mac shutdown](/pt-br/mod/mac/shutdown.md) | Desligando o sistema |
| [x mac sysctl](/pt-br/mod/mac/sysctl.md) | Acesso interativo rápido aos dados do sysctl |
| [x mac vol](/pt-br/mod/mac/vol.md) | Gerenciar o volume de saída |
| [x mac disk](/pt-br/mod/mac/disk.md) | Gerenciamento de discos |
| [x mac bluetooth](/pt-br/mod/mac/bluetooth.md) | Gerenciamento do Bluetooth |
| [x mac proxy](/pt-br/mod/mac/proxy.md) | Gerenciar as configurações de proxy da rede Wi-Fi. Atalho para 'x mac wifi proxy'. |
| [x mac wifi](/pt-br/mod/mac/wifi.md) | Gerenciamento do Wi-Fi |
| [x mac net](/pt-br/mod/mac/net.md) | Gerenciamento de rede |
| [x mac sshd](/pt-br/mod/mac/sshd.md) | Gerenciar o servidor OpenSSH |
| [x mac fw](/pt-br/mod/mac/fw.md) | Gerenciar o firewall |
| [x mac ntp](/pt-br/mod/mac/ntp.md) | Gerenciar as configurações do Protocolo de Tempo de Rede (NTP) |
| [x mac airdrop](/pt-br/mod/mac/airdrop.md) | Gerenciar o AirDrop |
| [x mac vpn](/pt-br/mod/mac/vpn.md) | Gerenciar conexões VPN |
| [x mac dock](/pt-br/mod/mac/dock.md) | Gerenciar o Dock |
| [x mac wallpaper](/pt-br/mod/mac/wallpaper.md) | Gerenciamento do papel de parede da área de trabalho |
| [x mac launchpad](/pt-br/mod/mac/launchpad.md) | Gerenciamento da interface do Launchpad |
| [x mac appid](/pt-br/mod/mac/appid.md) | Listar todos os aplicativos instalados no diretório /Applications com seus respectivos App ID |
| [x mac trash](/pt-br/mod/mac/trash.md) | Gerenciar a Lixeira |
| [x mac as](/pt-br/mod/mac/as.md) | Gerenciar a Mac App Store |
| [x mac tidsudo](/pt-br/mod/mac/tidsudo.md) | Gerenciar o suporte a TouchID para autenticação do sudo |
| [x mac systemsetup](/pt-br/mod/mac/systemsetup.md) | Ajustes do Sistema |
| [x mac name](/pt-br/mod/mac/name.md) | Gerenciar nomes de dispositivos |
| [x mac lang](/pt-br/mod/mac/lang.md) | Gerenciar configurações de idioma do sistema |
| [x mac sandbox](/pt-br/mod/mac/sandbox.md) | Sandbox, um wrapper para o sandbox-exec do macOS; os usuários agora podem usar `-0|-1|-3|-5|-9` para definir permissões básicas e adicionar/remover permissões. |
