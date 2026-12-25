---
url: /pt-pt/mod/mac/tidsudo.md
---
# x mac tidsudo

Gerir o suporte a TouchID para autenticação do sudo

## Exemplos

Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por palavra-passe em caso de falha

```sh
x mac tidsudo enable
```

Verificar o estado atual da autenticação por TouchID

```sh
x mac tidsudo status
```

Desativar o TouchID para a autenticação do sudo e voltar à verificação apenas por palavra-passe

```sh
x mac tidsudo disable
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Verificar se o TouchID está ativado para a autenticação do sudo |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por palavra-passe em caso de falha |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | Desativar o TouchID para a autenticação do sudo e voltar à verificação apenas por palavra-passe |


### x mac tidsudo status

Verificar se o TouchID está ativado para a autenticação do sudo


- **Utilização**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

Usar a impressão digital (TouchID) para a autenticação do sudo, com fallback para a verificação por palavra-passe em caso de falha


- **Utilização**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

Desativar o TouchID para a autenticação do sudo e voltar à verificação apenas por palavra-passe


- **Utilização**:

```sh
x mac tidsudo disable
```