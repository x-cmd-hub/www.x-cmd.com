---
url: /pt-br/mod/bakman.md
---
# x bakman

Ferramenta simples de backup e restauração de arquivos.



Recursos:
- Cria automaticamente backups com carimbo de data/hora
- Suporta listar, restaurar e limpar backups
- Os backups são armazenados com a estrutura de caminhos original


::: tip Localização dos backups: $___X_CMD_ROOT_DATA/bakman/
Formato do carimbo de data/hora: YYMMDD_HHMMSS
:::


## Exemplo

Exemplo: fazer backup de um único arquivo

```sh
x bakman backup /path/to/config.json
```

Exemplo: fazer backup em lote de vários arquivos de configuração

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Exemplo: listar todos os backups

```sh
x bakman list
```

Exemplo: listar todas as versões de backup de um arquivo

```sh
x bakman list /path/to/config.json
```

Exemplo: restaurar para a versão mais recente

```sh
x bakman restore /path/to/config.json
```

Exemplo: restaurar para uma versão específica

```sh
x bakman restore /path/to/config.json 260319_075050
```

Exemplo: mostrar o caminho completo do backup mais recente

```sh
x bakman latest /path/to/config.json
```

Exemplo: limpar backups antigos, manter os 5 mais recentes (padrão)

```sh
x bakman clean /path/to/config.json
```

Exemplo: contagem personalizada, manter os 10 mais recentes

```sh
x bakman clean /path/to/config.json 10
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bakman backup](/pt-br/mod/bakman/backup.md) | Criar backup com carimbo de data/hora do(s) arquivo(s) |
| [x bakman restore](/pt-br/mod/bakman/restore.md) | Restaurar arquivo a partir do backup |
| [x bakman list](/pt-br/mod/bakman/list.md) | Listar arquivos de backup |
| [x bakman clean](/pt-br/mod/bakman/clean.md) | Limpar backups antigos, mantendo os N mais recentes |
| [x bakman latest](/pt-br/mod/bakman/latest.md) | Mostrar o caminho do backup mais recente de um arquivo |
