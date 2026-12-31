---
url: /pt-br/mod/root/dotconfig.md
---
# x root dotconfig

Mapear a configuração dos módulos do x-cmd para ~/.config para facilitar a sincronização global com ferramentas como chezmoi

## Exemplo

Ativar o link dotconfig e mover a configuração para ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

Ver o status atual do link dotconfig

```sh
x root dotconfig status
```

Verificar se o dotconfig está ativado

```sh
x root dotconfig isactivated
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Ativar o link dotconfig: mover o diretório de configuração para ~/.config/x-cmd-cfg e criar um link simbólico |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Verificar se o link dotconfig está ativado |
| [x root dotconfig status](#x-root-dotconfig-status) | Mostrar o status atual do link dotconfig |


### x root dotconfig activate

Ativar o link dotconfig: mover o diretório de configuração para ~/.config/x-cmd-cfg e criar um link simbólico


- **Uso**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Verificar se o link dotconfig está ativado


- **Uso**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Mostrar o status atual do link dotconfig


- **Uso**:

```sh
x root dotconfig status
```