---
url: /pt-br/mod/hub/site.md
---
# x hub site

Site de IA — consultar modelos de Skill, criar e gerenciar páginas da web geradas por IA


::: tip O Hub Site Phase 2 usa um modelo Page→Entry (adição incremental): modelo (HTML/CSS) + dados (array de entradas) + imagens.
Fluxo de trabalho típico do agente de IA:
1. Execute `x hub site skill ls` para obter os modelos de Skill disponíveis
2. Execute `x hub site skill info <skillId>` para obter o prompt do Skill (content), o entrySchema e a URL do HTML de exemplo
3. Gere uma página HTML de arquivo único (ou um ZIP contendo index.html) com base no prompt do Skill
4. (Opcional) Construa um JSON templateSchema de acordo com o pageSchema e passe-o via `--data`
5. Execute `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` para criar a Page
6. Leia a URL de compartilhamento na saída e apresente-a ao usuário
7. Acrescente conteúdo depois com `x hub site entry add`; envie imagens com `x hub site media upload`; substitua modelos com `x hub site template update`



Notas:
- Máximo 5MB por arquivo de modelo/imagem; 256KB por JSON de entrada; 50MB por pacote ZIP de compartilhamento
- Limites de taxa: 10/min create page, 20/min operações de entrada ou mídia, 5/min substituição de modelo
- Campos de sistema da entrada (entryId/createdAt/updatedAt) são gerados pelo servidor; se enviados, são ignorados
- Os nomes de arquivo de modelo devem ser simples; `/`, `\`, `..` são proibidos
:::

::: tip Requisitos do arquivo ZIP: ao enviar um ZIP, ele deve conter index.html como página inicial.
Arquivos HTML únicos podem ser enviados diretamente, sem compactar.
:::

::: tip O parâmetro `--data` em `site create` e `site template update` serve como templateSchema
(uma string JSON) para os metadados do modelo de página; é opcional. Os campos da entrada

são fornecidos via `site entry add --field key=value` e devem seguir o entrySchema do Skill.
:::


## Exemplo

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Ver detalhes do Skill &lt;skillId&gt; (incluindo prompt e esquema)

```sh
x hub site skill info <skillId>
```

Criar um site (Page) usando um modelo de Skill, enviando um arquivo HTML/ZIP

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Listar todos os sites

```sh
x hub site ls
```

Ver detalhes do site e contagem de entradas

```sh
x hub site info <siteId>
```

Adicionar uma entrada ao site &lt;siteId&gt;

```sh
x hub site entry add <siteId> --field text=<hello>
```

Listar todas as entradas do site &lt;siteId&gt;

```sh
x hub site entry ls <siteId>
```

Enviar uma imagem para o site e retornar um caminho relativo para uso nas entradas

```sh
x hub site media upload <siteId> <image>
```

Substituir os arquivos de modelo do site (preservando todos os dados das entradas)

```sh
x hub site template update <siteId> <file>
```

Excluir o site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Consulta os modelos de Skill disponíveis. Um Skill define o prompt de IA (content), o esquema da página (pageSchema)

e o esquema de entradas (entrySchema) para um tipo de página. Skills típicos incluem diários, currículos, portfólios, etc.

Você deve escolher um Skill antes de criar uma Page. |
| [x hub site create](#x-hub-site-create) | Crie uma Page enviando um arquivo de modelo HTML/ZIP gerado por IA e gerando um link de compartilhamento.

Você deve primeiro escolher um modelo de Skill via `x hub site skill ls/info`.

Retorna o ID da Page e a URL de compartilhamento em caso de sucesso. Após a criação, acrescente dados com `site entry add`. |
| [x hub site ls](#x-hub-site-ls) | Listar todas as Pages do usuário atual, retornando ID, título, Skill, URL de compartilhamento e última atualização |
| [x hub site info](#x-hub-site-info) | Ver os detalhes do site, retornando:
- Informações básicas (ID, título, Skill, URL de compartilhamento)
- templateSchema: configuração do modelo de página (exibida somente se definida na criação)
- entryCount: número total de entradas na Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Excluir um site. Exclusão lógica, o link de compartilhamento será invalidado imediatamente. Esta ação não pode ser desfeita. |
| [x hub site template](#x-hub-site-template) | Gerenciar os arquivos de modelo de uma Page (HTML/CSS, etc.). Substituir o modelo não afeta as entradas existentes. |
| [x hub site entry](#x-hub-site-entry) | Gerenciar as entradas de uma Page (registros de dados incrementais). Cada entrada segue o entrySchema do Skill,

com campos centrais da skill (por exemplo, text, mood, images) e campos personalizados; os campos de sistema entryId/createdAt/updatedAt são gerados pelo servidor. |
| [x hub site media](#x-hub-site-media) | Gerenciar os recursos de imagem de uma Page. As imagens enviadas retornam um caminho relativo para referência nos campos images das entradas ou nos modelos.

Somente jpeg/png/gif/webp são permitidos (SVG é bloqueado pelo risco de XSS). |


### x hub site skill

Consulta os modelos de Skill disponíveis. Um Skill define o prompt de IA (content), o esquema da página (pageSchema)

e o esquema de entradas (entrySchema) para um tipo de página. Skills típicos incluem diários, currículos, portfólios, etc.

Você deve escolher um Skill antes de criar uma Page.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | Listar todos os modelos de Skill disponíveis, retornando ID, nome, descrição e categoria |
| [x hub site skill info](#x-hub-site-skill-info) | Ver os detalhes do Skill, retornando:
- content: prompt de IA que orienta a geração da página
- schema: inclui pageSchema (configuração da página) e entrySchema (restrições de campos da entrada com required, systemFields, properties)
- exampleHtmlUrl: URL do HTML de exemplo como referência de estilo |


### x hub site skill ls

Listar todos os modelos de Skill disponíveis, retornando ID, nome, descrição e categoria


- **Exemplo**:

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Listar todos os modelos de Skill em formato JSON

```sh
x hub site skill ls --json
```

- **Uso**:

```sh
x hub site skill ls
```

### x hub site skill info

Ver os detalhes do Skill, retornando:
- content: prompt de IA que orienta a geração da página
- schema: inclui pageSchema (configuração da página) e entrySchema (restrições de campos da entrada com required, systemFields, properties)
- exampleHtmlUrl: URL do HTML de exemplo como referência de estilo


- **Exemplo**:

Ver detalhes do Skill &lt;skillId&gt; (incluindo prompt de IA e esquema)

```sh
x hub site skill info <skillId>
```

- **Uso**:

```sh
x hub site skill info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill (de skill ls) |


### x hub site create

Crie uma Page enviando um arquivo de modelo HTML/ZIP gerado por IA e gerando um link de compartilhamento.

Você deve primeiro escolher um modelo de Skill via `x hub site skill ls/info`.

Retorna o ID da Page e a URL de compartilhamento em caso de sucesso. Após a criação, acrescente dados com `site entry add`.


- **Exemplo**:

Criar uma Page usando um modelo de Skill, enviando um arquivo de modelo

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Criar uma Page com um templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Uso**:

```sh
x hub site create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho local do arquivo HTML ou ZIP. Envie o HTML diretamente, ou empacote vários arquivos em ZIP (deve conter index.html). Máximo 5MB. |


### x hub site ls

Listar todas as Pages do usuário atual, retornando ID, título, Skill, URL de compartilhamento e última atualização


- **Exemplo**:

Listar todos os sites

```sh
x hub site ls
```

Listar todos os sites em formato JSON

```sh
x hub site ls --json
```

- **Uso**:

```sh
x hub site ls|list
```

### x hub site info

Ver os detalhes do site, retornando:
- Informações básicas (ID, título, Skill, URL de compartilhamento)
- templateSchema: configuração do modelo de página (exibida somente se definida na criação)
- entryCount: número total de entradas na Page
- createdAt / updatedAt


- **Exemplo**:

Ver detalhes do site e contagem de entradas

```sh
x hub site info <siteId>
```

- **Uso**:

```sh
x hub site info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site (de `x hub site ls`) |


### x hub site rm

Excluir um site. Exclusão lógica, o link de compartilhamento será invalidado imediatamente. Esta ação não pode ser desfeita.


- **Exemplo**:

Excluir o site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Uso**:

```sh
x hub site rm|delete <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site template

Gerenciar os arquivos de modelo de uma Page (HTML/CSS, etc.). Substituir o modelo não afeta as entradas existentes.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Substitua os arquivos de modelo de uma Page (preservando todos os dados das entradas). É possível incluir um templateSchema atualizado.

O nome do campo FormData é o nome do arquivo de modelo (index.html, style.css, etc.); separadores de caminho são proibidos. |


### x hub site template update

Substitua os arquivos de modelo de uma Page (preservando todos os dados das entradas). É possível incluir um templateSchema atualizado.

O nome do campo FormData é o nome do arquivo de modelo (index.html, style.css, etc.); separadores de caminho são proibidos.


- **Exemplo**:

Substituir o modelo do site, preservando as entradas

```sh
x hub site template update <siteId> <file>
```

Substituir o modelo e atualizar o templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Uso**:

```sh
x hub site template update <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | Caminho do novo arquivo de modelo HTML/ZIP (index.html obrigatório). Máximo 5MB. |


### x hub site entry

Gerenciar as entradas de uma Page (registros de dados incrementais). Cada entrada segue o entrySchema do Skill,

com campos centrais da skill (por exemplo, text, mood, images) e campos personalizados; os campos de sistema entryId/createdAt/updatedAt são gerados pelo servidor.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Adicione uma entrada a uma Page. Passe os campos via `--field key=value` (repetível);

os campos devem seguir o entrySchema do Skill. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Listar todas as entradas de uma Page (mais recentes primeiro por createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Atualizar parcialmente uma entrada (mesclada com a original). Campos de sistema (entryId/createdAt) não podem ser sobrescritos; updatedAt é atualizado. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Excluir uma entrada |


### x hub site entry add

Adicione uma entrada a uma Page. Passe os campos via `--field key=value` (repetível);

os campos devem seguir o entrySchema do Skill.


- **Exemplo**:

Adicionar uma entrada com text=hello

```sh
x hub site entry add <siteId> --field text=hello
```

Adicionar uma entrada com vários campos

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Uso**:

```sh
x hub site entry add|create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site entry ls

Listar todas as entradas de uma Page (mais recentes primeiro por createdAt)


- **Exemplo**:

Listar todas as entradas do site

```sh
x hub site entry ls <siteId>
```

Listar entradas em formato JSON

```sh
x hub site entry ls --json <siteId>
```

- **Uso**:

```sh
x hub site entry ls|list <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site entry update

Atualizar parcialmente uma entrada (mesclada com a original). Campos de sistema (entryId/createdAt) não podem ser sobrescritos; updatedAt é atualizado.


- **Exemplo**:

Atualizar o campo mood da entrada especificada

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Uso**:

```sh
x hub site entry update <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | ID da entrada |


### x hub site entry rm

Excluir uma entrada


- **Exemplo**:

Excluir a entrada especificada

```sh
x hub site entry rm <siteId> <entryId>
```

- **Uso**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | ID da entrada |


### x hub site media

Gerenciar os recursos de imagem de uma Page. As imagens enviadas retornam um caminho relativo para referência nos campos images das entradas ou nos modelos.

Somente jpeg/png/gif/webp são permitidos (SVG é bloqueado pelo risco de XSS).


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Enviar uma imagem para a Page e retornar imageId e caminho relativo |


### x hub site media upload

Enviar uma imagem para a Page e retornar imageId e caminho relativo


- **Exemplo**:

Enviar uma imagem e obter o caminho relativo

```sh
x hub site media upload <siteId> <image>
```

- **Uso**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | Caminho local do arquivo de imagem (jpeg/png/gif/webp), máx 5MB |
