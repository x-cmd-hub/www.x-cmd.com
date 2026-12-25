---
url: /pt-pt/mod/writer.md
---
# x writer

Usar modelos de IA para processar texto

## Exemplos

Traduzir para chinês usando IA

```sh
echo hello world | @zh
```

Traduzir para chinês usando IA

```sh
@zh hello world
```

Traduzir para espanhol usando IA

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

Gerar um resumo do texto em chinês

```sh
cat ./txt | @zh abs
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x writer init](/pt-pt/mod/writer/init.md) | Inicializar a configuração do proxy no modo interativo |
| [x writer --cfg](/pt-pt/mod/writer/--cfg.md) | Gerir a configuração do modelo de IA e o comportamento padrão |
| [x writer abs](/pt-pt/mod/writer/abs.md) | Escrever resumos do texto |
| [x writer refine](/pt-pt/mod/writer/refine.md) | Refinar o texto |
| [x writer expand](/pt-pt/mod/writer/expand.md) | Expandir o texto |
| [x writer tran](/pt-pt/mod/writer/tran.md) | Traduzir o texto |
| [x writer explain](/pt-pt/mod/writer/explain.md) | Explicar o texto |
| [x writer polish](/pt-pt/mod/writer/polish.md) | Polir o texto para tornar as frases mais elegantes e agradáveis |
