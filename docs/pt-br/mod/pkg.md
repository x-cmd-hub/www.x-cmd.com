---
url: /pt-br/mod/pkg.md
---
# x pkg

Gerencie todos os pacotes instalados via x, incluindo software, plugins e linguagens. Suporta busca, instalação, vinculação, inicialização de variáveis de ambiente e coleta de lixo.

## Exemplo

Instala e implanta a versão padrão do node

```sh
x pkg add node
```

Liste todas as versões de java disponíveis para download

```sh
x pkg ls -a node
```

Crie links simbólicos dos executáveis shim do node v20.11.1 no diretório bin compartilhado do pkg para habilitar o node globalmente

```sh
x pkg link node v20.11.1
```

Remova o pacote pkg especificado

```sh
x pkg gc node
```

Atualiza as informações do pacote de software pkg

```sh
x pkg update
```

Obtenha a sociality da versão padrão do node

```sh
x pkg sociality get node
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkg try](/pt-br/mod/pkg/try.md) | Define o pacote especificado para ser testado no contexto da sessão de shell atual |
| [x pkg untry](/pt-br/mod/pkg/untry.md) | Cancela o pacote que está sendo testado no ambiente da sessão de shell |
| [x pkg use](/pt-br/mod/pkg/use.md) | Define o pacote especificado no ambiente global para uso |
| [x pkg unuse](/pt-br/mod/pkg/unuse.md) | Remove o ambiente onde o pacote especificado foi vinculado por use |
| [x pkg upgrade](/pt-br/mod/pkg/upgrade.md) | Atualiza a versão do pacote especificado usado no ambiente global, por padrão para a versão 'default' |
| [x pkg add](/pt-br/mod/pkg/add.md) | Instala e implanta o pacote especificado |
| [x pkg sociality](/pt-br/mod/pkg/sociality.md) | Define o modo de configuração do ambiente (sociality) para o pacote pkg especificado |
| [x pkg link](/pt-br/mod/pkg/link.md) | Habilita o pacote pkg globalmente, criando links simbólicos de seus executáveis shim no diretório bin compartilhado do pkg, que já está no PATH global |
| [x pkg path](/pt-br/mod/pkg/path.md) | Habilita o pacote pkg adicionando seu diretório bin ao PATH do ambiente atual, com efeito apenas na sessão de shell atual |
| [x pkg boot](/pt-br/mod/pkg/boot.md) | Define as variáveis de ambiente necessárias para o pacote, como JAVA_HOME para java |
| [x pkg unboot](/pt-br/mod/pkg/unboot.md) | Limpa as variáveis de ambiente definidas pelo módulo pkg para o pacote |
| [x pkg gc](/pt-br/mod/pkg/gc.md) | Tenta reciclar os pacotes pkg |
| [x pkg update](/pt-br/mod/pkg/update.md) | Atualiza os arquivos de configuração de metadados de todos os pacotes pkg |
| [x pkg info](/pt-br/mod/pkg/info.md) | Exibe as informações do pacote pkg |
| [x pkg which](/pt-br/mod/pkg/which.md) | Exibe o caminho do arquivo binário |
| [x pkg default_version](/pt-br/mod/pkg/default_version.md) | Pesquisar a versão padrão de um pacote |
| [x pkg ls](/pt-br/mod/pkg/ls.md) | Liste todo o software baixado |
| [x pkg ll](/pt-br/mod/pkg/ll.md) | Liste todos os pacotes disponíveis nos metadados |
| [x pkg xbin](/pt-br/mod/pkg/xbin.md) | Gere funções wrapper para os pacotes e exiba seus caminhos bin |
