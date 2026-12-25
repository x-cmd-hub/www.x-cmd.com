---
url: /pt-pt/mod/slash.md
---
# x slash

Analisa automaticamente comandos e skills de vários diretórios de ferramentas de agent, registando-os como /command executáveis diretamente na shell.

Diretórios analisados: .claude, .agents, .codex, .config/opencode, .openclaw

Suporta os formatos commands/*.md e skills/*/SKILL.md.

Executa através de x agent request, sem estar limitado a uma plataforma de agent específica.

## Exemplos

Carregar os slash commands compilados

```sh
x slash init
```

Listar todos os slash commands registados

```sh
x slash ls
```

Apresentar a configuração de registo do comando review

```sh
x slash get review
```

Ativar o comando review

```sh
x slash enable review
```

Desativar o comando review

```sh
x slash disable review
```

Verificar e restaurar automaticamente a configuração

```sh
x slash check
```

Executar um slash command através de x slash run

```sh
x slash run review "Check the changes in this PR"
```

Exemplo: rever as alterações de código atuais

```sh
/review "Check the changes in this PR"
```

Exemplo: simplificar e refatorar código complexo

```sh
/simplify "This logic is too complex"
```

Exemplo: realizar uma auditoria de segurança

```sh
/security-review "Audit the authentication module"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x slash init](/pt-pt/mod/slash/init.md) | Carregar os slash commands compilados ao iniciar a shell |
| [x slash ls](/pt-pt/mod/slash/ls.md) | Listar todos os slash commands registados |
| [x slash compile](/pt-pt/mod/slash/compile.md) | Compilar o código das funções de shell |
| [x slash cat](/pt-pt/mod/slash/cat.md) | Ver o conteúdo do ficheiro de configuração atual |
| [x slash check](/pt-pt/mod/slash/check.md) | Verificar e restaurar automaticamente a configuração |
| [x slash get](/pt-pt/mod/slash/get.md) | Obter a configuração do slash command especificado |
| [x slash enable](/pt-pt/mod/slash/enable.md) | Ativar o(s) slash command(s) especificado(s) |
| [x slash disable](/pt-pt/mod/slash/disable.md) | Desativar o(s) slash command(s) especificado(s) |
| [x slash run](/pt-pt/mod/slash/run.md) | Executar o slash command especificado através de x agent request |
