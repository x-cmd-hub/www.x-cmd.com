---
url: /pt-br/mod/bwh.md
---
# x bwh

Gerencie seus servidores VPS BandwagonHost pela linha de comando.
## Introdução



O módulo bwh é um módulo de CLI para o BandwagonHost, encapsulado com Shell e AWK pela equipe do x-cmd com base na API do BandwagonHost, com o objetivo de gerenciar servidores VPS na plataforma BandwagonHost de forma leve e eficiente.



## Principais recursos


- Como um dos módulos do x-cmd, o módulo bwh oferece funcionalidade completa out-of-the-box e um autocomplete de linha de comando amigável.
- O módulo bwh segue a filosofia de design da CLI do x-cmd no desenho dos comandos, mantendo assim a consistência com as outras CLIs do x-cmd.
- Usando o sistema de TUI do x-cmd, ele oferece uma interface de interação de linha de comando consistente e amigável.
- O módulo filtra e integra as informações retornadas, convertendo-as em uma apresentação mais legível para melhorar a experiência do usuário.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh current](/pt-br/mod/bwh/current.md) | Exibir ou modificar a configuração atual da VPS. |
| [x bwh --cfg](/pt-br/mod/bwh/--cfg.md) | Gerencie o arquivo de configuração. |
| [x bwh sshkey](/pt-br/mod/bwh/sshkey.md) | Gerencie as chaves SSH da sua VPS. |
| [x bwh iso](/pt-br/mod/bwh/iso.md) | Gerencie as imagens ISO da sua VPS. |
| [x bwh privateip](/pt-br/mod/bwh/privateip.md) | Gerencie os endereços IP privados da sua VPS. |
| [x bwh info](/pt-br/mod/bwh/info.md) | Exibir informações detalhadas sobre sua VPS. |
| [x bwh start](/pt-br/mod/bwh/start.md) | Inicia a VPS. |
| [x bwh stop](/pt-br/mod/bwh/stop.md) | Para a VPS. |
| [x bwh restart](/pt-br/mod/bwh/restart.md) | Reinicia a VPS. |
| [x bwh kill](/pt-br/mod/bwh/kill.md) | Força a parada de uma VPS que não está respondendo.  Use com cuidado! |
| [x bwh unsuspend](/pt-br/mod/bwh/unsuspend.md) | Reativa uma VPS suspensa por violação de política. Requer o `record_id`. |
| [x bwh clonefromexternalserver](/pt-br/mod/bwh/clonefromexternalserver.md) | Clone um servidor a partir de uma origem externa. |
| [x bwh sethostname](/pt-br/mod/bwh/sethostname.md) | Define um novo nome de host para a sua VPS. |
| [x bwh setptr](/pt-br/mod/bwh/setptr.md) | Define um novo registro PTR (DNS reverso) para o endereço IP da sua VPS. |
| [x bwh resetrootpassword](/pt-br/mod/bwh/resetrootpassword.md) | Gera e define uma nova senha de root para a sua VPS. |
| [x bwh reinstall](/pt-br/mod/bwh/reinstall.md) | Reinstala o sistema operacional na sua VPS. |
| [x bwh sh](/pt-br/mod/bwh/sh.md) | Execute comandos ou scripts de shell na sua VPS. |
| [x bwh snapshot](/pt-br/mod/bwh/snapshot.md) | Gerencie os snapshots da sua VPS. |
| [x bwh backup](/pt-br/mod/bwh/backup.md) | Gerencie os backups da sua VPS. |
| [x bwh migrate](/pt-br/mod/bwh/migrate.md) | Migre sua VPS para um local diferente. |
| [x bwh policyviolation](/pt-br/mod/bwh/policyviolation.md) | Gerencie as violações de política. |
