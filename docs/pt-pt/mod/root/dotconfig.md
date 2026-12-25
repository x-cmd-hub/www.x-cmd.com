---
url: /pt-pt/mod/root/dotconfig.md
---
# x root dotconfig

Mapear a configuração dos módulos do x-cmd para ~/.config para facilitar a sincronização global com ferramentas como o chezmoi

## Exemplos

Ativar a ligação dotconfig e mover a configuração para ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

Ver o estado atual da ligação dotconfig

```sh
x root dotconfig status
```

Verificar se o dotconfig está ativado

```sh
x root dotconfig isactivated
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Ativar a ligação dotconfig: mover o diretório de configuração para ~/.config/x-cmd-cfg e criar uma ligação simbólica |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Verificar se a ligação dotconfig está ativada |
| [x root dotconfig status](#x-root-dotconfig-status) | Mostrar o estado atual da ligação dotconfig |


### x root dotconfig activate

Ativar a ligação dotconfig: mover o diretório de configuração para ~/.config/x-cmd-cfg e criar uma ligação simbólica


- **Utilização**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Verificar se a ligação dotconfig está ativada


- **Utilização**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Mostrar o estado atual da ligação dotconfig


- **Utilização**:

```sh
x root dotconfig status
```