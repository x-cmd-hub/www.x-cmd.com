---
url: /pt-br/mod/env/cookbook-2.md
---

# x env (2) - Gerenciamento e atualização de ferramentas de software

## Atualizar o software instalado

O `x env` simplifica o gerenciamento de software. Se você precisar atualizar as ferramentas de software instaladas para acessar novos recursos ou corrigir problemas conhecidos, use o comando `x env upgrade`.

Por exemplo, para atualizar o `deno`:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [imagem] saída do x env upgrade -->
![x env upgrade](/pt-br/image/mod/env.2_1.webp)

## Ver as ferramentas de software habilitadas globalmente

Para ver com facilidade as ferramentas de software instaladas com `x env use`, o `x env ls` oferece por padrão um app interativo em ambientes interativos.

```sh
x env ls
```

<!-- [imagem] Mostrando o app interativo do x env ls -->
![x env ls 1](/pt-br/image/mod/env.2_2.webp)
<!-- [imagem] Mostrando o menu de atalhos da próxima etapa do x env ls -->
![x env ls 2](/pt-br/image/mod/env.2_3.webp)

- Dentro do app interativo:
    - **Busca em tempo real:** digite palavras-chave na caixa de entrada para buscar rápido ferramentas de software específicas.
    - **Menu de atalhos:** depois de selecionar uma ferramenta de software, pressione Enter para ver uma série de opções, como atualizar ou excluir o software.

Se você preferir uma visão de lista simples, use o seguinte:

```sh
x env ls | cat
```

<!-- [imagem] Mostrando a visão de lista do x env ls -->
![x env ls 3](/pt-br/image/mod/env.2_4.webp)

Isso imprime uma lista linha a linha, ajudando você a entender rapidamente quais ferramentas de software estão habilitadas no ambiente global.

## Listar todas as ferramentas de software instaladas

Para ver todas as ferramentas de software instaladas, independentemente de estarem habilitadas globalmente ou não, use a opção `-i`:

```sh
x env ls -i
```

---
[Mais] Para mais informações sobre o módulo env, visite o site do x-cmd - x-cmd.com/mod/env
