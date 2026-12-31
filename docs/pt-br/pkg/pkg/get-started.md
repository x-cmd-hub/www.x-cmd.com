---
url: /pt-br/pkg/get-started.md
---

# Primeiros passos com o X-CMD Package

## Objetivo

O pkg do X-CMD foi criado para resolver os seguintes problemas:

1. Oferecer aos módulos do X-CMD um suporte a ferramentas binárias seguro, confiável e eficiente
2. Propor um download e uma instalação leves de ferramentas binárias para engenheiros sem privilégios (acesso root)
3. Garantir disponibilidade para usuários chineses na China — soluções especiais de hospedagem e aceleração

## Módulo `env`

Durante a implementação, colocamos muita lógica de gestão de instalação de pacotes no módulo `pkg`. Além disso, introduzimos vários recursos no `pkg`. Por exemplo, o conceito de `sphere` (pkgsphere, inspirado na Biosfera II) permite que o usuário instale o `pkg` em `spheres` diferentes.
<br>Você pode ativar o ambiente da `sphere` correspondente conforme a sua necessidade de trabalho — esse recurso vai ser melhor suportado em módulos futuros como o [`ws`](/pt-br/mod/ws.md).

**O módulo `pkg` é relativamente complexo — por isso introduzimos o módulo [env](/pt-br/mod/env.md), que tem uma interface e conceitos mais simples:**

<div style="white-space: nowrap;">

| Descrição | Comando |
|-------------|---------|
| Ver interativamente os pacotes instaláveis | [x env](/pt-br/mod/env.md) |
| Ver os pacotes instalados | [x env ls](/pt-br/mod/env/ls.md) |
| Instalar pacote | [x env use](/pt-br/mod/env/use.md) &lt;package> |
| Desinstalar pacote<br>Recuperar espaço | [x env unuse](/pt-br/mod/env/unuse.md) &lt;package> <br> [x env gc](/pt-br/mod/env/gc.md) &lt;package> |
| Instalar e usar o pacote apenas no Shell atual | [x env try](/pt-br/mod/env/try.md) &lt;package> <br> [x env untry](/pt-br/mod/env/untry.md) &lt;package> |

</div>

## Uso geral

Para pacotes de uso comum, por exemplo o [jq](/pt-br/pkg/jq.md):

1. **Uso direto**: execute com `x jq`
2. **Instalação global**: depois de `x env use jq`, use o comando `jq`
3. **Instalação temporária**: depois de `x env try jq`, use o comando `jq` (modificando a variável de ambiente PATH atual para que valha na sessão de shell em curso)

## Instruções de uso

1. Em geral, o usuário não precisa usar `env` nem `pkg` para instalar software; basta usar `x <package_name>`, e o x-cmd vai **baixar o pacote de software sob demanda** e executá-lo direto. <br> **Mas atenção: isso não instala o software**, ou seja, ele não pode ser usado diretamente como `<package_name>`. Nesse modo, o software só pode ser chamado com `x <package_name>`, <u>esse modo é prático e não polui o ambiente do usuário</u>.
2. O usuário também pode escolher por instalar o software. Tomando o jq como exemplo, `x env try jq` instala o `jq` no ambiente atual, permitindo que o usuário use `jq` como `<package_name>`. O software instalado assim altera as variáveis de ambiente do shell atual, mas não afeta os outros shells.
3. Usar `x env use jq` para a instalação global adiciona o binário do `jq` ao diretório bin do x-cmd (esse diretório é adicionado automaticamente ao `$PATH` quando o x-cmd carrega), de modo que, a essa altura, os outros shells também podem usá-lo.

No caso 3 acima, as exceções são bem poucas — software que exige variáveis de ambiente definidas após a instalação <u>também tem requisitos de variáveis de ambiente</u>.
<br>Por exemplo, as primeiras versões do ambiente Java exigem definir `JAVA_HOME`.
<br>Nesse momento, apenas o shell atual (o shell que chamou `x env use`) e os ambientes de shell iniciados depois carregarão as variáveis de ambiente relevantes; os demais apenas reconhecem a existência do binário Java, mas sem o `JAVA_HOME` configurado. Nesse caso, o usuário pode reiniciar o ambiente de shell correspondente ou usar `x env boot java`.

O processo de design descrito acima é complexo, mas inevitável. Para a maioria dos usuários, basta usar `x <package_name>`. Quem precisa gerenciar múltiplas versões de vários softwares, e cujo software tem requisitos de variáveis de ambiente (que não são muitos), vai ver que o x-cmd resolve esse ponto da maneira certa: expõe o problema e o resolve em parte da forma mais eficiente e clara. A complexidade restante (flexibilidade) que exige customização e decisão do usuário continua sendo responsabilidade do usuário.

---

**Para alguns `pkg`, a gente ainda oferece módulos com o mesmo nome para turbinar:**

- Por exemplo, planejamos turbinar o jq com IA, por isso oferecemos o módulo [jq](/pt-br/mod/jq.md).
- O usuário pode chamar o módulo jq direto com `x jq`, e isso vai usar o sistema de pacotes do x-cmd para baixar o pacote jq sob demanda; as melhorias são feitas no binário do jq, aproveitando os recursos do x-cmd.
- Se o usuário quiser chamar o jq nativo, pode instalar o pacote direto com `jq`. Se for preciso instalar:
    - Pode usar `x env use jq` ou `x env try jq`
    - Ou usar [`x install jq`](/pt-br/install/jq.md): o x-cmd vai fazer o possível para ajudar você a encontrar o método de instalação mais adequado usando o módulo [install](/pt-br/mod/install.md).
