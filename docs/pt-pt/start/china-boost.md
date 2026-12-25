---
url: /pt-pt/start/china-boost.md
---

# Otimização da experiência do utilizador na China

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

Para garantir a experiência dos utilizadores na China, muito trabalho foi feito:

::::ul
:::li Suporte bilíngue chinês-inglês
Além dos logs, todos os documentos de ajuda e as demonstrações oferecem versões bilíngues em chinês e inglês para facilitar o entendimento e o uso. O idioma predefinido muda automaticamente conforme o idioma do ambiente.

Para facilitar a resolução de problemas, os logs são registados uniformemente em inglês. Como as soluções podem envolver vários idiomas, usar logs em inglês garante que o utilizador obtenha resultados de pesquisa mais abrangentes ao pesquisar soluções: colar os logs em inglês, independentemente do idioma em que os usas, evita que se deixem de encontrar soluções possíveis.
:::

:::li Aceleração por espelhos na China
Todos os ficheiros de metadados de índice publicados são simultaneamente publicados na China, garantindo velocidades de download mais rápidas para os recursos necessários.
:::

:::li Publicação de pacotes binários em duas plataformas
Os pacotes binários são publicados no GitHub para o público internacional e, ao mesmo tempo, dentro do país no codeberg.org ou no NPM, garantindo que os utilizadores chineses também aproveitem a experiência de download em alta velocidade.
:::

:::li Empacotamento e alojamento de recursos
Para os recursos externos reempacotados, como o [tldr](/pt-pt/mod/tldr.md), são oferecidos espelhos para a região da China, o que melhora ainda mais a velocidade de download.
:::

:::li Ferramentas práticas de configuração de espelhos e proxy
Módulos como [apt](/pt-pt/mod/apt.md), [apk](/pt-pt/mod/apk.md) e [brew](/pt-pt/mod/brew.md) oferecem subcomandos de espelho para configurar espelhos domésticos (como o da fonte Tsinghua), sem precisar de modificar manualmente ficheiros de configuração, o que simplifica o processo de operação. Além disso, os subcomandos de proxy dentro dos módulos permitem definir facilmente proxies específicos por aplicação.
:::
::::

## Como verificar se a otimização de experiência está ativada?

Em geral, <u>a otimização de experiência é ativada automaticamente durante a instalação do X-CMD, detetando a rede e a configuração do ambiente atual</u>. Se não estiver ativada, ela pode ser verificada pelos métodos a seguir.

::::ul
:::li Configuração de idioma
**Documentos de ajuda, informações de dados e itens de conclusão priorizam o chinês**: é o módulo `lang` que assegura isto

```sh
# mostra o idioma preferido atual
x lang get
# define o idioma preferido como chinês
x lang use zh
```
:::

:::li Configuração da fonte de download
**Os pacotes binários do X-CMD, as informações externas e os ficheiros de fonte de índice ativam espelhos de download domésticos**: é o módulo `websrc` que assegura isto

```sh
# mostra a fonte de download atual
x websrc
# define a fonte de download como o espelho doméstico
x websrc use cn
```
:::
::::

## Ainda estamos a trabalhar

Alguns códigos internos de software que apontam para fontes de download (como os downloads de plugins do Terraform) podem ter problemas de acesso. Embora isso possa ser resolvido modificando o código-fonte e recompilando, ou fazendo alterações de certificados e redirecionamentos em nível de sistema, esses métodos são invasivos demais e por isso não são adotados no momento.

Por exemplo, o [asdf](/pt-pt/mod/asdf.md) depende do github. Além de definir o proxy do ambiente de shell atual via `http_proxy`, os utilizadores também podem usar o comando `x asdf proxy set` para definir o proxy do asdf. No futuro, quando os utilizadores usarem `x asdf`, o x-cmd vai ler automaticamente o ficheiro de configuração de proxy e usar o asdf por meio dele.

## Fala connosco

A cadeia de suprimento de software da China ainda tem muito a melhorar. Todos são bem-vindos a entrar no grupo do WeChat e a participar nas discussões.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd User Exchange</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">Lê para adicionar o assistente e conclui a verificação para entrar no grupo de utilizadores do x-cmd e partilhar experiências de uso e boas práticas</td>
            <td class="table-border-right">Conta de assinatura do x-cmd, que publica regularmente artigos novos do site oficial do x-cmd</td>
        </tr>
    </tbody>
</table>
