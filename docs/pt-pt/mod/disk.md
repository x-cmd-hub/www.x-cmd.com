---
url: /pt-pt/mod/disk.md
---
# x disk

Ferramenta de disco: gestão de dispositivos e montagem/desmontagem, saída unificada multiplataforma, cores TTY e saída --tsv legível por máquina


::: tip Ferramenta de disco com gestão de dispositivos e operações de montagem/desmontagem
Multiplataforma com suporte a cores TTY e saída --tsv para stat.
:::


## Exemplos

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

Exemplo: Mostrar a tabela de utilização do sistema de ficheiros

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

Exemplo: Ejetar todos os discos amovíveis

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

Exemplo: Desmontar um sistema de ficheiros montado

```sh
x disk umount /mnt/usb
```

Exemplo: Desmontagem preguiçosa (mesmo que esteja a ser usado)

```sh
x disk umount --lazy /mnt/usb
```

Exemplo: Remontar apenas para leitura

```sh
x disk remount /mnt/usb ro
```

Exemplo: Remontar em modo de leitura e escrita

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x disk sum](/pt-pt/mod/disk/sum.md) | Mostra as informações de hardware dos discos físicos e depois uma tabela de utilização do sistema de ficheiros (igual a executar "x disk" sem argumentos) |
| [x disk info](/pt-pt/mod/disk/info.md) | Mostrar apenas informações de hardware estáticas de discos/volumes — sem estatísticas de utilização. |
| [x disk stat](/pt-pt/mod/disk/stat.md) | Mostrar a utilização do sistema de ficheiros numa tabela compacta, agrupada por disco físico. |
| [x disk ls](/pt-pt/mod/disk/ls.md) | Mostrar uma listagem tabular compacta de discos e partições. |
| [x disk eject](/pt-pt/mod/disk/eject.md) | Ejetar suportes amovíveis (unidades USB, discos óticos, etc.). |
| [x disk mount](/pt-pt/mod/disk/mount.md) | Montar um dispositivo num diretório de ponto de montagem. |
| [x disk umount](/pt-pt/mod/disk/umount.md) | Desmontar um sistema de ficheiros montado. |
| [x disk remount](/pt-pt/mod/disk/remount.md) | Remontar um sistema de ficheiros com opções diferentes. |
| [x disk device](/pt-pt/mod/disk/device.md) | Listar ou inspecionar os dispositivos de bloco disponíveis. |
