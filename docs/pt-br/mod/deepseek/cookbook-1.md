---
url: /pt-br/mod/deepseek/cookbook-1.md
---

# x deepseek - integre o serviço de IA do DeepSeek na linha de comando

## Obter a API Key do DeepSeek

Para novos usuários, o `DeepSeek` oferece uma cota de API gratuita no valor de `10` RMB para você experimentar o serviço de IA.

::: tip
Depois de se cadastrar e entrar na sua conta DeepSeek, você obtém a API Key em https://platform.deepseek.com/api_keys
:::

Depois de se cadastrar e entrar na sua conta `DeepSeek`, você obtém a `DeepSeek API Key` em [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

Os passos para obtê-la são:

::::ol
:::li Abrir a página de API Keys
Acesse a página [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)
:::

:::li Criar uma nova API Key
Clique na opção `API keys` do menu à esquerda -> clique no botão `Create new API key`
![deepseek.api_key_1.webp](/pt-br/image/mod/deepseek.api_key_1.webp)
:::

:::li Preencher o nome e criar
Preencha o `Name` no formulário que aparece -> clique no botão `Create API key`
![deepseek.api_key_2.webp](/pt-br/image/mod/deepseek.api_key_2.webp)
:::

:::li Copiar a API Key
Depois da criação, clique no botão `Copy` para copiar a `API keys` para a área de transferência
![deepseek.api_key_3.webp](/pt-br/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
Guarde a sua API Key em segurança e evite vazá-la.
:::

## Inicializar a configuração do x-cmd deepseek

O `x-cmd` oferece comandos práticos para configurar o serviço `DeepSeek` e acessar os recursos de `AI` do `DeepSeek` direto da linha de comando.

Rode o comando a seguir para concluir a configuração rápido:

```sh
x deepseek init
```

![init.webp](/pt-br/image/mod/deepseek.init.webp)

Depois de rodar esse comando, você vê uma interface de configuração TUI. Nessa interface, basta colar a `DeepSeek API Key` obtida no campo indicado, depois ir até `execute` e pressionar Enter para concluir a configuração inicial.

## Usar o serviço de IA do DeepSeek

O `x-cmd` oferece o comando `@ds` para usar o serviço de `AI` do `DeepSeek` na linha de comando.

::::ul
:::li Obter ajuda e respostas na hora
```sh
@ds "Um comando: mudar o dono do arquivo"
```
![deepseek.chat_1](/pt-br/image/mod/deepseek.chat_1.en.webp)
:::

:::li Interpretar arquivos de código
```sh
@ds -f ./code.py "Verifique se o código tem possíveis problemas"
```
![deepseek.chat_2](/pt-br/image/mod/deepseek.chat_2.en.webp)
:::

:::li Analisar o resultado da execução de um comando
```sh
jq --help | @ds
jq --help | @ds "Como extrair os valores de campos específicos de arquivos JSON"
```
![deepseek.chat_3](/pt-br/image/mod/deepseek.chat_3.en.webp)
:::
::::

Com os métodos acima, você integra o `DeepSeek AI` ao seu fluxo de trabalho e passa a usar o `DeepSeek AI` a qualquer hora, em qualquer lugar, durante o desenvolvimento.

---

[Mais] Para saber mais sobre o módulo deepseek, visite o site oficial do x-cmd - x-cmd.com/mod/deepseek
