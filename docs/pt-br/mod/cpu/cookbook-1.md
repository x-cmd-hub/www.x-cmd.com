---
url: /pt-br/mod/cpu/cookbook-1.md
---

# Chega de garimpar o sysctl para achar info da CPU

Às vezes os scripts precisam de informações da CPU para decidir um fluxo: quantos cores, qual arquitetura, quantos P-cores e quantos E-cores. `sysctl -a | grep cpu` despeja tudo no terminal — os campos úteis ficam perdido no meio, e você ainda tem que separá-los na mão.

O `x cpu` dispõe os campos principais logo de cara e ainda mostra a carga em tempo real, com a utilização de cada core.

## Início rápido

```bash
x cpu              # info de hardware + carga em tempo real
```

![x cpu](/pt-br/image/mod/cpu.1_1.webp)

Os subcomandos do `x cpu` são organizados por finalidade:

- **`x cpu`**: info de hardware + carga em tempo real em uma única visão, o modo mais usado
- **`x cpu info`**: só info de hardware — arquitetura, contagem de cores, P/E cores, frequência e outros campos estáticos
- **`x cpu stat`**: só carga em tempo real, até a utilização por core
- **`x cpu endianness`**: detecta o byte order, útil para compilação cruzada

## Perguntas frequentes (FAQ)

### Q: O stat dá erro ou não mostra dados?

No macOS, o `x cpu stat` precisa do python3 para chamar as APIs do sistema (`host_statistics64` para a carga geral, `host_processor_info` para a utilização por core). No Linux, ele lê o `/proc/stat` direto, sem dependências extras.

### Q: Como uso P-cores e E-cores em scripts?

P-cores são os cores de performance (frequência alta, cache grande), E-cores são os cores de eficiência (baixo consumo). Para usos específicos em scripts, veja a seção "Compile tuning" acima. Algumas dicas práticas:

- **Ajuste de compilação**: a contagem de P-cores determina o paralelismo ideal para o `make -j`, normalmente P-cores + 1
- **Agendamento de tarefas em segundo plano**: limite as tarefas de baixa prioridade (como rotação de logs e sincronização de backup) à contagem de E-cores, para não competir pelos recursos dos P-cores
- **Monitoramento de performance**: na utilização por core do `x cpu stat`, os primeiros N cores costumam ser P-cores — fique de olho se a carga deles está equilibrada

### Q: O info mostra campos demais — no que devo focar?

Para uma visão rápida das especificações da CPU, o `x cpu info --simple` basta. A saída completa é útil para integrar com scripts ou fazer um debugging profundo, com campos como a hierarquia de cache (L1/L2/L3), flags, flags de recursos do ARM e outros detalhes de baixo nível.
