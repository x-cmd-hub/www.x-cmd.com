---
url: /pt-pt/mod/tee.md
---
# x tee

Executa um comando e grava sua saída tanto no stdout quanto em um arquivo.

Ao contrário do tee de pipe tradicional, isso preserva o código de saída do comando

e as alterações de variáveis de ambiente usando a técnica de named pipe.

## Exemplos

Exemplo: compilar e registrar log (preserva o código de saída para verificações de CI)

```sh
x tee output.txt -- make build
```

Exemplo: implantar com registro de log (código de saída disponível em caso de falha)

```sh
x tee deploy.log -- ./deploy.sh
```

Exemplo: executar testes e salvar resultados (mantém o status de falha)

```sh
x tee results.txt -- pytest tests/
```

Exemplo: múltiplos comandos (use eval para envolver operadores de shell)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Exemplo: capturar tanto stdout quanto stderr em um arquivo

```sh
x tee /tmp/build.log -- make 2>&1
```

## Utilização

```sh
x tee
```