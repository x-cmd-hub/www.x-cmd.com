---
url: /pt-br/mod/crush.md
---
# x crush

O crush é um assistente movido por IA, escrito em Go pela equipe Charm, projetado para ajudar desenvolvedores na análise de código, na integração com LSP e em interações por conversa diretamente a partir do terminal.

Ele oferece sugestões de código contextuais, explicações e insights, tornando-se uma ferramenta valiosa para simplificar os fluxos de trabalho de desenvolvimento local.

Projeto: https://github.com/charmbracelet/crush


::: tip
As chaves de API definidas por x gemini e x openai são passadas ao crush por meio das variáveis de ambiente OPENAI_API_KEY e GEMINI_API_KEY.
:::


## Exemplo

Executar no modo interativo

```sh
x crush
```

Executar com registro de depuração

```sh
x crush -d
```

Executar com registro de depuração em um diretório específico

```sh
x crush -d -c /path/to/project
```

Executar um único prompt não interativo

```sh
x crush run "Explain the use of context in Go"
```

Executar no modo perigoso (aceitar todas as permissões automaticamente)

```sh
x crush -y
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x crush init](#x-crush-init) | Inicializar a configuração do módulo crush por meio de prompts interativos |
| [x crush cfg](#x-crush-cfg) | Gerenciar os arquivos de configuração e as preferências do módulo crush |
| [x crush cur](#x-crush-cur) | Gerenciar os valores padrão da sessão crush atual |


### x crush init

Inicializar a configuração do módulo crush por meio de prompts interativos


- **Uso**:

```sh
x crush init|--init
```

### x crush cfg

Gerenciar os arquivos de configuração e as preferências do módulo crush



::: info
- proxy: configurar o proxy de rede para as solicitações da API
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Limpar todos os padrões da sessão e voltar aos padrões do arquivo de configuração |
| [x crush cfg cat](#x-crush-cfg-cat) | Mostrar todos os valores padrão atuais da sessão |
| [x crush cfg set](#x-crush-cfg-set) | Definir os valores padrão da sessão crush atual usada pelo módulo |


### x crush cfg clear

Limpar todos os padrões da sessão e voltar aos padrões do arquivo de configuração


- **Uso**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Mostrar todos os valores padrão atuais da sessão


- **Uso**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Definir os valores padrão da sessão crush atual usada pelo módulo


- **Uso**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | Definir o proxy |


### x crush cfg set proxy=

Definir o proxy


- **Uso**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Gerenciar os valores padrão da sessão crush atual



::: info
- proxy: configurar o proxy de rede para as solicitações da API
:::


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Definir os valores padrão da sessão crush atual usada pelo módulo |


### x crush cur set

Definir os valores padrão da sessão crush atual usada pelo módulo


- **Uso**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | Definir o proxy |


### x crush cur set proxy=

Definir o proxy


- **Uso**:

```sh
x crush cur|--cur set proxy=
```