---
url: /pt-br/mod/env/cookbook-1.md
---

# x env (1) - Busca e instalação interativa de ferramentas de software

## Busca e instalação interativa de ferramentas de software

O módulo `x env` é uma ferramenta de ambiente de desenvolvimento e gerenciamento de dependências construída sobre o sistema `x-cmd pkg`, capaz de instalar e gerenciar mais de `500` ferramentas de software sem exigir permissões de `root`.

Execute o comando a seguir para abrir o APP interativo e buscar e instalar com facilidade as ferramentas e dependências de que você precisa.

```sh
x env
```

<!-- [imagem] Mostrar o APP interativo do x env -->
![x env --app 1](/pt-br/image/mod/env.1_1.webp)
<!-- [imagem] Mostrar o menu de ações rápidas da próxima etapa do x env -->
![x env --app 2](/pt-br/image/mod/env.1_2.webp)

- No APP interativo:
    - **Coluna da esquerda**: exibe as categorias de ferramentas de software e os nomes dos pacotes, como `lang/python`, `lang-js-ts/node`, `data-line/fzf` etc.
    - **Coluna do meio**: mostra as versões disponíveis da ferramenta selecionada, ajudando o usuário a escolher a versão adequada para instalar.
    - **Coluna da direita**: traz informações relevantes sobre o software, incluindo uma breve introdução, o link do site oficial, a licença open source etc., para ajudar o usuário a entender rápido os detalhes.
    - Depois de selecionar o software e pressionar Enter, aparece um menu de ações rápidas para a próxima etapa, como instalar e usar o software.


## Instalar e usar ferramentas de software específicas

Use o comando `x env use` para instalar um software no ambiente global. Seja reiniciando o terminal ou abrindo uma nova sessão, o software continua ativado para você acessar quando quiser.

Se precisar usar uma versão específica do software, você pode indicar o número da versão no comando. Tomando a instalação e o uso do `python` como exemplo:

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [imagem] Mostrar o processo de instalação do x env use python -->
![x env use](/pt-br/image/mod/env.1_3.webp)

## Remover ferramentas de software específicas do ambiente global

Se quiser cancelar o uso de um determinado software do ambiente global, use o comando `x env unuse`. Por exemplo, para remover o `python` do ambiente global:

```sh
x env unuse python
```

<!-- [imagem] Mostrar a saída do comando x env unuse python -->
![x env unuse](/pt-br/image/mod/env.1_4.webp)

## Instalar e usar ferramentas de software específicas apenas no ambiente atual

Às vezes você quer experimentar um software novo ou uma versão nova sem mexer na configuração do ambiente global.

Por exemplo, experimentar o `fzf` e a versão `v23.9.0` do `node`:

```sh
x env try fzf node=v23.9.0
```

<!-- [imagem] Mostrar o processo de instalação e uso do comando x env try -->
![x env try](/pt-br/image/mod/env.1_5.webp)

Os softwares ou versões instalados pelo método acima só têm efeito na sessão atual. Depois de fechar o terminal ou sair da sessão em andamento, eles são limpos automaticamente — muito adequado para testes de desenvolvimento ou tarefas temporárias.

---
[Mais] Para saber mais sobre o módulo env, visite o site oficial do x-cmd - x-cmd.com/mod/env
