---
url: /pt-pt/mod/sb.md
---
# x sb

`x sb` é um executor de sandbox multiplataforma que executa comandos com privilégios mínimos.

Suporta controle de permissões no estilo Deno, como `--net` para habilitar o acesso à rede, `--tty` para permitir o acesso ao TTY e `--pwd` para permitir o acesso ao diretório atual, etc.



No macOS, usa `sandbox-exec` com perfis gerados dinamicamente;

no Linux, usa restrições no estilo pledge;

em sistemas não suportados, a execução pode ser forçada usando `___X_CMD_SB_RUN_ANYWAY=1`.



Ideal para proteger scripts ou ferramentas em ambientes leves e com permissões restritas sem precisar de contêineres completos.

## Exemplos

Bloquear o acesso do curl

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Permitir acesso de escrita ao diretório "./tmp". O comando `touch /tmp/test.txt` deve ser bem-sucedido

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

Acessar o diretório pessoal. O comando `ls ~` deve ser bem-sucedido

```sh
x sb --home ls ~
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sb airrun](/pt-pt/mod/sb/airrun.md) | Oferece amplo acesso a recursos locais (por exemplo, sistema de arquivos, TTY) enquanto proíbe o acesso à rede |
| [x sb editrun](/pt-pt/mod/sb/editrun.md) | Permite operações para modificar diretórios ou arquivos especificados (por exemplo, criar, gravar ou excluir arquivos) |
| [x sb stdiorun](/pt-pt/mod/sb/stdiorun.md) | Fornece um ambiente sandbox altamente restrito, proibindo modificações no sistema de arquivos e acesso à rede |
