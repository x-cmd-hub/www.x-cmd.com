---
url: /pt-br/mod/writer.md
---
# x writer

Usar modelos de IA para processar texto

## Exemplo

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x writer init](/pt-br/mod/writer/init.md) | Inicializar a configuração do proxy no modo interativo |
| [x writer --cfg](/pt-br/mod/writer/--cfg.md) | Gerenciar a configuração do modelo de IA e o comportamento padrão |
| [x writer abs](/pt-br/mod/writer/abs.md) | Escrever resumos do texto |
| [x writer refine](/pt-br/mod/writer/refine.md) | Refinar o texto |
| [x writer expand](/pt-br/mod/writer/expand.md) | Expandir o texto |
| [x writer tran](/pt-br/mod/writer/tran.md) | Traduzir o texto |
| [x writer explain](/pt-br/mod/writer/explain.md) | Explicar o texto |
| [x writer polish](/pt-br/mod/writer/polish.md) | Polir o texto para tornar as frases mais elegantes e agradáveis |
