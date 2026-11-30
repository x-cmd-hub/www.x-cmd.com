---
url: /mod/writer.md
---
# x writer

Using AI models to process text

## Examples

Translate into Chinese using AI

```sh
echo hello world | @zh
```

Translate into Chinese using AI

```sh
@zh hello world
```

Translate into Spanish using AI

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

Generate a summary of the text in Chinese

```sh
cat ./txt | @zh abs
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x writer init](/mod/writer/init.md) | Initialize the proy configuration using interactive mode |
| [x writer --cfg](/mod/writer/--cfg.md) | Manage config item of AI model and default behavior |
| [x writer abs](/mod/writer/abs.md) | Write abstracts for text |
| [x writer refine](/mod/writer/refine.md) | Refine text |
| [x writer expand](/mod/writer/expand.md) | expand text |
| [x writer tran](/mod/writer/tran.md) | Translate text |
| [x writer explain](/mod/writer/explain.md) | explain text |
| [x writer polish](/mod/writer/polish.md) | Polish text to make sentences more elegant and friendly |
