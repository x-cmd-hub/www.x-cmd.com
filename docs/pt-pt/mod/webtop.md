---
url: /pt-pt/mod/webtop.md
---
# x webtop

O módulo webtop é um wrapper baseado em comandos do Docker que oferece funcionalidades avançadas de gestão para a imagem linuxserver/webtop. Tem como objetivo simplificar a forma como os utilizadores interagem com a imagem linuxserver/webtop e a gerem.

O linuxserver/webtop é uma série de imagens Docker baseadas em Linux, criadas e mantidas pela comunidade linuxserver.io, que permitem aos utilizadores aceder de forma fluida ao ambiente de trabalho do contentor através do navegador.


::: tip
- O ambiente interativo tem um alias predefinido como `alias xwt='x webtop'`.
- O nome de utilizador do administrador dentro do contentor webtop é "abc" e, por predefinição, a utilização de privilégios sudo não exige palavra-passe.
- Por predefinição, o contentor permite o acesso apenas a partir de localhost e outros hosts não podem aceder-lhe diretamente através de `http://<IP>:<PORT>`.
- Documentação do linuxServer.io/webtop: https://docs.linuxserver.io/images/docker-webtop/
:::


## Exemplos

Criar um contentor de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop run ubuntu-kde
```

Criar um contentor de sistema desktop arch-xfce a partir de uma imagem webtop

```sh
x webtop run arch-xfce
```

Listar todos os contentores webtop

```sh
x webtop ps
```

Abre o ambiente de trabalho do contentor webtop no teu navegador

```sh
x webtop open
```

Entrar no contentor x-webtop-40000 e abrir uma sessão bash

```sh
x webtop bash x-webtop-40000
```

Parar o contentor x-webtop-40000

```sh
x webtop stop x-webtop-40000
```

Eliminar o mapeamento do diretório HOME do contentor x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

Remover à força todos os contentores webtop

```sh
x webtop container rmfa
```

Inicializar a configuração do módulo webtop.

```sh
x webtop init
```
# Introdução ao módulo Webtop



O módulo Webtop simplifica a implantação e o uso do Webtop ao integrar a solução de desktop Linux remoto de código aberto, Kasm, com a imagem de contentor `linuxserver/webtop` fornecida pela LinuxServer.



Este módulo foi otimizado especificamente para utilizadores chineses, coreanos e japoneses e oferece recursos aprimorados para uma experiência de uso melhor.



## Casos de uso pensados


- Experimenta com facilidade várias distribuições Linux e ambientes de desktop localmente.
- Usa o navegador como principal ferramenta de trabalho dentro de um ambiente de desktop em contentor.



## Limites



Devido às críticas recentes, quero estabelecer algumas expectativas realistas para evitar mal-entendidos.


- Este é um sistema de desktop instalado dentro de um contentor, então naturalmente ele difere de uma distribuição de desktop Linux instalada numa máquina virtual ou física.
- Por causa das restrições de segurança do contentor sobre o sistema hospedeiro, snap, flatpak e AppImage não funcionam. No entanto, tu ainda podes instalar software de desktop pelo gestor de pacotes do sistema. A comunidade do webtop também está a explorar o proot-app como solução, sobre o que falo mais adiante.
- O software instalado não oferece a mesma experiência refinada de aplicações nativas no hospedeiro. No entanto, ao aumentar a qualidade do stream para lossless e com as melhorias interativas do kasm, chega-se bem perto.



Diante dessas limitações, o valor do webtop é um tanto restrito para o meu fluxo de trabalho atual, centrado na linha de comandos, embora cada contentor usa apenas 750MB-1GB de RAM e praticamente nenhum impacto de CPU/energia quando ocioso.



No entanto, as imagens do webtop oferecem alguns benefícios:


- Elas oferecem uma alternativa sem linha de comandos para utilizadores que usam contentores como ambientes de desenvolvimento, mesmo com ferramentas como os container workspaces do VS Code.
- São úteis para quem precisa de manter páginas web abertas.
- Permitem encapsular um fluxo de trabalho específico, envolvendo páginas web e aplicações locais, dentro de um desktop em contentor, facilmente pausado quando não está em uso.
- Desenvolvedores podem depurar aplicações diretamente no navegador do desktop em contentor usando localhost.



Se tu descobrires outros usos interessantes, partilha connosco nas Discussions do GitHub, no Bilibili ou no YouTube.





## Principais recursos


- **Operação simplificada:** a biblioteca de scripts do x-cmd oferece TUI interativo e completion de comandos, aprimorando a experiência de uso.
- **Deteção de locale** a configuração automática de idioma é feita na inicialização do contentor, utilizando os valores definidos nas variáveis de ambiente.
- **Múltiplas distribuições e ambientes de desktop:** explora facilmente diferentes distribuições Linux e ambientes de desktop.
- **Abordagem centrada no navegador:** otimizado para cenários de uso em que o navegador é a principal ferramenta dentro do desktop em contentor.
- **Ajusta fino da imagem**: este recurso fornece scripts que permitem modificar a imagem base, reduzindo assim o tempo de inicialização de cada execução seguinte.



## Segurança



Por defeito, o módulo Webtop só permite acesso a partir do localhost. Isso significa que outros hosts não conseguem aceder diretamente o desktop em contentor via `http://<IP>:<PORT>`. Portanto, para facilitar o uso, definir uma palavra-passe de contentor não é obrigatório por defeito.



**Se tu precisares restringir o acesso para outros utilizadores, usa a opção `--password {password}` para definir uma palavra-passe.**



## Instalar software de desktop adicional dentro do contentor



Para proteger a segurança do sistema hospedeiro, o contentor Webtop opera com permissões restritas. Gestores de aplicações como Flathub, Snap e AppImage não funcionam corretamente.



O software pode ser instalado pelos seguintes métodos:


- **Gestor de pacotes do sistema:** usa o gestor de pacotes embebido no sistema, por exemplo, `apt install flameshot`.
- **proot-apps (experimental):** a ferramenta [proot-apps](https://github.com/linuxserver/proot-apps) fornecida pela LinuxServer permite instalar mais aplicações. No entanto, esse método consome bastante espaço em disco. Melhorias e um suporte mais abrangente estão planeados para o futuro.





## Dicas importantes de uso do KASM



O conteúdo acima tem imagens de demonstração correspondentes, consulta as imagens/vídeos de demonstração no início deste artigo.



### Melhorar a qualidade da imagem



O `stream quality` padrão é definido como `medium`. No entanto, como o webtop executa diretamente no host local, as considerações de banda são menos críticas. Recomenda-se aumentar a qualidade para `extreme` ou até `lossless`.



### Habilitar o áudio


- O KASM oferece suporte a sincronização de áudio de alta qualidade.
- Clica na barra lateral de configurações do KASM, à esquerda.
- Três ícones aparecerão centralizados no topo do ecrã. O ícone do meio habilita o som e o terceiro habilita o microfone.



### (Para utilizadores chineses, japoneses e coreanos) Método de entrada


- A melhor configuração de método de entrada costuma ser o método de entrada do ambiente hospedeiro.
- Abre a barra lateral de configurações do KASM, à esquerda.
- Encontra "IME input mode" e clica para ativar. Agora tu podes usar diretamente o método de entrada do teu ambiente hospedeiro dentro do desktop remoto.



### Usar o PWA do navegador Chrome


- O KASM oferece suporte à funcionalidade de PWA (Progressive Web App). Usar esse recurso oferece uma experiência de uso próxima à de aplicações de desktop nativos.
- Ao abrir a página, um ícone aparece no lado direito da barra de endereço. Passar o rato sobre ele exibe uma dica como "Install `40000-ubuntu-kde`".
- Clica para instalar a aplicação PWA. Depois disso, a aplicação pode abrir diretamente as aplicações do contentor.
- No macOS, o comando `x webtop open` atual tentará abrir primeiro o PWA. Se falhar, ele recorre à abertura no navegador. Planeamos estender esse comportamento ao Linux e ao Windows.



### Além de parar: usar pausar


- Quando alguns contentores não estão em uso, tu podes escolher `stop` neles para reduzir o uso de CPU e memória. Repara que, depois de parar, todas as páginas web e aplicações abertos dentro do desktop serão fechados.
- Como alternativa, tu podes usar `pause`. Na próxima vez que tu fizeres `unpause`, as tuas páginas web e aplicações abertos serão preservados.
- Pausar libera o uso de CPU, mas pode não liberar a memória do contentor. No entanto, a gestão de memória do Linux moderno é cada vez mais eficiente, e a memória inativa pode ser trocada ou compactada. Portanto, os utilizadores podem escolher entre parar e pausar conforme o cenário e os recursos de hardware.



Pessoalmente, por alternar com frequência entre tarefas de desenvolvimento, deixei três contentores webtop a correr em segundo plano por duas semanas sem perceber. Não notei nenhum impacto relevante na CPU, na memória, na autonomia da bateria ou na geração de calor durante esse período — embora seja possível que eu simplesmente não seja muito sensível a essas coisas.



## Para utilizadores avançados: gerir o diretório HOME do contentor



**TLDR**:



Supondo que tu inicies o contentor chamado `40000-ubuntu-kde`:


- usar `x webtop rm x-webtop-40000` ou `docker rm x-webtop-40000` remove apenas o contentor em si. Isso não remove o diretório home do contentor (`/config`). Isso ocorre porque o módulo webtop cria um diretório na tua máquina hospedeira e o mapeia para `/config` dentro do contentor quando ele inicia.
- Para aceder esse diretório, tu podes usar a opção interativa `x webtop home cd`, disponível dentro de `x webtop ps`.
- Como alternativa, tu podes aprender mais sobre a gestão do diretório home com `x webtop home -h`. Planeamos adicionar recursos como backup e clonagem no futuro. Até lá, tu podes gerir esse diretório como qualquer outra pasta do teu sistema — fazer backup, personalizar ou clonar conforme precisar.



Para fazer backup ou clonar agora o diretório home do contentor, tu precisas entender como mapeamos as portas, os nomes dos contentores e os dados do diretório home. Mais detalhes a seguir.



Entender nosso design de mapeamento de portas, nomes de contentor e diretório HOME é necessário para fazer backup ou clonar o diretório HOME do ambiente do contentor.



### Convenções de porta e nomenclatura de contentores



O módulo Webtop introduz uma convenção em que cada combinação de sistema e desktop tem um prefixo de porta fixo:



Por exemplo:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Supondo que um utilizador inicia no máximo 10 desktops em contentor locais simultaneamente:


- O primeiro contentor ubuntu-kde exporta a porta kasm como `40000`, o segundo usa `40010` e assim por diante.
- A primeira instância debian-mate exporta a porta kasm como `41100`, a segunda usa `41110` e assim por diante.



Reservamos nove portas para o mapeamento de cada contentor.



**Os contentores são nomeados `x-webtop-<PORT>`**, enquanto o nome predefinido do separador web ou do PWA será `<PORT>-<OS>-<DESKTOP>`.



Por exemplo, um contentor chamado `x-webtop-40000` teria um separador correspondente chamado `40000-ubuntu-kde`.



Como os utilizadores normalmente ficam com uma única combinação de SO-DESKTOP, eles memorizam o padrão rapidamente depois de alguns usos. Embora essa abordagem sacrifique um pouco de flexibilidade, ela elimina a chatice de nomear coisas toda vez. Estamos a pensar em formas de incluir rótulos personalizados mais adiante.





### Design de persistência do diretório HOME


- **Mapeamento padrão:** o diretório HOME do contentor (`$HOME`) é mapeado automaticamente para `/config` no sistema de ficheiros do host.
- **UID e GID consistentes:** o UID e o GID do utilizador do contentor são mantidos consistentes com o do host, garantindo permissões de ficheiro corretas.



**Nenhuma perda de dados do diretório HOME ao reiniciar**



A menos que os dados do HOME do host sejam explicitamente apagados, toda vez que o contentor reinicia, desde que o nome do contentor permaneça o mesmo, os dados anteriores do HOME são mapeados automaticamente para o novo contentor. Isso preserva configurações como:


- Configurações do desktop (como papel de parede e temas)
- Software do x-cmd e do proot-apps instalado



### Evitar conflitos e confusões



A mesma série de combinações de sistema/desktop usa a mesma série de portas e nomes de contentor, garantindo que os dados de configuração de sistemas/desktops diferentes não sejam misturados dentro de um único diretório HOME.



### Software proot-apps



O proot-apps é um gestor de software de desktop em contentor fornecido pela LinuxServer.



Assim como no x-cmd, o software é instalado dentro do espaço do utilizador, eliminando a necessidade de privilégios e de modificações em dependências globais. O software persiste no carregamento posterior do mesmo diretório HOME. A principal desvantagem é o tamanho considerável do software, devido à tecnologia proot subjacente.



Estamos ativamente explorando e melhorando as tecnologias relacionadas e planeamos oferecer um suporte mais abrangente no futuro.



## Outros problemas



### Principais preocupações de experiência de uso com desktops remotos



Para que uma solução de desktop em contentor seja eficaz, ela precisa de lidar com dois desafios importantes, que o kasm resolve muito bem:


1. Suporte ao método de entrada chinês – usar o método de entrada local é crucial.
2. Reprodução de vídeo
3. Reprodução de áudio



Problema 1: descobri a necessidade de ativar isso nas configurações durante o feriado de 1º de outubro.



Problema 3: não encontrei uma solução dentro da versão do kasm, embora ativar o áudio seja direto na imagem do webtop.





### Motivos para não usar a imagem do kasm:


- A estratégia de desenvolvimento priorizou o módulo kasm, com o desenvolvimento do webtop vindo depois.
- A imagem do kasm pressupõe um ambiente de servidor remoto, exigindo por defeito configuração de certificado, HTTPS e palavra-passe. O x-cmd, no entanto, é voltado à execução local para testes, sandbox e desenvolvimento.
- A imagem do webtop ajusta-se melhor a esse modelo de uso local. Além disso, o autor do webtop está a abordar os desafios de instalação de software de desktop (presentes em ambos os projetos) usando o proot-apps.
- O módulo kasm não está incluído na versão pública do x-cmd. Os planos futuros de desenvolvimento e lançamento do kasm terão um foco diferente.



## Planos futuros


- Instalação automática da versão local do x-cmd na inicialização do contentor.
- Adição dos subcomandos `clone` e `backup`.
- Funcionalidade segura de partilha de desktop local.
- Mais opções de personalização.
- Otimização do uso de armazenamento do proot-apps.
- Suporte para gerar ficheiros Docker Compose.
- Possível implementação de uma solução de servidor Webtop.



Esta versão oferece uma explicação mais clara dos recursos, das políticas de segurança, dos métodos de instalação de software e dos planos futuros do módulo Webtop, junto com conselhos práticos e orientados à experiência de uso.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop --init](/pt-pt/mod/webtop/--init.md) | Inicializar a configuração usando um formulário interativo |
| [x webtop --cfg](/pt-pt/mod/webtop/--cfg.md) | Gestão de configuração |
| [x webtop --cur](/pt-pt/mod/webtop/--cur.md) | A configuração do webtop que gere a sessão atual |
| [x webtop ls](/pt-pt/mod/webtop/ls.md) | Listar as imagens disponíveis no webtop |
| [x webtop open](/pt-pt/mod/webtop/open.md) | Abre o ambiente de trabalho do contentor webtop no teu navegador ou visita o site de recursos correspondente |
| [x webtop home](/pt-pt/mod/webtop/home.md) | Gestão do mapeamento do diretório HOME para o contentor webtop |
| [x webtop image](/pt-pt/mod/webtop/image.md) | Gestão da imagem webtop |
| [x webtop container](/pt-pt/mod/webtop/container.md) | Gerir o contentor webtop |
| [x webtop run](/pt-pt/mod/webtop/run.md) | Criar e executar um novo contentor a partir de uma imagem webtop |
| [x webtop ps](/pt-pt/mod/webtop/ps.md) | Listar todos os contentores webtop |
| [x webtop stop](/pt-pt/mod/webtop/stop.md) | Parar o contentor webtop |
| [x webtop restart](/pt-pt/mod/webtop/restart.md) | Reiniciar o contentor Webtop. |
| [x webtop start](/pt-pt/mod/webtop/start.md) | Iniciar o contentor Webtop parado. |
| [x webtop rm](/pt-pt/mod/webtop/rm.md) | Remover o contentor webtop |
| [x webtop pause](/pt-pt/mod/webtop/pause.md) | Pausar todos os processos no contentor webtop |
| [x webtop unpause](/pt-pt/mod/webtop/unpause.md) | Retomar os processos no contentor webtop |
| [x webtop bash](/pt-pt/mod/webtop/bash.md) | Entrar no contentor webtop e abrir uma sessão bash |
| [x webtop all](/pt-pt/mod/webtop/all.md) | Gere todos os contentores webtop com um clique |
