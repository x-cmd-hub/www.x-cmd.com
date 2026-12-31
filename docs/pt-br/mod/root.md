---
url: /pt-br/mod/root.md
---
# x root

Gerenciamento do diretório raiz do x-cmd

## Exemplo

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta

```sh
x root repoint
```

Realocar a pasta de instância raiz para ~/disk2/x-cmd-root; o caminho ___X_CMD_ROOT original permanece como link simbólico apontando para ela

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Desfazer o repoint, movendo a pasta de instância raiz de volta ao caminho padrão

```sh
x root repoint revoke
```

Listar todas as variáveis-chave do x-cmd e seus caminhos de diretório correspondentes

```sh
x root
```

Ativar o link dotconfig e mover a configuração para ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x root ls](/pt-br/mod/root/ls.md) | Listar todas as variáveis-chave do x-cmd e seus caminhos de diretório correspondentes |
| [x root repoint](/pt-br/mod/root/repoint.md) | Gerenciar para onde o diretório raiz do x-cmd (`___X_CMD_ROOT`) realmente aponta — realocar a pasta de instância raiz para outro local, deixando um link simbólico no local original |
| [x root dotconfig](/pt-br/mod/root/dotconfig.md) | Mapear a configuração dos módulos do x-cmd para ~/.config para facilitar a sincronização global com ferramentas como chezmoi |
