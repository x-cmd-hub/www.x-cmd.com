---
url: /pt-pt/mod/dns.md
---
# x dns

Utilitários de gerenciamento da configuração de DNS (Sistema de Nomes de Domínio).

Ver a configuração atual de DNS, listar os servidores DNS disponíveis

e atualizar o cache de DNS do sistema.

## Exemplos

mostrar a configuração atual de DNS

```sh
x dns
```

ver as configurações atuais de DNS em detalhe

```sh
x dns current
```

listar todos os servidores DNS disponíveis

```sh
x dns ls
```

listar os servidores DNS no formato JSON

```sh
x dns ls --json
```

canalizar a lista (volta automaticamente para TSV quando stdout não é um TTY)

```sh
x dns ls | cat
```

atualizar o cache de DNS do sistema

```sh
x dns refresh
```

recarregar a configuração de DNS (reler a configuração sem alterá-la)

```sh
x dns reload
```

definir o DNS em todo o sistema (comportamento padrão; scutil / todas as interfaces / fallback de 3 níveis no Linux)

```sh
x dns set 8.8.8.8 1.1.1.1
```

definir o DNS para um serviço / conexão / interface específico

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

gravar diretamente em /etc/resolv.conf (somente Linux; contêineres, chroots)

```sh
x dns set --file 8.8.8.8
```

visualizar os comandos sem executá-los

```sh
x dns set --dry-run 8.8.8.8
```

reverter o DNS de todo o sistema para DHCP

```sh
x dns reset
```

reverter um serviço / conexão / interface específico para DHCP

```sh
x dns reset Wi-Fi
```

salvar o estado atual do DNS como 'home-router'

```sh
x dns backup home-router
```

restaurar o DNS a partir do backup 'home-router'

```sh
x dns restore home-router
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dns current](/pt-pt/mod/dns/current.md) | Ver as informações atuais da configuração de DNS |
| [x dns ls](/pt-pt/mod/dns/ls.md) | Listar os endereços dos servidores DNS disponíveis |
| [x dns refresh](/pt-pt/mod/dns/refresh.md) | Limpar o cache de respostas de DNS |
| [x dns reload](/pt-pt/mod/dns/reload.md) | Recarregar a configuração de DNS (fazer o serviço reler a configuração) |
| [x dns set](/pt-pt/mod/dns/set.md) | Definir servidores DNS (em todo o sistema por padrão; por alvo se um alvo for informado) |
| [x dns reset](/pt-pt/mod/dns/reset.md) | Reverter o DNS para os padrões automático / DHCP (em todo o sistema; por alvo se um alvo for informado) |
| [x dns backup](/pt-pt/mod/dns/backup.md) | Salvar o estado atual do DNS em um backup nomeado |
| [x dns restore](/pt-pt/mod/dns/restore.md) | Restaurar o DNS a partir de um backup anterior |
