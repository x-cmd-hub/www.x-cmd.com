---
url: /pt-pt/mod/disk/cookbook-1.md
---

# Os volumes APFS te confundem? O x disk agrupa por disco físico

A coisa mais chata do `df` no macOS é como os contentores APFS dividem um disco em vários volumes — o df mostra cinco ou seis pontos de montagem que somam mais que a capacidade real do disco. Qual disco está cheio? Dá até para saber.

O `x disk stat` agrupa por disco físico, unindo automaticamente os volumes do mesmo contentor APFS — sem precisar calcular na cabeça quais volumes pertencem ao mesmo disco. Tu vês o uso real de cada disco de relance.

## Início rápido

```bash
x disk          # info de hardware + tabela de uso
```

![x disk](/pt-pt/image/mod/disk.1_1.webp)

Subcomandos mais usados:

- **`x disk`**: informações de hardware (modelo, status SMART, tabela de partições) + tabela de uso, o mais completo
- **`x disk stat`**: só o uso, agrupado por disco físico e com os volumes APFS unidos automaticamente
- **`x disk ls`**: lista todos os discos e partições, com estrutura clara
- **`x disk mount`**: monta um dispositivo num diretório indicado
- **`x disk umount`**: desmonta um sistema de ficheiros montado
- **`x disk device`**: lista ou verifica os dispositivos de bloco disponíveis


## Perguntas frequentes (FAQ)

### Q: Por que o df e o x disk stat mostram capacidades diferentes?

Por causa dos contentores APFS. Um disco físico é dividido pelo APFS em volumes Data, Home, VM e outros. O `df` mostra cada volume separadamente, o que gera contagem dupla. O `x disk stat` agrupa por disco físico e une automaticamente os volumes do mesmo contentor APFS, mostrando o uso real de cada disco.

### Q: Devo usar o stat ou o ls?

- **`x disk stat`**: para o uso — quanto de cada disco está ocupado, quanto sobra, agrupado por disco físico
- **`x disk ls`**: para a estrutura — que partições cada disco tem, equivalente ao `diskutil list` no macOS ou ao `lsblk` no Linux
- **`x disk`** (predefinição): informações de hardware + uso numa única visão

### Q: Como ejeto um pendrive com segurança?

O `x disk eject` ejeta a mídia removível com segurança. Sem argumentos, ele ejeta todos os discos removíveis. Tu também podes indicar o nome do dispositivo (`/dev/disk3`) ou o caminho de montagem (`/Volumes/USB`). No macOS ele usa `diskutil eject`, no Linux prefere o `udisksctl`.
