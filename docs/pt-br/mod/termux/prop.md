---
url: /pt-br/mod/termux/prop.md
---
# x termux prop

Exibe informações detalhadas das propriedades de sistema do Termux (quase mil itens), formatadas com base na saída do comando getprop.

## Exemplo

Ver as informações de propriedades do Termux, equivalente a -&gt; x termux pp ls

```sh
x termux pp
```

Exibe todas as informações de propriedades do Termux e filtra uma propriedade específica usando grep.

```sh
x termux pp | grep <property>
```

Exibe todas as informações de propriedades do Termux e filtra as propriedades que começam com "sms" usando uma expressão regular, equivalente a -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Exibe todas as informações de propriedades do Termux em formato JSON e filtra as propriedades que começam com "sms" usando uma expressão regular, equivalente a -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Exibe informações de uma propriedade específica do Termux - gsm.sim.operator.alpha, equivalente a -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Exibe todas as informações de propriedades do Termux -&gt; Este é o subcomando padrão do x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Exibe informações de uma propriedade específica do Termux, equivalente ao comando getprop. Os usuários podem simplesmente chamar diretamente o comando getprop. |


### x termux prop ls

Exibe todas as informações de propriedades do Termux -&gt; Este é o subcomando padrão do x termux pp.


- **Exemplo**:

Exibe todas as informações de propriedades do Termux em formato JSON.

```sh
x termux pp ls -j
```

- **Uso**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão regular usada para filtrar as informações de propriedades do Termux. |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-j`, `--json` | Exibe todas as informações de propriedades do Termux em formato JSON. |
| `-y`, `--yml` | Exibe todas as informações de propriedades do Termux em formato YAML. |


### x termux prop get

Exibe informações de uma propriedade específica do Termux, equivalente ao comando getprop. Os usuários podem simplesmente chamar diretamente o comando getprop.


- **Uso**:

```sh
x termux prop|pp get
```