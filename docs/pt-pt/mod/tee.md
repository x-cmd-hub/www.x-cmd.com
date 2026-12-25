---
url: /pt-pt/mod/tee.md
---
# x tee

Executa um comando e grava a sua saída tanto no stdout como num ficheiro.

Ao contrário do tee de pipe tradicional, isto preserva o código de saída do comando

e as alterações de variáveis de ambiente usando a técnica de named pipe.

## Exemplos

Exemplo: compilar e registar log (preserva o código de saída para verificações de CI)

```sh
x tee output.txt -- make build
```

Exemplo: implementar com registo de log (código de saída disponível em caso de falha)

```sh
x tee deploy.log -- ./deploy.sh
```

Exemplo: executar testes e guardar resultados (mantém o estado de falha)

```sh
x tee results.txt -- pytest tests/
```

Exemplo: múltiplos comandos (usa eval para envolver operadores de shell)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Exemplo: capturar tanto stdout como stderr num ficheiro

```sh
x tee /tmp/build.log -- make 2>&1
```

## Utilização

```sh
x tee
```