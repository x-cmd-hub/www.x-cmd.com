---
url: /pt-pt/mod/bakman.md
---
# x bakman

Ferramenta simples de backup e restauro de ficheiros.



Funcionalidades:
- Cria automaticamente backups com marca temporal
- Permite listar, restaurar e limpar backups
- Os backups são armazenados com a estrutura de caminhos original


::: tip Localização dos backups: $___X_CMD_ROOT_DATA/bakman/
Formato da marca temporal: YYMMDD_HHMMSS
:::


## Exemplos

Exemplo: fazer backup de um único ficheiro

```sh
x bakman backup /path/to/config.json
```

Exemplo: fazer backup em lote de vários ficheiros de configuração

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Exemplo: listar todos os backups

```sh
x bakman list
```

Exemplo: listar todas as versões de backup de um ficheiro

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

Exemplo: limpar backups antigos, manter os 5 mais recentes (predefinição)

```sh
x bakman clean /path/to/config.json
```

Exemplo: quantidade personalizada, manter os 10 mais recentes

```sh
x bakman clean /path/to/config.json 10
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bakman backup](/pt-pt/mod/bakman/backup.md) | Criar um backup com marca temporal do(s) ficheiro(s) |
| [x bakman restore](/pt-pt/mod/bakman/restore.md) | Restaurar um ficheiro a partir do backup |
| [x bakman list](/pt-pt/mod/bakman/list.md) | Listar ficheiros de backup |
| [x bakman clean](/pt-pt/mod/bakman/clean.md) | Limpar backups antigos, mantendo os N mais recentes |
| [x bakman latest](/pt-pt/mod/bakman/latest.md) | Mostrar o caminho do backup mais recente de um ficheiro |
