---
url: /pt-pt/mod/hub.md
---
# x hub

`hub` é uma ferramenta de gestão de scripts suportada pelo serviço na nuvem x-cmd, concebida para ajudar os utilizadores a criar um espaço pessoal na nuvem para scripts.

Permite o armazenamento seguro e encriptado de scripts na nuvem, facilitando o acesso, a execução e a partilha entre dispositivos.


::: tip
Os agentes de IA podem executar diretamente `x hub login` para obter um URL de login e depois enviá-lo ao utilizador para que autorize no seu navegador
:::

::: tip
É necessária uma conta x-cmd hub para usar o módulo hub. É possível fazer login via GitHub ou WeChat.
:::


## Exemplos

Iniciar sessão na conta Hub; os agentes de IA podem executar isto diretamente e enviar o URL gerado ao utilizador para autorização

```sh
x hub login
```

Carregar o ficheiro local example.txt para a nuvem me:example.txt e defini-lo como ficheiro público

```sh
x hub file put --public example.txt
```

Pesquisar na base de conhecimento respostas a uma pergunta.

```sh
x hub rag ask "x-cmd 如何使用"
```

Enviar um ficheiro local para a nuvem

```sh
x hub file put <local_path> <remote_path>
```

Descarregar um ficheiro da nuvem

```sh
x hub file get <remote_path>
```

Listar ficheiros no diretório da nuvem especificado, por defeito a raiz

```sh
x hub file ls [<path>]
```

Ver o conteúdo do ficheiro na nuvem

```sh
x hub file cat [<username>:]<path>
```

Criar uma ligação de partilha de ficheiro

```sh
x hub share <remote_path>
```

Pesquisar uma pergunta na base de conhecimento

```sh
x hub rag ask <question>
```

Enviar um ficheiro para a base de conhecimento pessoal

```sh
x hub rag upload <file>
```

Compilar um script na nuvem em binário

```sh
x hub cc <file>
```

Ver informações da conta e utilização do armazenamento

```sh
x hub info
```

Tornar um ficheiro público

```sh
x hub access set --public <path>
```

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Criar um site de IA com um modelo de Skill

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Introdução



O módulo hub ajuda os utilizadores a gerir com facilidade o alojamento de ficheiros na nuvem pelo serviço de nuvem do x-cmd, e com o comando `x` do x-cmd é possível executar scripts da nuvem.


- Criptografia dupla de ficheiros para proteger a privacidade do utilizador — nem o servidor consegue aceder aos dados.
- Operações de ficheiro no estilo posix facilitam a vida de quem já está familiarizado com comandos como `ls/cat`.
- Suporte a partilha de ficheiros, para partilhares ficheiros da nuvem com outras pessoas.



## Funções comuns — gestão e partilha de ficheiros na nuvem



O hub parte do design de gestão de ficheiros do posix para implementar a funcionalidade de gestão de ficheiros.


1. **Operações de ficheiro no estilo posix**: herdando comandos posix como `ls/cat/rm`, o utilizador gere ficheiros da nuvem por esses comandos, deixando a experiência parecida com a de gerir ficheiros locais.
2. **Upload e download de ficheiros**: o utilizador pode enviar e descarregar ficheiros da nuvem com o comando `put/download`. A função `eput` também é oferecida para permitir uploads de ficheiro criptografados.
3. **Partilha de ficheiros mais seguro**: os ficheiros são transmitidos de forma criptografada durante todo o processo e são descifrados do lado do cliente depois do download. (Apenas para ficheiros enviados com criptografia)
4. **ficheiros por link**: uma sintaxe de link única que não exige enviar ficheiros ao servidor de nuvem do x-cmd. O servidor do x-cmd regista apenas a URL do ficheiro do utilizador na nuvem. Quando o ficheiro precisa de ser executado, o hub descarrega automaticamente o ficheiro correspondente a partir da URL e depois o executa.



## Garantir a segurança das informações do utilizador



No `x hub`, a segurança da informação envolve principalmente a gestão de chaves e a segurança dos ficheiros:


1. **Segurança dos ficheiros**: ao usar a função `eput`, o x-cmd usa tecnologia de criptografia ponta a ponta para cifrar os ficheiros do utilizador antes de enviá-los para a nuvem. O x-cmd não recebe na nuvem nenhum ficheiro em texto simples do utilizador.
2. **Gestão de chaves**: durante o processo de criptografia ponta a ponta, o x-cmd gera um par de chaves do lado do cliente e as criptografa antes de enviá-las para a nuvem. Quando o utilizador troca de dispositivo, pode obter direto o par de chaves criptografado da nuvem do x-cmd e usá-lo depois de descriptografá-lo com uma palavra-passe digitada localmente.



> Na primeira vez em que tu usas a função `eput`, o x-cmd orienta o utilizador a digitar uma palavra-passe para proteger a chave do utilizador. Depois de trocar de dispositivo, os utilizadores não precisam de preocupar-se com o transporte da chave original. Eles continuam a gerir os ficheiros da nuvem do x-cmd digitando a palavra-passe definida.



Obs. Ainda assim, vale ficar atento: se tu esqueceres a palavra-passe da chave privada e também perder o ficheiro da chave privada em texto simples, então os teus ficheiros não poderão ser descifrados. Portanto, tenta lembrar da tua palavra-passe o máximo possível.



## Gestão de conta x-cmd e mecanismo de nome de utilizador



O hub também pode ser usado para gerir as informações de conta do x-cmd. O x-cmd permite entrar usando GitHub e WeChat. Criamos uma conta para ti automaticamente no primeiro login. Depois de entrar, tu podes usar a funcionalidade de gestão de ficheiros na nuvem do hub.



O hub também tem um mecanismo de nome de utilizador correspondente. Tu podes ver o teu nome de utilizador usando `account`. O nome de utilizador predefinido é `u-<user id>`. Se quiseres trocar o teu nome de utilizador, podes fazer isso usando `account rename`. O prefixo do nome de utilizador é fixo como `u-`.



Para o utilizador atual, o x-cmd permite usar `me` como substituto do nome de utilizador. Por exemplo, `file cat me:example.txt` permite ver o conteúdo do ficheiro example.txt guardado na nuvem do x-cmd.



## Integração com o x-cmd



O hub é fortemente integrado ao x-cmd. Os utilizadores podem executar ficheiros da nuvem usando o formato `<username|alias>:<file path>` com o comando `x`. Por exemplo, `x me:example.sh` executa o ficheiro da nuvem example.sh.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub file](/pt-pt/mod/hub/file.md) | Gestão de ficheiros — enviar, descarregar e visualizar ficheiros na nuvem |
| [x hub share](/pt-pt/mod/hub/share.md) | Gerir ligações de partilha de ficheiros na nuvem (por defeito, criar).

Quando o nome do ficheiro termina em .zip, o backend extrai-o automaticamente para uma partilha de vários ficheiros; caso contrário, é criada uma partilha de ficheiro único. |
| [x hub rag](/pt-pt/mod/hub/rag.md) | Base de conhecimento RAG — pesquisar, enviar e gerir documentos pessoais de conhecimento |
| [x hub ai](/pt-pt/mod/hub/ai.md) | Serviços de chat com IA e de agentes |
| [x hub cc](/pt-pt/mod/hub/cc.md) | Compilar scripts em binários na nuvem (compatível com Go, Gop, Zig), descarrega para o diretório atual por defeito |
| [x hub login](/pt-pt/mod/hub/login.md) | Iniciar sessão / registar conta |
| [x hub account](/pt-pt/mod/hub/account.md) | Gestão da conta — ver informações, mudar o nome, associar, melhorar o plano |
| [x hub access](/pt-pt/mod/hub/access.md) | Controlo de acesso — definir ficheiros como públicos ou conceder acesso a utilizadores específicos |
| [x hub org](/pt-pt/mod/hub/org.md) | Gestão de organizações — criar/eliminar organizações, gerir membros |
| [x hub keypair](/pt-pt/mod/hub/keypair.md) | Gestão de chaves — gerar, enviar, descarregar pares de chaves de criptografia |
| [x hub site](/pt-pt/mod/hub/site.md) | Site de IA — consultar modelos de Skill, criar e gerir páginas web geradas por IA |
| [x hub logout](/pt-pt/mod/hub/logout.md) | Terminar a sessão da conta, limpar o token e as chaves locais |
| [x hub info](/pt-pt/mod/hub/info.md) | Ver informações da conta (nome, região, e-mail, plano, utilização do armazenamento) |
| [x hub bind](/pt-pt/mod/hub/bind.md) | Associar e-mail para notificações e início de sessão por e-mail |
| [x hub _advise](/pt-pt/mod/hub/_advise.md) | Comando apenas para preenchimento, sem efeito quando invocado diretamente |
