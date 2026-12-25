---
url: /pt-pt/mod/bwh.md
---
# x bwh

Gere os teus servidores VPS BandwagonHost a partir da linha de comandos.
## Introdução



O módulo bwh é um módulo de CLI para o BandwagonHost, encapsulado com Shell e AWK pela equipa do x-cmd com base na API do BandwagonHost, para gerir servidores VPS na plataforma BandwagonHost de forma leve e eficiente.



## Principais recursos


- Como um dos módulos do x-cmd, o módulo bwh oferece funcionalidade completa out-of-the-box e um autocomplete de linha de comandos amigável.
- O módulo bwh segue a filosofia de design da CLI do x-cmd no desenho dos comandos, mantendo assim a consistência com as outras CLIs do x-cmd.
- Usando o sistema de TUI do x-cmd, ele oferece uma interface de interação de linha de comandos consistente e amigável.
- O módulo filtra e integra as informações retornadas, convertendo-as numa apresentação mais legível para melhorar a experiência do utilizador.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh current](/pt-pt/mod/bwh/current.md) | Mostrar ou modificar a configuração atual do VPS. |
| [x bwh --cfg](/pt-pt/mod/bwh/--cfg.md) | Gere o ficheiro de configuração. |
| [x bwh sshkey](/pt-pt/mod/bwh/sshkey.md) | Gere as chaves SSH do teu VPS. |
| [x bwh iso](/pt-pt/mod/bwh/iso.md) | Gere as imagens ISO do teu VPS. |
| [x bwh privateip](/pt-pt/mod/bwh/privateip.md) | Gere os endereços IP privados do teu VPS. |
| [x bwh info](/pt-pt/mod/bwh/info.md) | Mostrar informações detalhadas sobre o teu VPS. |
| [x bwh start](/pt-pt/mod/bwh/start.md) | Inicia o VPS. |
| [x bwh stop](/pt-pt/mod/bwh/stop.md) | Para o VPS. |
| [x bwh restart](/pt-pt/mod/bwh/restart.md) | Reinicia o VPS. |
| [x bwh kill](/pt-pt/mod/bwh/kill.md) | Força a paragem de um VPS que não está a responder.  Usa com cuidado! |
| [x bwh unsuspend](/pt-pt/mod/bwh/unsuspend.md) | Reativa um VPS suspenso por violação de política. Requer o `record_id`. |
| [x bwh clonefromexternalserver](/pt-pt/mod/bwh/clonefromexternalserver.md) | Clonar um servidor a partir de uma origem externa. |
| [x bwh sethostname](/pt-pt/mod/bwh/sethostname.md) | Define um novo hostname para o teu VPS. |
| [x bwh setptr](/pt-pt/mod/bwh/setptr.md) | Define um novo registo PTR (DNS inverso) para o endereço IP do teu VPS. |
| [x bwh resetrootpassword](/pt-pt/mod/bwh/resetrootpassword.md) | Gera e define uma nova palavra-passe de root para o teu VPS. |
| [x bwh reinstall](/pt-pt/mod/bwh/reinstall.md) | Reinstala o sistema operativo no teu VPS. |
| [x bwh sh](/pt-pt/mod/bwh/sh.md) | Executa comandos ou scripts de shell no teu VPS. |
| [x bwh snapshot](/pt-pt/mod/bwh/snapshot.md) | Gere os snapshots do teu VPS. |
| [x bwh backup](/pt-pt/mod/bwh/backup.md) | Gere os backups do teu VPS. |
| [x bwh migrate](/pt-pt/mod/bwh/migrate.md) | Migra o teu VPS para uma localização diferente. |
| [x bwh policyviolation](/pt-pt/mod/bwh/policyviolation.md) | Gere as violações de política. |
