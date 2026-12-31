---
url: /pt-br/mod/disk.md
---
# x disk

Ferramenta de disco: gerenciamento de dispositivos e montagem/desmontagem, saída unificada multiplataforma, cores TTY e saída --tsv legível por máquina


::: tip Ferramenta de disco com gestão de dispositivos e operações de montagem/desmontagem
Multiplataforma com suporte a cores TTY e saída --tsv para stat.
:::


## Exemplo

Exemplo: Mostrar uma visão geral completa dos discos (tabela info + stat)

```sh
x disk
```

Exemplo: Mostrar apenas as informações de hardware dos discos

```sh
x disk info
```

Exemplo: Mostrar informações básicas dos discos

```sh
x disk info --simple
```

Exemplo: Forçar a atualização da cache e obter novamente as informações dos discos

```sh
x disk info --fresh
```

Exemplo: Mostrar a tabela de uso do sistema de arquivos

```sh
x disk stat
```

Exemplo: Saída TSV (adequada para scripts)

```sh
x disk stat --tsv
```

Exemplo: Listar discos e partições

```sh
x disk ls
```

Exemplo: Ejetar todos os discos removíveis

```sh
x disk eject
```

Exemplo: Ejetar um dispositivo de disco específico

```sh
x disk eject /dev/disk3
```

Exemplo: Montar um dispositivo num ponto de montagem

```sh
x disk mount /dev/sdb1 /mnt/usb
```

Exemplo: Montar um dispositivo com opções

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

Exemplo: Desmontar um sistema de arquivos montado

```sh
x disk umount /mnt/usb
```

Exemplo: Desmontagem preguiçosa (mesmo que esteja em uso)

```sh
x disk umount --lazy /mnt/usb
```

Exemplo: Remontar como somente leitura

```sh
x disk remount /mnt/usb ro
```

Exemplo: Remontar como leitura-escrita

```sh
x disk remount /mnt/usb rw
```

Exemplo: Listar todos os dispositivos disponíveis e o estado de montagem

```sh
x disk device ls
```

Exemplo: Mostrar informações detalhadas do dispositivo

```sh
x disk device info /dev/sdb
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x disk sum](/pt-br/mod/disk/sum.md) | Mostra as informações de hardware dos discos físicos e depois uma tabela de uso do sistema de arquivos (igual a executar "x disk" sem argumentos) |
| [x disk info](/pt-br/mod/disk/info.md) | Mostrar apenas informações de hardware estáticas de discos/volumes — sem estatísticas de utilização. |
| [x disk stat](/pt-br/mod/disk/stat.md) | Mostrar o uso do sistema de arquivos em uma tabela compacta, agrupado por disco físico. |
| [x disk ls](/pt-br/mod/disk/ls.md) | Mostrar uma listagem tabular compacta de discos e partições. |
| [x disk eject](/pt-br/mod/disk/eject.md) | Ejetar suportes removíveis (unidades USB, discos óticos, etc.). |
| [x disk mount](/pt-br/mod/disk/mount.md) | Montar um dispositivo num diretório de ponto de montagem. |
| [x disk umount](/pt-br/mod/disk/umount.md) | Desmontar um sistema de arquivos montado. |
| [x disk remount](/pt-br/mod/disk/remount.md) | Remontar um sistema de arquivos com opções diferentes. |
| [x disk device](/pt-br/mod/disk/device.md) | Listar ou inspecionar os dispositivos de bloco disponíveis. |
