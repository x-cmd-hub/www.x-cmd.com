---
url: /pt-br/mod/mac/tidsudo.md
---
# x mac tidsudo

Gerenciar o suporte a TouchID para autenticação do sudo

## Exemplo

Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por senha em caso de falha

```sh
x mac tidsudo enable
```

Verificar o estado atual da autenticação por TouchID

```sh
x mac tidsudo status
```

Desativar o TouchID para a autenticação do sudo e voltar à verificação somente por senha

```sh
x mac tidsudo disable
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Verificar se o TouchID está habilitado para a autenticação do sudo |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por senha em caso de falha |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | Desativar o TouchID para a autenticação do sudo e voltar à verificação somente por senha |


### x mac tidsudo status

Verificar se o TouchID está habilitado para a autenticação do sudo


- **Uso**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por senha em caso de falha


- **Uso**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

Desativar o TouchID para a autenticação do sudo e voltar à verificação somente por senha


- **Uso**:

```sh
x mac tidsudo disable
```