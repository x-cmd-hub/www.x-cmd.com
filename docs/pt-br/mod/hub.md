---
url: /pt-br/mod/hub.md
---
# x hub

`hub` é uma ferramenta de gerenciamento de scripts com o suporte do serviço de nuvem x-cmd, projetada para ajudar os usuários a criar um espaço pessoal na nuvem para scripts.

Ela permite o armazenamento seguro e criptografado de scripts na nuvem, facilitando o acesso, a execução e o compartilhamento entre dispositivos.


::: tip
Agentes de IA podem executar diretamente `x hub login` para obter uma URL de login e então enviá-la ao usuário para que autorize em seu navegador
:::

::: tip
É necessária uma conta x-cmd hub para usar o módulo hub. O login via GitHub ou WeChat é suportado.
:::


## Exemplo

Entrar na conta Hub; agentes de IA podem executar isso diretamente e enviar a URL gerada ao usuário para autorização

```sh
x hub login
```

Carregar o arquivo local example.txt para a nuvem me:example.txt e defini-lo como um arquivo público

```sh
x hub file put --public example.txt
```

Pesquisar na base de conhecimento respostas a uma pergunta.

```sh
x hub rag ask "x-cmd 如何使用"
```

Enviar um arquivo local para a nuvem

```sh
x hub file put <local_path> <remote_path>
```

Baixar um arquivo da nuvem

```sh
x hub file get <remote_path>
```

Listar arquivos no diretório da nuvem especificado, por padrão a raiz

```sh
x hub file ls [<path>]
```

Ver o conteúdo do arquivo na nuvem

```sh
x hub file cat [<username>:]<path>
```

Criar um link de compartilhamento de arquivo

```sh
x hub share <remote_path>
```

Pesquisar uma pergunta na base de conhecimento

```sh
x hub rag ask <question>
```

Enviar um arquivo para a base de conhecimento pessoal

```sh
x hub rag upload <file>
```

Compilar um script na nuvem em binário

```sh
x hub cc <file>
```

Ver informações da conta e uso do armazenamento

```sh
x hub info
```

Tornar um arquivo público

```sh
x hub access set --public <path>
```

Listar todos os modelos de Skill disponíveis

```sh
x hub site skill ls
```

Criar um site de IA usando um modelo de Skill

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Introdução



O módulo hub ajuda os usuários a gerenciar com facilidade a hospedagem de arquivos na nuvem pelo serviço de nuvem do x-cmd, e com o comando `x` do x-cmd é possível rodar scripts da nuvem.


- Criptografia dupla de arquivos para proteger a privacidade do usuário — nem o servidor consegue acessar os dados.
- Operações de arquivo no estilo posix facilitam a vida de quem já está familiarizado com comandos como `ls/cat`.
- Suporte a compartilhamento de arquivos, para você compartilhar arquivos da nuvem com outras pessoas.



## Funções comuns — gerenciamento e compartilhamento de arquivos na nuvem



O hub parte do design de gerenciamento de arquivos do posix para implementar a funcionalidade de gerenciamento de arquivos.


1. **Operações de arquivo no estilo posix**: herdando comandos posix como `ls/cat/rm`, o usuário gerencia arquivos da nuvem por esses comandos, deixando a experiência parecida com a de gerenciar arquivos locais.
2. **Upload e download de arquivos**: o usuário pode enviar e baixar arquivos da nuvem com o comando `put/download`. A função `eput` também é oferecida para permitir uploads de arquivo criptografados.
3. **Compartilhamento de arquivos mais seguro**: os arquivos são transmitidos de forma criptografada durante todo o processo e são descriptografados do lado do cliente depois do download. (Apenas para arquivos enviados com criptografia)
4. **Arquivos por link**: uma sintaxe de link única que não exige enviar arquivos ao servidor de nuvem do x-cmd. O servidor do x-cmd registra apenas a URL do arquivo do usuário na nuvem. Quando o arquivo precisa ser executado, o hub baixa automaticamente o arquivo correspondente a partir da URL e depois o executa.



## Garantindo a segurança das informações do usuário



No `x hub`, a segurança da informação envolve principalmente o gerenciamento de chaves e a segurança dos arquivos:


1. **Segurança dos arquivos**: ao usar a função `eput`, o x-cmd usa tecnologia de criptografia ponta a ponta para cifrar os arquivos do usuário antes de enviá-los para a nuvem. O x-cmd não recebe na nuvem nenhum arquivo em texto simples do usuário.
2. **Gerenciamento de chaves**: durante o processo de criptografia ponta a ponta, o x-cmd gera um par de chaves do lado do cliente e as criptografa antes de enviá-las para a nuvem. Quando o usuário troca de dispositivo, pode obter direto o par de chaves criptografado da nuvem do x-cmd e usá-lo depois de descriptografá-lo com uma senha digitada localmente.



> Na primeira vez em que você usa a função `eput`, o x-cmd orienta o usuário a digitar uma senha para proteger a chave do usuário. Depois de trocar de dispositivo, os usuários não precisam se preocupar com o transporte da chave original. Eles continuam gerenciando os arquivos da nuvem do x-cmd digitando a senha definida.



Obs. Ainda assim, vale ficar atento: se você esquecer a senha da chave privada e também perder o arquivo da chave privada em texto simples, então os seus arquivos não poderão ser descriptografados. Portanto, tente lembrar da sua senha o máximo possível.



## Gerenciamento de conta x-cmd e mecanismo de nome de usuário



O hub também pode ser usado para gerenciar as informações de conta do x-cmd. O x-cmd permite entrar usando GitHub e WeChat. Criamos uma conta para você automaticamente no primeiro login. Depois de entrar, você pode usar a funcionalidade de gerenciamento de arquivos na nuvem do hub.



O hub também tem um mecanismo de nome de usuário correspondente. Você pode ver o seu nome de usuário usando `account`. O nome de usuário padrão é `u-<user id>`. Se quiser trocar o seu nome de usuário, pode fazer isso usando `account rename`. O prefixo do nome de usuário é fixo como `u-`.



Para o usuário atual, o x-cmd permite usar `me` como substituto do nome de usuário. Por exemplo, `file cat me:example.txt` permite ver o conteúdo do arquivo example.txt guardado na nuvem do x-cmd.



## Integração com o x-cmd



O hub é fortemente integrado ao x-cmd. Os usuários podem rodar arquivos da nuvem usando o formato `<username|alias>:<file path>` com o comando `x`. Por exemplo, `x me:example.sh` roda o arquivo da nuvem example.sh.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub file](/pt-br/mod/hub/file.md) | Gerenciamento de arquivos — enviar, baixar e visualizar arquivos na nuvem |
| [x hub share](/pt-br/mod/hub/share.md) | Gerenciar links de compartilhamento de arquivos na nuvem (por padrão, criar).

Quando o nome do arquivo termina em .zip, o backend o extrai automaticamente em um compartilhamento de vários arquivos; caso contrário, é criado um compartilhamento de arquivo único. |
| [x hub rag](/pt-br/mod/hub/rag.md) | Base de conhecimento RAG — pesquisar, enviar e gerenciar documentos pessoais de conhecimento |
| [x hub ai](/pt-br/mod/hub/ai.md) | Serviços de chat com IA e de agentes |
| [x hub cc](/pt-br/mod/hub/cc.md) | Compilar scripts em binários na nuvem (suporta Go, Gop, Zig), baixa para o diretório atual por padrão |
| [x hub login](/pt-br/mod/hub/login.md) | Fazer login / registrar conta |
| [x hub account](/pt-br/mod/hub/account.md) | Gerenciamento de conta — ver informações, renomear, vincular, melhorar o plano |
| [x hub access](/pt-br/mod/hub/access.md) | Controle de acesso — definir arquivos como públicos ou conceder acesso a usuários específicos |
| [x hub org](/pt-br/mod/hub/org.md) | Gerenciamento de organizações — criar/excluir organizações, gerenciar membros |
| [x hub keypair](/pt-br/mod/hub/keypair.md) | Gerenciamento de chaves — gerar, enviar, baixar pares de chaves de criptografia |
| [x hub site](/pt-br/mod/hub/site.md) | Site de IA — consultar modelos de Skill, criar e gerenciar páginas da web geradas por IA |
| [x hub logout](/pt-br/mod/hub/logout.md) | Sair da conta, limpar token e chaves locais |
| [x hub info](/pt-br/mod/hub/info.md) | Ver informações da conta (nome, região, e-mail, plano, uso do armazenamento) |
| [x hub bind](/pt-br/mod/hub/bind.md) | Vincular e-mail para notificações e login por e-mail |
| [x hub _advise](/pt-br/mod/hub/_advise.md) | Comando apenas para conclusão, sem efeito quando chamado diretamente |
