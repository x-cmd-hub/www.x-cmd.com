---
url: /pt-pt/mod/shodan.md
---
# x shodan

A interface de linha de comandos do shodan é movida pelo x-cmd, usando principalmente posix shell, awk e curl.


::: tip
- Obter a chave de API do shodan: https://account.shodan.io/
- No ambiente interativo, usa `x shodan init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x shodan --cfg key=<apikey>` para adicionar uma chave de acesso.
:::


## Exemplos

Obter informações de porta para os endereços IP 8.8.8.8 e 1.1.1.1 nas portas 53/dns-udp e 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Encontrar os endereços IP dos nomes de host fornecidos google.com e facebook.com

```sh
x shodan dns res google.com facebook.com
```

Descarregar informações de hosts com a porta 22

```sh
x shodan host download port:22
```

Abrir o site do Shodan num navegador e pesquisar informações relevantes sobre 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Percorrer a internet à procura de uma porta 443 e protocolo https usando o Shodan

```sh
x shodan scan add --protocol https --port 443
```

Abrir o site do Shodan num navegador e pesquisar informações relevantes sobre 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Usar o Shodan para pesquisar baidu.com e filtrar os resultados pela faceta (dimensão) "80"

```sh
x shodan search --facet 80 baidu.com
```

Encontrar os endereços IP dos nomes de host fornecidos google.com e facebook.com

```sh
x shodan dns res google.com facebook.com
```

Consultas de ping para os hosts de destino 8.8.8.8 e 4.4.4.4 a partir de vários locais geográficos

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

Consultas DNS para o host de destino google.com a partir de vários locais geográficos

```sh
x shodan geo dns google.com
```

IU interativa para visualizar os detalhes de um alerta de rede

```sh
x shodan alert ls
```

Apresentar dados numa tabela de terminal

```sh
x shodan alert trigger ll
```

Adicionar o acionador especificado ao &lt;Alert ID&gt; indicado. Este acionador monitorizará a porta 22 do host de destino 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Usar o Shodan para descarregar alguns dados relacionados com a Apple (a predefinição é o ficheiro x_shodan_data.json)

```sh
x shodan download --limit 10 apple
```

Extrair informações de porta dos dados descarregados e apresentar os resultados em formato CSV

```sh
x shodan host csv -f x_shodan_data.json port
```

Empresas listadas nos EUA

```sh
x shodan entitydb ls
```

Pesquisar informações sobre a GOOGL Inc. na base de dados de rede

```sh
x shodan entitydb search GOOGL
```

Obter o número de pesquisas em cada mês com o critério de pesquisa porta 22

```sh
x shodan trend search port:22
```

Devolver uma lista de facetas que podem ser usadas para obter a distribuição dos principais valores de uma propriedade

```sh
x shodan trend facets
```

Pesquisar consultas relacionadas com 80

```sh
x shodan query search 80
```

Obter o IP atual

```sh
x shodan ip
```

fazer ping em 8.8.8.8

```sh
x shodan ping 8.8.8.8
```
## Introdução



### Sobre o Shodan



O Shodan é um mecanismo de pesquisa, mas em vez de procurar páginas web, ele procura dispositivos e sistemas conectados à internet (como computadores, servidores, routers, webcams, semáforos, dispositivos de casa inteligente e muito mais). Tu podes pensar nele como o "Google" da internet das coisas, mas em vez de sites, o foco são os dispositivos.



Aqui estão alguns dos principais recursos do Shodan:


- Ele revela informações sobre dispositivos conectados. O Shodan pode dizer a ti a localização de um dispositivo, o endereço IP, o sistema operativo, as portas abertas, os serviços que ele executa e até quem está a operar.
- Ele pode ser usado para descobrir vulnerabilidades de segurança. Hackers podem usar o Shodan para encontrar dispositivos mal configurados ou com vulnerabilidades conhecidas, mas pesquisadores de segurança e empresas também podem usá-lo para identificar e corrigir vulnerabilidades nos seus próprios sistemas.
- Ele pode fornecer insights sobre tendências da internet. Pesquisadores e empresas podem usar o Shodan para acompanhar a popularidade de certos tipos de dispositivos, onde eles estão localizados e como estão a ser usados.



O Shodan oferece uma [API](https://developer.shodan.io/api) e [SDKs](https://developer.shodan.io/api/clients) ricos em várias linguagens, o que o torna ideal para desenvolvimento e uso adicionais.



## CLI oficial do Shodan implementada em Python



A CLI oficial do Shodan é implementada em Python, e os utilizadores podem instalá-la via pip seguindo as [instruções oficiais de instalação](https://help.shodan.io/command-line-interface/0-installation).



O x-cmd também fornece este pacote, e os utilizadores podem usar a versão oficial em Python do `shodan` simplesmente a correr `x env use shodan` ou `x env try shodan`. O x-cmd vai preparar e gerir automaticamente o ambiente Python necessário, então os utilizadores não precisam de instalar o Python por conta própria.



### Objetivos e vantagens deste módulo



Este módulo é uma CLI do Shodan implementada com POSIX shell, awk e curl. É leve (não precisa de runtimes de linguagem como Python, Node etc.), transparente e fácil de estender.



Aproveitando o rico ecossistema de módulos/pacotes do x-cmd, estamos a tentar ativamente integrar este módulo a outros módulos para conseguir:


- Integração com fontes de dados do OSV, CVE, CPE, CWE etc.
- Geração de relatórios do Shodan mais ricos e interativos.
- Aproveitar as capacidades analíticas e de automação dos LLMs para ajudar o utilizador a entender melhor os dados do Shodan.
- E mais ...

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan alert](/pt-pt/mod/shodan/alert.md) | Gestão de alertas |
| [x shodan dns](/pt-pt/mod/shodan/dns.md) | Ver o DNS |
| [x shodan entitydb](/pt-pt/mod/shodan/entitydb.md) | Consultar informações sobre empresas listadas nos EUA |
| [x shodan geo](/pt-pt/mod/shodan/geo.md) | Enviar pings ou pedidos DNS a partir de servidores na nuvem localizados em diferentes regiões geográficas. |
| [x shodan trend](/pt-pt/mod/shodan/trend.md) | O Shodan Trends oferece uma discriminação mensal dos resultados históricos do Shodan |
| [x shodan host](/pt-pt/mod/shodan/host.md) | Ver e pesquisar informações de domínio |
| [x shodan notifier](/pt-pt/mod/shodan/notifier.md) | Gestão de notificadores |
| [x shodan httpheader](/pt-pt/mod/shodan/httpheader.md) | Ver as informações dos cabeçalhos de pedido da API do Shodan |
| [x shodan info](/pt-pt/mod/shodan/info.md) | Ver as informações de utilização de créditos de API da conta atual |
| [x shodan internetdb](/pt-pt/mod/shodan/internetdb.md) | Consultar informações de um endereço IP na base de dados de rede do Shodan |
| [x shodan ip](/pt-pt/mod/shodan/ip.md) | Obter o IP atual |
| [x shodan ping](/pt-pt/mod/shodan/ping.md) | Fazer ping no host de destino a partir de vários locais geográficos |
| [x shodan open](/pt-pt/mod/shodan/open.md) | Abrir o site do Shodan num navegador e pesquisar informações relevantes |
| [x shodan --](/pt-pt/mod/shodan/--.md) | atalho para `x shodan host search` |
| [x shodan count](/pt-pt/mod/shodan/count.md) | atalho para `x shodan host count` |
| [x shodan init](/pt-pt/mod/shodan/init.md) | Inicializar a configuração cfg |
| [x shodan profile](/pt-pt/mod/shodan/profile.md) | Ver o estado da conta atual |
| [x shodan stream](/pt-pt/mod/shodan/stream.md) | TODO |
| [x shodan scan](/pt-pt/mod/shodan/scan.md) | Gestão de análises |
| [x shodan cve](/pt-pt/mod/shodan/cve.md) | Verificar se um produto específico tem alguma vulnerabilidade associada |
| [x shodan cpe](/pt-pt/mod/shodan/cpe.md) | Obter um dicionário CPE 2.3 com base num produto especificado |
| [x shodan query](/pt-pt/mod/shodan/query.md) | Pesquisa por consulta |
| [x shodan ddgo](/pt-pt/mod/shodan/ddgo.md) | Pesquisar no site oficial do shodan por informações sobre softwares usando o DuckDuckGo |
| [x shodan ddai](/pt-pt/mod/shodan/ddai.md) | Resumir uma lista de conteúdos sobre o software shodan usando o DuckDuckGo e o módulo de IA |
| [x shodan cfg](/pt-pt/mod/shodan/cfg.md) | usar cfg |
