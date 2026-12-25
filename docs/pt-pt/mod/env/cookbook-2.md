---
url: /pt-pt/mod/env/cookbook-2.md
---

# x env (2) - Gestão e atualização de ferramentas de software

## Atualizar o software instalado

O `x env` simplifica a gestão de software. Se tu precisares atualizar as ferramentas de software instaladas para aceder novos recursos ou corrigir problemas conhecidos, usa o comando `x env upgrade`.

Por exemplo, para atualizar o `deno`:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [imagem] saída do x env upgrade -->
![x env upgrade](/pt-pt/image/mod/env.2_1.webp)

## Ver as ferramentas de software habilitadas globalmente

Para ver com facilidade as ferramentas de software instaladas com `x env use`, o `x env ls` oferece por defeito um app interativo em ambientes interativos.

```sh
x env ls
```

<!-- [imagem] Mostrando o app interativo do x env ls -->
![x env ls 1](/pt-pt/image/mod/env.2_2.webp)
<!-- [imagem] Mostrando o menu de atalhos da próxima etapa do x env ls -->
![x env ls 2](/pt-pt/image/mod/env.2_3.webp)

- Dentro do app interativo:
    - **Pesquisa em tempo real:** digita palavras-chave na caixa de entrada para procurar rápido ferramentas de software específicas.
    - **Menu de atalhos:** depois de selecionar uma ferramenta de software, pressiona Enter para ver uma série de opções, como atualizar ou excluir o software.

Se tu preferires uma visão de lista simples, usa o seguinte:

```sh
x env ls | cat
```

<!-- [imagem] Mostrando a visão de lista do x env ls -->
![x env ls 3](/pt-pt/image/mod/env.2_4.webp)

Isso imprime uma lista linha a linha, ajudando-te a entender rapidamente quais ferramentas de software estão habilitadas no ambiente global.

## Listar todas as ferramentas de software instaladas

Para ver todas as ferramentas de software instaladas, independentemente de estarem habilitadas globalmente ou não, usa a opção `-i`:

```sh
x env ls -i
```

---
[Mais] Para mais informações sobre o módulo env, visita o site do x-cmd - x-cmd.com/mod/env
