---
url: /pt-pt/mod/termux/prop.md
---
# x termux prop

Mostra informações detalhadas das propriedades de sistema do Termux (quase mil itens), formatadas com base na saída do comando getprop.

## Exemplos

Ver as informações de propriedades do Termux, equivalente a -&gt; x termux pp ls

```sh
x termux pp
```

Mostra todas as informações de propriedades do Termux e filtra uma propriedade específica usando grep.

```sh
x termux pp | grep <property>
```

Mostra todas as informações de propriedades do Termux e filtra as propriedades que começam por "sms" usando uma expressão regular, equivalente a -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Mostra todas as informações de propriedades do Termux em formato JSON e filtra as propriedades que começam por "sms" usando uma expressão regular, equivalente a -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Mostra informações de uma propriedade específica do Termux - gsm.sim.operator.alpha, equivalente a -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Mostra todas as informações de propriedades do Termux -&gt; Este é o subcomando predefinido do x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Mostra informações de uma propriedade específica do Termux, equivalente ao comando getprop. Os utilizadores podem simplesmente chamar diretamente o comando getprop. |


### x termux prop ls

Mostra todas as informações de propriedades do Termux -&gt; Este é o subcomando predefinido do x termux pp.


- **Exemplos**:

Mostra todas as informações de propriedades do Termux em formato JSON.

```sh
x termux pp ls -j
```

- **Utilização**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão regular usada para filtrar as informações de propriedades do Termux. |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-j`, `--json` | Mostra todas as informações de propriedades do Termux em formato JSON. |
| `-y`, `--yml` | Mostra todas as informações de propriedades do Termux em formato YAML. |


### x termux prop get

Mostra informações de uma propriedade específica do Termux, equivalente ao comando getprop. Os utilizadores podem simplesmente chamar diretamente o comando getprop.


- **Utilização**:

```sh
x termux prop|pp get
```