---
url: /pt-pt/mod/hub/site.md
---
# x hub site

Site de IA — consultar modelos de Skill, criar e gerir páginas web geradas por IA


::: tip O Hub Site Phase 2 usa um modelo Page→Entry (adição incremental): modelo (HTML/CSS) + dados (array de entradas) + imagens.
Fluxo de trabalho típico do agente de IA:
1. Executa `x hub site skill ls` para obter os modelos de Skill disponíveis
2. Executa `x hub site skill info <skillId>` para obter o prompt do Skill (content), o entrySchema e o URL do HTML de exemplo
3. Gera uma página HTML de ficheiro único (ou um ZIP com index.html) com base no prompt do Skill
4. (Opcional) Constrói um JSON templateSchema de acordo com o pageSchema e passa-o através de `--data`
5. Executa `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` para criar a Page
6. Lê o URL de partilha na saída e apresenta-o ao utilizador
7. Acrescenta conteúdo depois com `x hub site entry add`; envia imagens com `x hub site media upload`; substitui modelos com `x hub site template update`



Notas:
- Máximo 5MB por ficheiro de modelo/imagem; 256KB por JSON de entrada; 50MB por pacote ZIP de partilha
- Limites de taxa: 10/min create page, 20/min operações de entrada ou multimédia, 5/min substituição de modelo
- Os campos de sistema da entrada (entryId/createdAt/updatedAt) são gerados pelo servidor; se forem enviados, são ignorados
- Os nomes dos ficheiros de modelo devem ser simples; `/`, `\`, `..` são proibidos
:::

::: tip Requisitos do ficheiro ZIP: ao enviar um ZIP, este deve conter index.html como página inicial.
Os ficheiros HTML únicos podem ser enviados diretamente, sem compactar.
:::

::: tip O parâmetro `--data` em `site create` e `site template update` serve como templateSchema
(uma string JSON) para os metadata do modelo de página; é opcional. Os campos da entrada

são fornecidos através de `site entry add --field key=value` e devem seguir o entrySchema do Skill.
:::


## Exemplos

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Ver detalhes do Skill &lt;skillId&gt; (incluindo prompt e esquema)

```sh
x hub site skill info <skillId>
```

Criar um site (Page) com um modelo de Skill, enviando um ficheiro HTML/ZIP

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Listar todos os sites

```sh
x hub site ls
```

Ver detalhes do site e número de entradas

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

Enviar uma imagem para o site e devolver um caminho relativo para uso nas entradas

```sh
x hub site media upload <siteId> <image>
```

Substituir os ficheiros de modelo do site (preservando todos os dados das entradas)

```sh
x hub site template update <siteId> <file>
```

Eliminar o site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Consulta os modelos de Skill disponíveis. Um Skill define o prompt de IA (content), o esquema da página (pageSchema)

e o esquema de entradas (entrySchema) para um tipo de página. Skills típicos incluem diários, currículos, portefólios, etc.

Deves escolher um Skill antes de criar uma Page. |
| [x hub site create](#x-hub-site-create) | Cria uma Page enviando um ficheiro de modelo HTML/ZIP gerado por IA e gerando uma ligação de partilha.

Deves primeiro escolher um modelo de Skill através de `x hub site skill ls/info`.

Devolve o ID da Page e o URL de partilha em caso de sucesso. Após a criação, acrescenta dados com `site entry add`. |
| [x hub site ls](#x-hub-site-ls) | Listar todas as Pages do utilizador atual, devolvendo ID, título, Skill, URL de partilha e última atualização |
| [x hub site info](#x-hub-site-info) | Ver os detalhes do site, devolvendo:
- Informações básicas (ID, título, Skill, URL de partilha)
- templateSchema: configuração do modelo de página (apresentada apenas se definida na criação)
- entryCount: número total de entradas na Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Eliminar um site. Eliminação lógica, a ligação de partilha é invalidada imediatamente. Esta ação não pode ser anulada. |
| [x hub site template](#x-hub-site-template) | Gerir os ficheiros de modelo de uma Page (HTML/CSS, etc.). Substituir o modelo não afeta as entradas existentes. |
| [x hub site entry](#x-hub-site-entry) | Gerir as entradas de uma Page (registos de dados incrementais). Cada entrada segue o entrySchema do Skill,

com campos centrais do skill (por exemplo, text, mood, images) e campos personalizados; os campos de sistema entryId/createdAt/updatedAt são gerados pelo servidor. |
| [x hub site media](#x-hub-site-media) | Gerir os recursos de imagem de uma Page. As imagens enviadas devolvem um caminho relativo para referência nos campos images das entradas ou nos modelos.

Apenas são permitidos jpeg/png/gif/webp (o SVG é bloqueado devido ao risco de XSS). |


### x hub site skill

Consulta os modelos de Skill disponíveis. Um Skill define o prompt de IA (content), o esquema da página (pageSchema)

e o esquema de entradas (entrySchema) para um tipo de página. Skills típicos incluem diários, currículos, portefólios, etc.

Deves escolher um Skill antes de criar uma Page.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | Listar todos os modelos de Skill disponíveis, devolvendo ID, nome, descrição e categoria |
| [x hub site skill info](#x-hub-site-skill-info) | Ver os detalhes do Skill, devolvendo:
- content: prompt de IA que orienta a geração da página
- schema: inclui pageSchema (configuração da página) e entrySchema (restrições dos campos da entrada com required, systemFields, properties)
- exampleHtmlUrl: URL do HTML de exemplo como referência de estilo |


### x hub site skill ls

Listar todos os modelos de Skill disponíveis, devolvendo ID, nome, descrição e categoria


- **Exemplos**:

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Listar todos os modelos de Skill em formato JSON

```sh
x hub site skill ls --json
```

- **Utilização**:

```sh
x hub site skill ls
```

### x hub site skill info

Ver os detalhes do Skill, devolvendo:
- content: prompt de IA que orienta a geração da página
- schema: inclui pageSchema (configuração da página) e entrySchema (restrições dos campos da entrada com required, systemFields, properties)
- exampleHtmlUrl: URL do HTML de exemplo como referência de estilo


- **Exemplos**:

Ver detalhes do Skill &lt;skillId&gt; (incluindo prompt de IA e esquema)

```sh
x hub site skill info <skillId>
```

- **Utilização**:

```sh
x hub site skill info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do Skill (de skill ls) |


### x hub site create

Cria uma Page enviando um ficheiro de modelo HTML/ZIP gerado por IA e gerando uma ligação de partilha.

Deves primeiro escolher um modelo de Skill através de `x hub site skill ls/info`.

Devolve o ID da Page e o URL de partilha em caso de sucesso. Após a criação, acrescenta dados com `site entry add`.


- **Exemplos**:

Criar uma Page com um modelo de Skill, enviando um ficheiro de modelo

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Criar uma Page com um templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Utilização**:

```sh
x hub site create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho local do ficheiro HTML ou ZIP. Envia o HTML diretamente, ou empacota vários ficheiros em ZIP (deve conter index.html). Máximo 5MB. |


### x hub site ls

Listar todas as Pages do utilizador atual, devolvendo ID, título, Skill, URL de partilha e última atualização


- **Exemplos**:

Listar todos os sites

```sh
x hub site ls
```

Listar todos os sites em formato JSON

```sh
x hub site ls --json
```

- **Utilização**:

```sh
x hub site ls|list
```

### x hub site info

Ver os detalhes do site, devolvendo:
- Informações básicas (ID, título, Skill, URL de partilha)
- templateSchema: configuração do modelo de página (apresentada apenas se definida na criação)
- entryCount: número total de entradas na Page
- createdAt / updatedAt


- **Exemplos**:

Ver detalhes do site e número de entradas

```sh
x hub site info <siteId>
```

- **Utilização**:

```sh
x hub site info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site (de `x hub site ls`) |


### x hub site rm

Eliminar um site. Eliminação lógica, a ligação de partilha é invalidada imediatamente. Esta ação não pode ser anulada.


- **Exemplos**:

Eliminar o site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Utilização**:

```sh
x hub site rm|delete <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site template

Gerir os ficheiros de modelo de uma Page (HTML/CSS, etc.). Substituir o modelo não afeta as entradas existentes.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Substitui os ficheiros de modelo de uma Page (preservando todos os dados das entradas). É possível incluir um templateSchema atualizado.

O nome do campo FormData é o nome do ficheiro de modelo (index.html, style.css, etc.); os separadores de caminho são proibidos. |


### x hub site template update

Substitui os ficheiros de modelo de uma Page (preservando todos os dados das entradas). É possível incluir um templateSchema atualizado.

O nome do campo FormData é o nome do ficheiro de modelo (index.html, style.css, etc.); os separadores de caminho são proibidos.


- **Exemplos**:

Substituir o modelo do site, preservando as entradas

```sh
x hub site template update <siteId> <file>
```

Substituir o modelo e atualizar o templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Utilização**:

```sh
x hub site template update <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | Caminho do novo ficheiro de modelo HTML/ZIP (index.html obrigatório). Máximo 5MB. |


### x hub site entry

Gerir as entradas de uma Page (registos de dados incrementais). Cada entrada segue o entrySchema do Skill,

com campos centrais do skill (por exemplo, text, mood, images) e campos personalizados; os campos de sistema entryId/createdAt/updatedAt são gerados pelo servidor.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Adiciona uma entrada a uma Page. Passa os campos através de `--field key=value` (repetível);

os campos devem seguir o entrySchema do Skill. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Listar todas as entradas de uma Page (mais recentes primeiro por createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Atualizar parcialmente uma entrada (fundida com a original). Os campos de sistema (entryId/createdAt) não podem ser substituídos; updatedAt é atualizado. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Eliminar uma entrada |


### x hub site entry add

Adiciona uma entrada a uma Page. Passa os campos através de `--field key=value` (repetível);

os campos devem seguir o entrySchema do Skill.


- **Exemplos**:

Adicionar uma entrada com text=hello

```sh
x hub site entry add <siteId> --field text=hello
```

Adicionar uma entrada com vários campos

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Utilização**:

```sh
x hub site entry add|create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site entry ls

Listar todas as entradas de uma Page (mais recentes primeiro por createdAt)


- **Exemplos**:

Listar todas as entradas do site

```sh
x hub site entry ls <siteId>
```

Listar entradas em formato JSON

```sh
x hub site entry ls --json <siteId>
```

- **Utilização**:

```sh
x hub site entry ls|list <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |


### x hub site entry update

Atualizar parcialmente uma entrada (fundida com a original). Os campos de sistema (entryId/createdAt) não podem ser substituídos; updatedAt é atualizado.


- **Exemplos**:

Atualizar o campo mood da entrada especificada

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Utilização**:

```sh
x hub site entry update <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | ID da entrada |


### x hub site entry rm

Eliminar uma entrada


- **Exemplos**:

Eliminar a entrada especificada

```sh
x hub site entry rm <siteId> <entryId>
```

- **Utilização**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | ID da entrada |


### x hub site media

Gerir os recursos de imagem de uma Page. As imagens enviadas devolvem um caminho relativo para referência nos campos images das entradas ou nos modelos.

Apenas são permitidos jpeg/png/gif/webp (o SVG é bloqueado devido ao risco de XSS).


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Enviar uma imagem para a Page e devolver imageId e caminho relativo |


### x hub site media upload

Enviar uma imagem para a Page e devolver imageId e caminho relativo


- **Exemplos**:

Enviar uma imagem e obter o caminho relativo

```sh
x hub site media upload <siteId> <image>
```

- **Utilização**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do site |
| `#2` | Caminho local do ficheiro de imagem (jpeg/png/gif/webp), máx. 5MB |
