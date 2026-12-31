---
url: /pt-br/mod/slash.md
---
# x slash

Analisa automaticamente comandos e habilidades de vários diretórios de ferramentas de agent, registrando-os como /command executáveis diretamente no shell.

Diretórios analisados: .claude, .agents, .codex, .config/opencode, .openclaw

Suporta os formatos commands/*.md e skills/*/SKILL.md.

Executa via x agent request, sem estar limitado a uma plataforma de agent específica.

## Exemplo

Carregar os slash commands compilados

```sh
x slash init
```

Listar todos os slash commands registrados

```sh
x slash ls
```

Exibir a configuração de registro do comando review

```sh
x slash get review
```

Habilitar o comando review

```sh
x slash enable review
```

Desabilitar o comando review

```sh
x slash disable review
```

Verificar e restaurar automaticamente a configuração

```sh
x slash check
```

Executar um slash command via x slash run

```sh
x slash run review "Check the changes in this PR"
```

Exemplo: revisar as alterações de código atuais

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x slash init](/pt-br/mod/slash/init.md) | Carregar os slash commands compilados ao iniciar o shell |
| [x slash ls](/pt-br/mod/slash/ls.md) | Listar todos os slash commands registrados |
| [x slash compile](/pt-br/mod/slash/compile.md) | Compilar o código das funções de shell |
| [x slash cat](/pt-br/mod/slash/cat.md) | Ver o conteúdo do arquivo de configuração atual |
| [x slash check](/pt-br/mod/slash/check.md) | Verificar e restaurar automaticamente a configuração |
| [x slash get](/pt-br/mod/slash/get.md) | Obter a configuração do slash command especificado |
| [x slash enable](/pt-br/mod/slash/enable.md) | Habilitar o(s) slash command(s) especificado(s) |
| [x slash disable](/pt-br/mod/slash/disable.md) | Desabilitar o(s) slash command(s) especificado(s) |
| [x slash run](/pt-br/mod/slash/run.md) | Executar o slash command especificado via x agent request |
