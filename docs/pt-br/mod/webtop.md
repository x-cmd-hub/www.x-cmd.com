---
url: /pt-br/mod/webtop.md
---
# x webtop

O módulo webtop é um wrapper baseado em comandos do Docker que oferece recursos avançados de gerenciamento para a imagem linuxserver/webtop. Ele tem como objetivo simplificar a forma como os usuários interagem e gerenciam a imagem linuxserver/webtop.

linuxserver/webtop é uma série de imagens Docker baseadas em Linux, criadas e mantidas pela comunidade linuxserver.io, permitindo que os usuários acessem o ambiente de desktop do contêiner por meio do navegador de forma contínua.


::: tip
- O ambiente interativo tem um alias padrão definido como `alias xwt='x webtop'`.
- O nome de usuário do administrador dentro do contêiner webtop é "abc" e, por padrão, o uso de privilégios sudo não exige senha.
- Por padrão, o contêiner permite acesso apenas de localhost e outros hosts não podem acessá-lo diretamente via `http://<IP>:<PORT>`.
- Documentação do linuxServer.io/webtop: https://docs.linuxserver.io/images/docker-webtop/
:::


## Exemplo

Criar um contêiner de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop run ubuntu-kde
```

Criar um contêiner de sistema desktop arch-xfce a partir de uma imagem webtop

```sh
x webtop run arch-xfce
```

Listar todos os contêineres webtop

```sh
x webtop ps
```

Abra o ambiente de desktop do contêiner webtop no seu navegador

```sh
x webtop open
```

Entrar no contêiner x-webtop-40000 e abrir uma sessão bash

```sh
x webtop bash x-webtop-40000
```

Parar o contêiner x-webtop-40000

```sh
x webtop stop x-webtop-40000
```

Excluir o mapeamento do diretório HOME do contêiner x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

Remover forçadamente todos os contêineres webtop

```sh
x webtop container rmfa
```

Inicialize a configuração do módulo webtop.

```sh
x webtop init
```
# Introdução ao módulo Webtop



O módulo Webtop simplifica a implantação e o uso do Webtop ao integrar a solução de desktop Linux remoto de código aberto, Kasm, com a imagem de contêiner `linuxserver/webtop` fornecida pela LinuxServer.



Este módulo foi otimizado especificamente para usuários chineses, coreanos e japoneses e oferece recursos aprimorados para uma experiência de uso melhor.



## Casos de uso pensados


- Experimente com facilidade várias distribuições Linux e ambientes de desktop localmente.
- Use o navegador como principal ferramenta de trabalho dentro de um ambiente de desktop em contêiner.



## Limites



Devido às críticas recentes, quero estabelecer algumas expectativas realistas para evitar mal-entendidos.


- Este é um sistema de desktop instalado dentro de um contêiner, então naturalmente ele difere de uma distribuição de desktop Linux instalada em uma máquina virtual ou física.
- Por causa das restrições de segurança do contêiner sobre o sistema hospedeiro, snap, flatpak e AppImage não funcionam. No entanto, você ainda pode instalar software de desktop pelo gerenciador de pacotes do sistema. A comunidade do webtop também está explorando o proot-app como solução, sobre o que falo mais adiante.
- O software instalado não oferece a mesma experiência refinada de aplicativos nativos no hospedeiro. No entanto, ao aumentar a qualidade do stream para lossless e com as melhorias interativas do kasm, chega-se bem perto.



Diante dessas limitações, o valor do webtop é um tanto restrito para o meu fluxo de trabalho atual, centrado na linha de comando, embora cada contêiner use apenas 750MB-1GB de RAM e praticamente nenhum impacto de CPU/energia quando ocioso.



No entanto, as imagens do webtop oferecem alguns benefícios:


- Elas oferecem uma alternativa sem linha de comando para usuários que usam contêineres como ambientes de desenvolvimento, mesmo com ferramentas como os container workspaces do VS Code.
- São úteis para quem precisa manter páginas web abertas.
- Permitem encapsular um fluxo de trabalho específico, envolvendo páginas web e aplicativos locais, dentro de um desktop em contêiner, facilmente pausado quando não está em uso.
- Desenvolvedores podem depurar aplicativos diretamente no navegador do desktop em contêiner usando localhost.



Se você descobrir outros usos interessantes, compartilhe conosco nas Discussions do GitHub, no Bilibili ou no YouTube.





## Principais recursos


- **Operação simplificada:** a biblioteca de scripts do x-cmd oferece TUI interativo e completion de comandos, aprimorando a experiência de uso.
- **Detecção de locale** a configuração automática de idioma é feita na inicialização do contêiner, utilizando os valores definidos nas variáveis de ambiente.
- **Múltiplas distribuições e ambientes de desktop:** explore facilmente diferentes distribuições Linux e ambientes de desktop.
- **Abordagem centrada no navegador:** otimizado para cenários de uso em que o navegador é a principal ferramenta dentro do desktop em contêiner.
- **Ajuste fino da imagem**: este recurso fornece scripts que permitem modificar a imagem base, reduzindo assim o tempo de inicialização de cada execução seguinte.



## Segurança



Por padrão, o módulo Webtop só permite acesso a partir do localhost. Isso significa que outros hosts não conseguem acessar diretamente o desktop em contêiner via `http://<IP>:<PORT>`. Portanto, para facilitar o uso, definir uma senha de contêiner não é obrigatório por padrão.



**Se você precisar restringir o acesso para outros usuários, use a opção `--password {password}` para definir uma senha.**



## Instalando software de desktop adicional dentro do contêiner



Para proteger a segurança do sistema hospedeiro, o contêiner Webtop opera com permissões restritas. Gerenciadores de aplicativos como Flathub, Snap e AppImage não funcionam corretamente.



O software pode ser instalado pelos seguintes métodos:


- **Gerenciador de pacotes do sistema:** use o gerenciador de pacotes embutido no sistema, por exemplo, `apt install flameshot`.
- **proot-apps (experimental):** a ferramenta [proot-apps](https://github.com/linuxserver/proot-apps) fornecida pela LinuxServer permite instalar mais aplicativos. No entanto, esse método consome bastante espaço em disco. Melhorias e um suporte mais abrangente estão planejados para o futuro.





## Dicas importantes de uso do KASM



O conteúdo acima tem imagens de demonstração correspondentes, consulte as imagens/vídeos de demonstração no início deste artigo.



### Melhorando a qualidade da imagem



O `stream quality` padrão é definido como `medium`. No entanto, como o webtop roda diretamente no host local, as considerações de banda são menos críticas. Recomenda-se aumentar a qualidade para `extreme` ou até `lossless`.



### Habilitando o áudio


- O KASM oferece suporte a sincronização de áudio de alta qualidade.
- Clique na barra lateral de configurações do KASM, à esquerda.
- Três ícones aparecerão centralizados no topo da tela. O ícone do meio habilita o som e o terceiro habilita o microfone.



### (Para usuários chineses, japoneses e coreanos) Método de entrada


- A melhor configuração de método de entrada costuma ser o método de entrada do ambiente hospedeiro.
- Abra a barra lateral de configurações do KASM, à esquerda.
- Encontre "IME input mode" e clique para habilitar. Agora você pode usar diretamente o método de entrada do seu ambiente hospedeiro dentro do desktop remoto.



### Usando o PWA do navegador Chrome


- O KASM oferece suporte à funcionalidade de PWA (Progressive Web App). Usar esse recurso oferece uma experiência de uso próxima à de aplicativos de desktop nativos.
- Ao abrir a página, um ícone aparece no lado direito da barra de endereço. Passar o mouse sobre ele exibe uma dica como "Install `40000-ubuntu-kde`".
- Clique para instalar o aplicativo PWA. Depois disso, o aplicativo pode abrir diretamente os aplicativos do contêiner.
- No macOS, o comando `x webtop open` atual tentará abrir primeiro o PWA. Se falhar, ele recorre à abertura no navegador. Planejamos estender esse comportamento ao Linux e ao Windows.



### Além de parar: usando pausar


- Quando alguns contêineres não estão em uso, você pode escolher `stop` neles para reduzir o uso de CPU e memória. Repare que, depois de parar, todas as páginas web e aplicativos abertos dentro do desktop serão fechados.
- Como alternativa, você pode usar `pause`. Na próxima vez que você fizer `unpause`, suas páginas web e aplicativos abertos serão preservados.
- Pausar libera o uso de CPU, mas pode não liberar a memória do contêiner. No entanto, o gerenciamento de memória do Linux moderno é cada vez mais eficiente, e a memória inativa pode ser trocada ou compactada. Portanto, os usuários podem escolher entre parar e pausar conforme o cenário e os recursos de hardware.



Pessoalmente, por alternar com frequência entre tarefas de desenvolvimento, deixei três contêineres webtop rodando em segundo plano por duas semanas sem perceber. Não notei nenhum impacto relevante na CPU, na memória, na autonomia da bateria ou na geração de calor durante esse período — embora seja possível que eu simplesmente não seja muito sensível a essas coisas.



## Para usuários avançados: gerenciando o diretório HOME do contêiner



**TLDR**:



Supondo que você inicie o contêiner chamado `40000-ubuntu-kde`:


- usar `x webtop rm x-webtop-40000` ou `docker rm x-webtop-40000` remove apenas o contêiner em si. Isso não remove o diretório home do contêiner (`/config`). Isso ocorre porque o módulo webtop cria um diretório na sua máquina hospedeira e o mapeia para `/config` dentro do contêiner quando ele inicia.
- Para acessar esse diretório, você pode usar a opção interativa `x webtop home cd`, disponível dentro de `x webtop ps`.
- Como alternativa, você pode aprender mais sobre o gerenciamento do diretório home com `x webtop home -h`. Planejamos adicionar recursos como backup e clonagem no futuro. Até lá, você pode gerenciar esse diretório como qualquer outra pasta do seu sistema — fazer backup, personalizar ou clonar conforme precisar.



Para fazer backup ou clonar agora o diretório home do contêiner, você precisa entender como mapeamos as portas, os nomes dos contêineres e os dados do diretório home. Mais detalhes a seguir.



Entender nosso design de mapeamento de portas, nomes de contêiner e diretório HOME é necessário para fazer backup ou clonar o diretório HOME do ambiente do contêiner.



### Convenções de porta e nomenclatura de contêineres



O módulo Webtop introduz uma convenção em que cada combinação de sistema e desktop tem um prefixo de porta fixo:



Por exemplo:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Supondo que um usuário inicie no máximo 10 desktops em contêiner locais simultaneamente:


- O primeiro contêiner ubuntu-kde exporta a porta kasm como `40000`, o segundo usa `40010` e assim por diante.
- A primeira instância debian-mate exporta a porta kasm como `41100`, a segunda usa `41110` e assim por diante.



Reservamos nove portas para o mapeamento de cada contêiner.



**Os contêineres são nomeados `x-webtop-<PORT>`**, enquanto o nome padrão da aba web ou do PWA será `<PORT>-<OS>-<DESKTOP>`.



Por exemplo, um contêiner chamado `x-webtop-40000` teria uma aba correspondente chamada `40000-ubuntu-kde`.



Como os usuários normalmente ficam com uma única combinação de SO-DESKTOP, eles memorizam o padrão rapidamente depois de alguns usos. Embora essa abordagem sacrifique um pouco de flexibilidade, ela elimina a chatice de nomear coisas toda vez. Estamos pensando em formas de incluir rótulos personalizados mais adiante.





### Design de persistência do diretório HOME


- **Mapeamento padrão:** o diretório HOME do contêiner (`$HOME`) é mapeado automaticamente para `/config` no sistema de arquivos do host.
- **UID e GID consistentes:** o UID e o GID do usuário do contêiner são mantidos consistentes com o do host, garantindo permissões de arquivo corretas.



**Nenhuma perda de dados do diretório HOME ao reiniciar**



A menos que os dados do HOME do host sejam explicitamente apagados, toda vez que o contêiner reinicia, desde que o nome do contêiner permaneça o mesmo, os dados anteriores do HOME são mapeados automaticamente para o novo contêiner. Isso preserva configurações como:


- Configurações do desktop (como papel de parede e temas)
- Software do x-cmd e do proot-apps instalado



### Evitando conflitos e confusões



A mesma série de combinações de sistema/desktop usa a mesma série de portas e nomes de contêiner, garantindo que os dados de configuração de sistemas/desktops diferentes não sejam misturados dentro de um único diretório HOME.



### Software proot-apps



O proot-apps é um gerenciador de software de desktop em contêiner fornecido pela LinuxServer.



Assim como no x-cmd, o software é instalado dentro do espaço do usuário, eliminando a necessidade de privilégios e de modificações em dependências globais. O software persiste no carregamento posterior do mesmo diretório HOME. A principal desvantagem é o tamanho considerável do software, devido à tecnologia proot subjacente.



Estamos ativamente explorando e melhorando as tecnologias relacionadas e planejamos oferecer um suporte mais abrangente no futuro.



## Outros problemas



### Principais preocupações de experiência de uso com desktops remotos



Para que uma solução de desktop em contêiner seja eficaz, ela precisa lidar com dois desafios importantes, que o kasm resolve muito bem:


1. Suporte ao método de entrada chinês – usar o método de entrada local é crucial.
2. Reprodução de vídeo
3. Reprodução de áudio



Problema 1: descobri a necessidade de ativar isso nas configurações durante o feriado de 1º de outubro.



Problema 3: não encontrei uma solução dentro da versão do kasm, embora habilitar o áudio seja direto na imagem do webtop.





### Motivos para não usar a imagem do kasm:


- A estratégia de desenvolvimento priorizou o módulo kasm, com o desenvolvimento do webtop vindo depois.
- A imagem do kasm pressupõe um ambiente de servidor remoto, exigindo por padrão configuração de certificado, HTTPS e senha. O x-cmd, no entanto, é voltado à execução local para testes, sandbox e desenvolvimento.
- A imagem do webtop se ajusta melhor a esse modelo de uso local. Além disso, o autor do webtop está abordando os desafios de instalação de software de desktop (presentes em ambos os projetos) usando o proot-apps.
- O módulo kasm não está incluído na versão pública do x-cmd. Os planos futuros de desenvolvimento e lançamento do kasm terão um foco diferente.



## Planos futuros


- Instalação automática da versão local do x-cmd na inicialização do contêiner.
- Adição dos subcomandos `clone` e `backup`.
- Funcionalidade segura de compartilhamento de desktop local.
- Mais opções de personalização.
- Otimização do uso de armazenamento do proot-apps.
- Suporte para gerar arquivos Docker Compose.
- Possível implementação de uma solução de servidor Webtop.



Esta versão oferece uma explicação mais clara dos recursos, das políticas de segurança, dos métodos de instalação de software e dos planos futuros do módulo Webtop, junto com conselhos práticos e orientados à experiência de uso.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop --init](/pt-br/mod/webtop/--init.md) | Inicializar a configuração usando um formulário interativo |
| [x webtop --cfg](/pt-br/mod/webtop/--cfg.md) | Gerenciamento de configuração |
| [x webtop --cur](/pt-br/mod/webtop/--cur.md) | A configuração do webtop que gerencia a sessão atual |
| [x webtop ls](/pt-br/mod/webtop/ls.md) | Listar as imagens disponíveis no webtop |
| [x webtop open](/pt-br/mod/webtop/open.md) | Abra a área de trabalho do contêiner webtop no seu navegador ou visite o site de recursos correspondente |
| [x webtop home](/pt-br/mod/webtop/home.md) | Gerenciamento do mapeamento do diretório HOME para o contêiner webtop |
| [x webtop image](/pt-br/mod/webtop/image.md) | Gerenciamento da imagem webtop |
| [x webtop container](/pt-br/mod/webtop/container.md) | Gerenciar o contêiner webtop |
| [x webtop run](/pt-br/mod/webtop/run.md) | Criar e executar um novo contêiner a partir de uma imagem webtop |
| [x webtop ps](/pt-br/mod/webtop/ps.md) | Listar todos os contêineres webtop |
| [x webtop stop](/pt-br/mod/webtop/stop.md) | Parar o contêiner webtop |
| [x webtop restart](/pt-br/mod/webtop/restart.md) | Reiniciar o contêiner Webtop. |
| [x webtop start](/pt-br/mod/webtop/start.md) | Iniciar o contêiner Webtop parado. |
| [x webtop rm](/pt-br/mod/webtop/rm.md) | Remover o contêiner webtop |
| [x webtop pause](/pt-br/mod/webtop/pause.md) | Pausar todos os processos no contêiner webtop |
| [x webtop unpause](/pt-br/mod/webtop/unpause.md) | Retomar os processos no contêiner webtop |
| [x webtop bash](/pt-br/mod/webtop/bash.md) | Entrar no contêiner webtop e abrir uma sessão bash |
| [x webtop all](/pt-br/mod/webtop/all.md) | Gerencie todos os contêineres webtop com um clique |
