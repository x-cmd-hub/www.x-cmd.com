---
url: /pt-pt/mod/crush.md
---
# x crush

O crush é um assistente movido por IA, escrito em Go pela equipa Charm, concebido para ajudar os programadores na análise de código, na integração com LSP e em interações por conversa diretamente a partir do terminal.

Oferece sugestões de código contextuais, explicações e informações úteis, tornando-se uma ferramenta valiosa para simplificar os fluxos de trabalho de desenvolvimento local.

Projeto: https://github.com/charmbracelet/crush


::: tip
As chaves de API definidas por x gemini e x openai são passadas ao crush através das variáveis de ambiente OPENAI_API_KEY e GEMINI_API_KEY.
:::


## Exemplos

Executar no modo interativo

```sh
x crush
```

Executar com registo de depuração

```sh
x crush -d
```

Executar com registo de depuração num diretório específico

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x crush init](#x-crush-init) | Inicializar a configuração do módulo crush através de prompts interativos |
| [x crush cfg](#x-crush-cfg) | Gerir os ficheiros de configuração e as preferências do módulo crush |
| [x crush cur](#x-crush-cur) | Gerir os valores predefinidos da sessão crush atual |


### x crush init

Inicializar a configuração do módulo crush através de prompts interativos


- **Utilização**:

```sh
x crush init|--init
```

### x crush cfg

Gerir os ficheiros de configuração e as preferências do módulo crush



::: info
- proxy: configurar o proxy de rede para os pedidos à API
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Limpar todas as predefinições da sessão e voltar às predefinições do ficheiro de configuração |
| [x crush cfg cat](#x-crush-cfg-cat) | Mostrar todos os valores predefinidos atuais da sessão |
| [x crush cfg set](#x-crush-cfg-set) | Definir os valores predefinidos da sessão crush atual usada pelo módulo |


### x crush cfg clear

Limpar todas as predefinições da sessão e voltar às predefinições do ficheiro de configuração


- **Utilização**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Mostrar todos os valores predefinidos atuais da sessão


- **Utilização**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Definir os valores predefinidos da sessão crush atual usada pelo módulo


- **Utilização**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | Definir o proxy |


### x crush cfg set proxy=

Definir o proxy


- **Utilização**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Gerir os valores predefinidos da sessão crush atual



::: info
- proxy: configurar o proxy de rede para os pedidos à API
:::


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Definir os valores predefinidos da sessão crush atual usada pelo módulo |


### x crush cur set

Definir os valores predefinidos da sessão crush atual usada pelo módulo


- **Utilização**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | Definir o proxy |


### x crush cur set proxy=

Definir o proxy


- **Utilização**:

```sh
x crush cur|--cur set proxy=
```