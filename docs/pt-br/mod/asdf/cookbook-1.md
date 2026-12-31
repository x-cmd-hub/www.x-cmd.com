---
url: /pt-br/mod/asdf/cookbook-1.md
---

# x asdf - Domine ambientes multiversão com facilidade

Como apreciador de CLI, você já teve dificuldade para gerenciar versões diferentes de linguagens e ferramentas de desenvolvimento entre projetos? Ruby, Node.js, Python, Java... Cada projeto pode ter seus próprios requisitos de versão. A troca e a configuração manuais não são só cansativas, como também propensas a erros. Agora, com o `x asdf`, tudo isso fica simples!

O `asdf` em si é um gerenciador de versões poderoso e extensível, e o módulo `asdf` do x-cmd se apoia nele com refinamentos e aprimoramentos cuidadosos, buscando oferecer uma experiência de linha de comando mais fluida e intuitiva. Adeus aos comandos longos e à configuração complexa. Deixe o `x asdf` ser seu assistente capaz para gerenciar ambientes de desenvolvimento!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Exploração interativa: seu gerenciador de softwares pessoal

Na primeira vez que você executa `x asdf`, ele age como um gerenciador de softwares inteligente. Se o `asdf` ainda não estiver instalado no seu sistema, o `x-cmd` pergunta de forma atenciosa e baixa e instala automaticamente para você.

```sh
x asdf
```

::: tip
Se você quer apenas explorar os recursos do `x asdf`, basta rodar `x asdf` para abrir a interface interativa
:::

Quando estiver pronto, o `x asdf` apresenta uma interface interativa limpa. Nela você pode navegar facilmente por todos os softwares suportados pelo `asdf` e usar a busca difusa para localizar rapidamente as ferramentas de que precisa. Quer instalar a versão mais recente do Node.js ou uma versão específica do Python? É só selecionar com as setas para cima e para baixo e apertar Enter. O `x asdf` cuida da instalação e da configuração seguinte.

![x asdf](/pt-br/image/mod/asdf.1_1.webp)

Essa interface interativa liberta você de decorar nomes de plugin tediosos e números de versão. Gerencie suas ferramentas de desenvolvimento tão facilmente quanto se navega por uma loja de aplicativos.

## Pronto em um clique: instalação e troca fáceis

Canso das operações passo a passo de `plugin add`, `install`, `global`? O comando `use` do `x asdf` combina todas essas etapas em uma! Quer instalar e usar globalmente a versão mais recente do `nodejs` no seu sistema? Uma única linha:

```sh
x asdf use nodejs
```

O `x asdf` ajuda você automaticamente a:

1.  Adicionar o plugin `nodejs` ao `asdf`.
2.  Instalar a versão estável mais recente do `nodejs`.
3.  Definir a versão recém-instalada como o padrão global.

::: tip
Você também pode especificar um número de versão, como `x asdf use nodejs 18.17.0`
:::

Todo o processo flui de forma suave, deixando você focado no código em si e não nos detalhes de configuração do ambiente.

## Limpeza: desinstalar é igualmente simples

Quando uma ferramenta ou versão deixa de ser necessária, a limpeza pode ser igualmente simples. O `x asdf` oferece o comando `unuse`, que permite desinstalar um software especificado e o seu plugin do `asdf` com um clique. Por exemplo, para desinstalar o `nodejs` que você instalou antes:

```sh
x asdf unuse nodejs
```

O `x asdf` remove com limpeza todas as versões instaladas do `nodejs` e apaga as informações do plugin do `asdf` correspondente. Manter seu ambiente de desenvolvimento limpo e organizado nunca foi tão fácil.

## Controle preciso: ativar e desativar

O `asdf` gerencia versões diferentes de executáveis por meio do diretório `shims` e de variáveis de ambiente. O `x asdf` ativa o `asdf` para você automaticamente no primeiro uso, ou seja, as versões instaladas pelo `asdf` terão prioridade no sistema.

Mas às vezes você pode querer desativar temporariamente o gerenciamento do `asdf` e usar as versões do sistema ou instaladas de outra forma. O parâmetro `--deactivate` ajuda nisso:

```sh
x asdf --deactivate
```

Depois de executar este comando, o caminho dos `shims` do `asdf` é removido da sua variável de ambiente `PATH`. Os softwares instalados pelo `asdf` deixarão de estar disponíveis diretamente na sessão atual do terminal (a menos que você especifique o caminho completo). Isso oferece um controle de ambiente mais flexível. Quando precisar reativar o `asdf`, basta rodar `x asdf --activate`.

---

O `x asdf` é muito mais do que um simples wrapper para o `asdf`. Com sua interface interativa inteligente e os comandos práticos `use` / `unuse`, ele simplifica bastante a complexidade do gerenciamento de ambientes multiversão. Seja você um desenvolvedor experiente ou um novato na linha de comando, o `x asdf` ajuda você a gerenciar suas ferramentas de desenvolvimento com mais eficiência e elegância. Abra seu terminal, digite `x asdf` e comece agora sua jornada de desenvolvimento eficiente!
