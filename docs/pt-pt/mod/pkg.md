---
url: /pt-pt/mod/pkg.md
---
# x pkg

Gere todos os pacotes instalados através do x, incluindo software, plugins e linguagens. Tem suporte a pesquisa, instalação, ligação, inicialização de variáveis de ambiente e recolha de lixo.

## Exemplos

Instala e implanta a versão predefinida do node

```sh
x pkg add node
```

Lista todas as versões de java disponíveis para descarregar

```sh
x pkg ls -a node
```

Cria ligações simbólicas dos executáveis shim do node v20.11.1 no diretório bin partilhado do pkg para ativar o node globalmente

```sh
x pkg link node v20.11.1
```

Remove o pacote pkg especificado

```sh
x pkg gc node
```

Atualiza as informações do pacote de software pkg

```sh
x pkg update
```

Obtém a sociality da versão predefinida do node

```sh
x pkg sociality get node
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pkg try](/pt-pt/mod/pkg/try.md) | Define o pacote especificado para ser testado no contexto da sessão de shell atual |
| [x pkg untry](/pt-pt/mod/pkg/untry.md) | Cancela o pacote que está a ser testado no ambiente da sessão de shell |
| [x pkg use](/pt-pt/mod/pkg/use.md) | Define o pacote especificado no ambiente global para utilização |
| [x pkg unuse](/pt-pt/mod/pkg/unuse.md) | Remove o ambiente onde o pacote especificado foi ligado por use |
| [x pkg upgrade](/pt-pt/mod/pkg/upgrade.md) | Atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default' |
| [x pkg add](/pt-pt/mod/pkg/add.md) | Instala e implanta o pacote especificado |
| [x pkg sociality](/pt-pt/mod/pkg/sociality.md) | Define o modo de configuração do ambiente (sociality) para o pacote pkg especificado |
| [x pkg link](/pt-pt/mod/pkg/link.md) | Ativa o pacote pkg globalmente, criando ligações simbólicas dos seus executáveis shim no diretório bin partilhado do pkg, que já está no PATH global |
| [x pkg path](/pt-pt/mod/pkg/path.md) | Ativa o pacote pkg adicionando o seu diretório bin ao PATH do ambiente atual, com efeito apenas na sessão de shell atual |
| [x pkg boot](/pt-pt/mod/pkg/boot.md) | Define as variáveis de ambiente necessárias para o pacote, como JAVA_HOME para java |
| [x pkg unboot](/pt-pt/mod/pkg/unboot.md) | Limpa as variáveis de ambiente definidas pelo módulo pkg para o pacote |
| [x pkg gc](/pt-pt/mod/pkg/gc.md) | Tenta reciclar os pacotes pkg |
| [x pkg update](/pt-pt/mod/pkg/update.md) | Atualiza os ficheiros de configuração de metadata de todos os pacotes pkg |
| [x pkg info](/pt-pt/mod/pkg/info.md) | Mostra as informações do pacote pkg |
| [x pkg which](/pt-pt/mod/pkg/which.md) | Mostra o caminho do ficheiro binário |
| [x pkg default_version](/pt-pt/mod/pkg/default_version.md) | Pesquisar a versão predefinida de um pacote |
| [x pkg ls](/pt-pt/mod/pkg/ls.md) | Lista todo o software descarregado |
| [x pkg ll](/pt-pt/mod/pkg/ll.md) | Lista todos os pacotes disponíveis na metadata |
| [x pkg xbin](/pt-pt/mod/pkg/xbin.md) | Gera funções wrapper para os pacotes e mostra os respetivos caminhos bin |
