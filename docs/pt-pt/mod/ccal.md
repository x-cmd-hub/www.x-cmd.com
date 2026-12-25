---
url: /pt-pt/mod/ccal.md
---
# x ccal

O módulo ccal é uma ferramenta de calendário de terminal concebida para utilizadores de língua chinesa.

Oferece uma visão clara dos calendários gregoriano e lunar, incluindo termos solares,

feriados chineses tradicionais, o ciclo sexagenário (troncos celestes e ramos terrestres),

o ciclo de seis dias e a orientação diária do almanaque sobre atividades favoráveis e desfavoráveis.

Ideal para consultar festividades chinesas ou usar o calendário tradicional no planeamento diário.



Pronto para agentes de IA:
- Saída estruturada (YML/TSV/CSV) concebida para análise por IA e integração de ferramentas
- Dados ricos de tiaoxiu (调休放假): feriados, dias de trabalho de compensação, fins de semana
- Offline-first: dados do calendário lunar incluídos, sem chamadas a APIs externas
- Conversão precisa de datas lunares, incluindo meses intercalares
- Planeamento de feriados para o ano inteiro para agentes sensíveis ao calendário


::: tip Deteção automática do modo de saída:
- TTY (terminal): saída em tabela a cores
- Pipe/sem TTY: saída em formato YML ou TSV (analisável por IA)

Usa --yml&#124;--tsv&#124;--csv&#124;--tty para forçar um formato específico
:::


## Exemplos

Ver o calendário interativamente (equivalente a 'x ccal fz')

```sh
x ccal
```

Ver o calendário de 9 de maio de 2026

```sh
x ccal info --yml 2026-05-09
```

Ver o calendário de hoje

```sh
x ccal t
```

Listar os dados do mês de maio de 2026

```sh
x ccal ls --yml 2026-05
```

Listar os dados do ano de 2026

```sh
x ccal ls --yml 2026
```

Ver os ±7 dias ao redor de 9 de maio de 2026

```sh
x ccal around --yml 2026-05-09
```

Ver os próximos feriados e fins de semana a partir de maio de 2026

```sh
x ccal tiaoxiu --yml 2026-05-01
```

Ver o calendário de folgas dos próximos 30 dias

```sh
x ccal tiaoxiu -n 30
```

Ver os feriados de todo o ano de 2026

```sh
x ccal tiaoxiu -n 365 2026-01
```

Mostrar apenas feriados e dias de trabalho, excluir o descanso normal de fim de semana

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

Ver interativamente os termos solares, feriados e dias de trabalho de compensação de cada mês

```sh
x ccal fzm
```

## Utilização

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cfg` | Configuração para a nomenclatura dos dias da semana, apresentação de atividades favoráveis/desfavoráveis etc. |
| `--cur` | Gestão dos valores predefinidos da sessão atual para o ccal |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ccal fz](/pt-pt/mod/ccal/fz.md) | Usar fzf para disponibilizar uma interface de calendário interativa que permite saltar rapidamente para datas ou feriados específicos |
| [x ccal fzm](/pt-pt/mod/ccal/fzm.md) | Ver interativamente os termos solares, feriados e dias de trabalho de compensação de cada mês |
| [x ccal fzy](/pt-pt/mod/ccal/fzy.md) | Ver interativamente as datas dos feriados tradicionais, os animais do zodíaco e os meses intercalares de cada ano |
| [x ccal around](/pt-pt/mod/ccal/around.md) | Ver os ±7 dias ao redor de uma data indicada (15 dias no total), com dados do calendário ao nível do dia.



Dados fornecidos: data, data lunar, jianchu (值星), dia da semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), feriado |
| [x ccal tiaoxiu](/pt-pt/mod/ccal/tiaoxiu.md) | Ver os próximos feriados, fins de semana e dias de trabalho de compensação a partir de uma data inicial.



Campos de saída: data, dia da semana, xiuxi (假/工/休), motivo
- 假 = feriado (feriado oficial ou fim de semana adjacente a um feriado)
- 工 = dia de trabalho (trabalho de compensação)
- 休 = dia de descanso (fim de semana normal) |
| [x ccal info](/pt-pt/mod/ccal/info.md) | Ver informações detalhadas do calendário para uma data indicada, por defeito o dia atual.



Campos fornecidos: data, data lunar, dias do mês lunar, jianchu (值星), dia da semana,

bazi (干支), jieqi (节气), jieqi_next, feriado, xiuxi (休/工), yi (宜), ji (忌) |
| [x ccal ls](/pt-pt/mod/ccal/ls.md) | Listar os dados do calendário em vários formatos (vista de dia/semana/mês/ano).



Dados fornecidos:
- Vista de dia/mês: data, data lunar, jianchu (值星), dia da semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), feriado
- Resumo do mês: ano_mês, lista de jieqi, tiaoxiu_xiu (folga), tiaoxiu_gong (trabalho)
- Vista do ano: ano, xuanyuan, signo do zodíaco, meses intercalares, chunjie, qingming, duanwu, zhongqiu |
| [x ccal update](/pt-pt/mod/ccal/update.md) | Atualizar os dados de recursos do ccal |
| [x ccal datadir](/pt-pt/mod/ccal/datadir.md) | Mostrar o caminho local dos dados de recursos do ccal e o URL de download.

Se os dados ainda não estiverem instalados, mostra uma dica de instalação e o URL. |
