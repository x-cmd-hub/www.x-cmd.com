---
url: /pt-pt/mod/asdf/cookbook-1.md
---

# x asdf - Domine ambientes multiversão com facilidade

Como apreciador de CLI, tu já teves dificuldade para gerir versões diferentes de linguagens e ferramentas de desenvolvimento entre projetos? Ruby, Node.js, Python, Java... Cada projeto pode ter os seus próprios requisitos de versão. A troca e a configuração manuais não são só cansativas, como também propensas a erros. Agora, com o `x asdf`, tudo isso fica simples!

O `asdf` em si é um gestor de versões poderoso e extensível, e o módulo `asdf` do x-cmd se apoia nele com refinamentos e aprimoramentos cuidadosos, buscando oferecer uma experiência de linha de comandos mais fluida e intuitiva. Adeus aos comandos longos e à configuração complexa. Deixa o `x asdf` ser o teu assistente capaz para gerir ambientes de desenvolvimento!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Exploração interativa: o teu gestor de software pessoal

Na primeira vez que tu executas `x asdf`, ele age como um gestor de software inteligente. Se o `asdf` ainda não estiver instalado no teu sistema, o `x-cmd` pergunta de forma atenciosa e descarrega e instala automaticamente para ti.

```sh
x asdf
```

::: tip
Se tu queres apenas explorar os recursos do `x asdf`, basta executar `x asdf` para abrir a interface interativa
:::

Quando estiver pronto, o `x asdf` apresenta uma interface interativa limpa. Nela tu podes navegar facilmente por todos os softwares compatíveis pelo `asdf` e usar a pesquisa difusa para localizar rapidamente as ferramentas de que precisa. Queres instalar a versão mais recente do Node.js ou uma versão específica do Python? É só selecionar com as setas para cima e para baixo e apertar Enter. O `x asdf` cuida da instalação e da configuração seguinte.

![x asdf](/pt-pt/image/mod/asdf.1_1.webp)

Essa interface interativa liberta tu de decorar nomes de plugin tediosos e números de versão. Gere as tuas ferramentas de desenvolvimento tão facilmente quanto se navega por uma loja de aplicações.

## Pronto num clique: instalação e troca fáceis

Canso das operações passo a passo de `plugin add`, `install`, `global`? O comando `use` do `x asdf` combina todas essas etapas numa! Queres instalar e usar globalmente a versão mais recente do `nodejs` no teu sistema? Uma única linha:

```sh
x asdf use nodejs
```

O `x asdf` ajuda-te automaticamente a:

1.  Adicionar o plugin `nodejs` ao `asdf`.
2.  Instalar a versão estável mais recente do `nodejs`.
3.  Definir a versão recém-instalada como o padrão global.

::: tip
Tu também podes especificar um número de versão, como `x asdf use nodejs 18.17.0`
:::

Todo o processo flui de forma suave, deixando-te focado no código em si e não nos detalhes de configuração do ambiente.

## Limpeza: desinstalar é igualmente simples

Quando uma ferramenta ou versão deixa de ser necessária, a limpeza pode ser igualmente simples. O `x asdf` oferece o comando `unuse`, que permite desinstalar um software especificado e o teu plugin do `asdf` com um clique. Por exemplo, para desinstalar o `nodejs` que tu instalaste antes:

```sh
x asdf unuse nodejs
```

O `x asdf` remove com limpeza todas as versões instaladas do `nodejs` e apaga as informações do plugin do `asdf` correspondente. Manter o teu ambiente de desenvolvimento limpo e organizado nunca foi tão fácil.

## Controlo preciso: ativar e desativar

O `asdf` gere versões diferentes de executáveis por meio do diretório `shims` e de variáveis de ambiente. O `x asdf` ativa o `asdf` para ti automaticamente no primeiro uso, ou seja, as versões instaladas pelo `asdf` terão prioridade no sistema.

Mas às vezes tu podes querer desativar temporariamente a gestão do `asdf` e usar as versões do sistema ou instaladas de outra forma. O parâmetro `--deactivate` ajuda nisso:

```sh
x asdf --deactivate
```

Depois de executar este comando, o caminho dos `shims` do `asdf` é removido da tua variável de ambiente `PATH`. Os Softwares instalados pelo `asdf` deixarão de estar disponíveis diretamente na sessão atual do terminal (a menos que tu especifiques o caminho completo). Isso oferece um controlo de ambiente mais flexível. Quando precisares reativar o `asdf`, basta executar `x asdf --activate`.

---

O `x asdf` é muito mais do que um simples wrapper para o `asdf`. Com a sua interface interativa inteligente e os comandos práticos `use` / `unuse`, ele simplifica bastante a complexidade da gestão de ambientes multiversão. Sejas tu um desenvolvedor experiente ou um novato na linha de comandos, o `x asdf` ajuda-te a gerir as tuas ferramentas de desenvolvimento com mais eficiência e elegância. Abre o teu terminal, digita `x asdf` e começa agora a tua jornada de desenvolvimento eficiente!
