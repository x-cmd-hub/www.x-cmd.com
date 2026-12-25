---
url: /pt-pt/pkg/get-started.md
---

# Primeiros passos com o X-CMD Package

## Objetivo

O pkg do X-CMD foi criado para resolver os seguintes problemas:

1. Oferecer aos módulos do X-CMD um suporte a ferramentas binárias seguro, fiável e eficiente
2. Propor um download e uma instalação leves de ferramentas binárias para engenheiros sem privilégios (acesso root)
3. Garantir disponibilidade para utilizadores chineses na China — soluções especiais de alojamento e aceleração

## Módulo `env`

Durante a implementação, colocámos muita lógica de gestão de instalações de pacotes no módulo `pkg`. Além disso, introduzimos vários recursos no `pkg`. Por exemplo, o conceito de `sphere` (pkgsphere, inspirado na Biosfera II) permite ao utilizador instalar o `pkg` em `spheres` diferentes.
<br>Podes ativar o ambiente da `sphere` correspondente conforme a tua necessidade de trabalho — este recurso terá melhor compatibilidade em módulos futuros como o [`ws`](/pt-pt/mod/ws.md).

**O módulo `pkg` é relativamente complexo — por isso introduzimos o módulo [env](/pt-pt/mod/env.md), que tem uma interface e conceitos mais simples:**

<div style="white-space: nowrap;">

| Descrição | Comando |
|-------------|---------|
| Ver interativamente os pacotes instaláveis | [x env](/pt-pt/mod/env.md) |
| Ver os pacotes instalados | [x env ls](/pt-pt/mod/env/ls.md) |
| Instalar pacote | [x env use](/pt-pt/mod/env/use.md) &lt;package> |
| Desinstalar pacote<br>Recuperar espaço | [x env unuse](/pt-pt/mod/env/unuse.md) &lt;package> <br> [x env gc](/pt-pt/mod/env/gc.md) &lt;package> |
| Instalar e usar o pacote apenas no shell atual | [x env try](/pt-pt/mod/env/try.md) &lt;package> <br> [x env untry](/pt-pt/mod/env/untry.md) &lt;package> |

</div>

## Uso geral

Para pacotes de uso comum, por exemplo o [jq](/pt-pt/pkg/jq.md):

1. **Uso direto**: executa com `x jq`
2. **Instalação global**: depois de `x env use jq`, usa o comando `jq`
3. **Instalação temporária**: depois de `x env try jq`, usa o comando `jq` (modificando a variável de ambiente PATH atual para que tenha efeito na sessão de shell em curso)

## Instruções de uso

1. Em geral, o utilizador não precisa de usar `env` nem `pkg` para instalar software; basta usar `x <package_name>`, e o x-cmd vai **descarregar o pacote de software a pedido** e executá-lo diretamente. <br> **Mas atenção: isso não instala o software**, ou seja, ele não pode ser usado diretamente como `<package_name>`. Nesse modo, o software só pode ser chamado com `x <package_name>`, <u>este modo é prático e não polui o ambiente do utilizador</u>.
2. O utilizador também pode escolher instalar o software. Tomando o jq como exemplo, `x env try jq` instala o `jq` no ambiente atual, permitindo que o utilizador use `jq` como `<package_name>`. O software instalado assim altera as variáveis de ambiente do shell atual, mas não afeta os outros shells.
3. Usar `x env use jq` para a instalação global adiciona o binário do `jq` ao diretório bin do x-cmd (esse diretório é adicionado automaticamente ao `$PATH` quando o x-cmd carrega), de modo que, a essa altura, os outros shells também o podem usar.

No caso 3 acima, as exceções são bem poucas — software que exige variáveis de ambiente definidas após a instalação <u>também tem requisitos de variáveis de ambiente</u>.
<br>Por exemplo, as primeiras versões do ambiente Java exigem definir `JAVA_HOME`.
<br>Nesse momento, apenas o shell atual (o shell que chamou `x env use`) e os ambientes de shell iniciados depois carregarão as variáveis de ambiente relevantes; os demais apenas reconhecem a existência do binário Java, mas sem o `JAVA_HOME` configurado. Nesse caso, o utilizador pode reiniciar o ambiente de shell correspondente ou usar `x env boot java`.

O processo de design descrito acima é complexo, mas inevitável. Para a maioria dos utilizadores, basta usar `x <package_name>`. Quem precisa de gerir múltiplas versões de vários softwares, e cujo software tem requisitos de variáveis de ambiente (que não são muitos), vai ver que o x-cmd trata deste ponto da maneira certa: expõe o problema e resolve-o parcialmente, da forma mais eficiente e clara. A complexidade restante (flexibilidade) que exige personalização e decisão do utilizador continua a ser responsabilidade do utilizador.

---

**Para alguns `pkg`, ainda oferecemos módulos com o mesmo nome para potenciar:**

- Por exemplo, planeamos potenciar o jq com IA, por isso oferecemos o módulo [jq](/pt-pt/mod/jq.md).
- O utilizador pode chamar o módulo jq diretamente com `x jq`, e isso vai usar o sistema de pacotes do x-cmd para descarregar o pacote jq a pedido; as melhorias são feitas no binário do jq, aproveitando os recursos do x-cmd.
- Se o utilizador quiser chamar o jq nativo, pode instalar o pacote diretamente com `jq`. Se for preciso instalar:
    - Pode usar `x env use jq` ou `x env try jq`
    - Ou usar [`x install jq`](/pt-pt/install/jq.md): o x-cmd vai fazer o possível para te ajudar a encontrar o método de instalação mais adequado usando o módulo [install](/pt-pt/mod/install.md).
