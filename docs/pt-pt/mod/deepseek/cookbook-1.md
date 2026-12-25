---
url: /pt-pt/mod/deepseek/cookbook-1.md
---

# x deepseek - integre o serviço de IA do DeepSeek na linha de comandos

## Obter a API Key do DeepSeek

Para novos utilizadores, o `DeepSeek` oferece uma cota de API gratuita no valor de `10` RMB para experimentares o serviço de IA.

::: tip
Depois de se registar e entrar na tua conta DeepSeek, tu obténs a API Key em https://platform.deepseek.com/api_keys
:::

Depois de se registar e entrar na tua conta `DeepSeek`, tu obténs a `DeepSeek API Key` em [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

Os passos para obtê-la são:

::::ol
:::li Abrir a página de API Keys
Acede à página [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)
:::

:::li Criar uma nova API Key
Clica na opção `API keys` do menu à esquerda -> clica no botão `Create new API key`
![deepseek.api_key_1.webp](/pt-pt/image/mod/deepseek.api_key_1.webp)
:::

:::li Preencher o nome e criar
Preenche o `Name` no formulário que aparece -> clica no botão `Create API key`
![deepseek.api_key_2.webp](/pt-pt/image/mod/deepseek.api_key_2.webp)
:::

:::li Copiar a API Key
Depois da criação, clica no botão `Copy` para copiar a `API keys` para a área de transferência
![deepseek.api_key_3.webp](/pt-pt/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
Guarda a tua API Key em segurança e evita vazá-la.
:::

## Inicializar a configuração do x-cmd deepseek

O `x-cmd` oferece comandos práticos para configurar o serviço `DeepSeek` e aceder aos recursos de `AI` do `DeepSeek` direto da linha de comandos.

Executa o comando a seguir para concluir a configuração rápido:

```sh
x deepseek init
```

![init.webp](/pt-pt/image/mod/deepseek.init.webp)

Depois de executar esse comando, tu vês uma interface de configuração TUI. Nessa interface, basta colar a `DeepSeek API Key` obtida no campo indicado, depois ir até `execute` e pressionar Enter para concluir a configuração inicial.

## Usar o serviço de IA do DeepSeek

O `x-cmd` oferece o comando `@ds` para usar o serviço de `AI` do `DeepSeek` na linha de comandos.

::::ul
:::li Obter ajuda e respostas na hora
```sh
@ds "Um comando: mudar o dono do ficheiro"
```
![deepseek.chat_1](/pt-pt/image/mod/deepseek.chat_1.en.webp)
:::

:::li Interpretar ficheiros de código
```sh
@ds -f ./code.py "Verifique se o código tem possíveis problemas"
```
![deepseek.chat_2](/pt-pt/image/mod/deepseek.chat_2.en.webp)
:::

:::li Analisar o resultado da execução de um comando
```sh
jq --help | @ds
jq --help | @ds "Como extrair os valores de campos específicos de ficheiros JSON"
```
![deepseek.chat_3](/pt-pt/image/mod/deepseek.chat_3.en.webp)
:::
::::

Com os métodos acima, tu integras o `DeepSeek AI` ao teu fluxo de trabalho e passas a usar o `DeepSeek AI` a qualquer hora, em qualquer lugar, durante o desenvolvimento.

---

[Mais] Para saber mais sobre o módulo deepseek, visita o site oficial do x-cmd - x-cmd.com/mod/deepseek
