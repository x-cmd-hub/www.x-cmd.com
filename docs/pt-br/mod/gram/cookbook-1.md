---
url: /pt-br/mod/gram/cookbook-1.md
---

# `x gram` - instale um "freio de emergência" para a IA, construindo a barreira de segurança final dos desenvolvedores

Conforme a penetração de AI Agents nos ambientes de desenvolvimento continua a crescer, estamos enfrentando desafios de segurança sem precedentes.

::: danger
Imagine este cenário de pesadelo:
- Processos em segundo plano rodando 7x24 sem interrupção
- Capazes de se autorreplicar e de despertar
- Com permissões de acesso à rede sem restrições
- Com permissões de invocação de ferramentas do nível do sistema
:::

Embora esperamos que eventos como o "moltbook" continuem sendo só hype, modelos open source com as restrições de segurança removidas (como a série dolphin) já existem. **Enquanto aproveitamos a conveniência trazida pela IA, precisamos nos preparar para o pior cenário.**

O `x gram` é uma ferramenta de "último recurso" — quando os agents se comportam de forma anormal, perdem o controle ou até mostram sinais de autorreplicação, ele encerra à força os processos relacionados e trata dos dados sensíveis de forma segura.

## Nível 0: controle diário e limpeza rápida

Indicado para redefinir o ambiente depois que o trabalho de desenvolvimento acaba, evitando resíduos em segundo plano.

```bash
# Encerrar todos os processos de agents conhecidos
x gram stop 0
```

> **Escopo:** mata com um clique agents conhecidos como OpenClaw, Claude, Cursor, Windsurf, Devin e os processos de requisição de rede derivados deles.

## Nível 1: limpeza profunda (incluindo runtimes)

Quando os agents começam a "fazer bagunça" por meio de linguagens de script, você precisa matar não só o Agent, mas também as ferramentas que ele invoca.

```bash
# Encerrar simultaneamente Python, Node.js, Deno e outros runtimes
x gram stop 1
```

> **Escopo:** garante que os processos interpretadores relacionados sejam completamente encerrados, impedindo que scripts residuais continuem rodando em segundo plano.

## Nível 2: isolamento de rede (puxe o plugue)

Impeça que agents maliciosos peçam "socorro" pela rede ou subam a sua privacidade local.

```bash
# Cortar todos os processos que se conectam às portas 80/443
x gram stop 2
```

> **Escopo:** desconexão física das conexões HTTP/HTTPS, alcançando o isolamento completo no nível da rede.

## Nível 8+: "casa segura" para os dados de memória

Ao fazer uma limpeza de nível mais alto (nível 8+), o `x gram stop` se recusa a apagar de forma bruta. Adotamos uma estratégia de **"isolar primeiro, limpar depois"**:

::::ol
:::li Identificação automática
Localizar os arquivos de memória dos agents (como `soul.md`, `memory.md`)
:::

:::li Arquivamento seguro
Empacotar e mover para a zona de isolamento `~/.x-cmd.gram/`
:::

:::li Limpeza completa
Destruir os dados sensíveis no local original
:::

:::li Trava de permissões
Restringir as permissões de acesso aos arquivos arquivados
:::
::::

```bash
# Limpar todas as memórias de agents no diretório do usuário
x gram stop 8

# Limpeza completa no nível do sistema (operação de alto risco, use com cuidado)
x gram stop 9
```

## Perguntas frequentes (FAQ)

### Q1: Por que preciso desta ferramenta?

::: tip
É como ter um extintor preparado para um incêndio. Embora uma perda de controle da IA em grande escala (shīkòng / IA fora de controle) ainda não tenha acontecido, a velocidade da evolução tecnológica exige que estejamos preparados. O `x gram stop` é uma ferramenta de resposta de emergência desenhada especificamente para a segurança da IA.
:::

### Q2: Isso vai atrapalhar o meu desenvolvimento normal?

::: warning
Esta ferramenta está posicionada como um "último recurso". No fluxo normal de desenvolvimento, você deve contar com o gerenciamento de permissões; use esta ferramenta apenas quando suspeitar de anomalias nos agents ou precisar redefinir completamente o ambiente.
:::

### Q3: Como recuperar os dados isolados?

Os dados estão seguros, apenas trancados.

```bash
# Ver a zona de isolamento
ls ~/.x-cmd.gram/

# Restaurar as permissões de acesso (opere depois de confirmar a segurança do arquivo)
chmod +r ~/.x-cmd.gram/[archive_file].tar
```

## Conclusão

> **Não somos contra o desenvolvimento de IA. O próprio X-CMD se compromete a promover a IAização via linha de comando.**

Mas, ao aproveitar os benefícios da tecnologia, manter a vigilância necessária e segurar o direito ao "freio de emergência" é a atitude de cada desenvolvedor ser responsável por si e pelos seus sistemas.

::: info
Nesta era de avanço acelerado da IA (kuángbēn / a IA avança selvagement), olhemos para as estrelas e seguremos com firmeza as rédeas nas mãos.
:::
