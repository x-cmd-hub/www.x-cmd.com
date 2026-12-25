---
url: /pt-pt/mod/root.md
---
# x root

Gestão do diretório raiz do x-cmd

## Exemplos

Mostrar o caminho real para o qual o diretório raiz do x-cmd aponta

```sh
x root repoint
```

Mudar a pasta de instância raiz para ~/disk2/x-cmd-root; o caminho ___X_CMD_ROOT original permanece como ligação simbólica a apontar para ela

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Desfazer o repoint, movendo a pasta de instância raiz de volta para o caminho predefinido

```sh
x root repoint revoke
```

Listar todas as variáveis-chave do x-cmd e os seus caminhos de diretório correspondentes

```sh
x root
```

Ativar a ligação dotconfig e mover a configuração para ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x root ls](/pt-pt/mod/root/ls.md) | Listar todas as variáveis-chave do x-cmd e os seus caminhos de diretório correspondentes |
| [x root repoint](/pt-pt/mod/root/repoint.md) | Gerir para onde o diretório raiz do x-cmd (`___X_CMD_ROOT`) realmente aponta — mudar a pasta de instância raiz para outro local, deixando uma ligação simbólica no local original |
| [x root dotconfig](/pt-pt/mod/root/dotconfig.md) | Mapear a configuração dos módulos do x-cmd para ~/.config para facilitar a sincronização global com ferramentas como o chezmoi |
