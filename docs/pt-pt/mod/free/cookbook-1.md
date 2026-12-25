---
url: /pt-pt/mod/free/cookbook-1.md
---

# Mac a correr devagar, memória cheia? A verdade oculta sobre a memória do macOS — o x free revela tudo

Perguntas-te se o teu Mac tem memória suficiente? O vm_stat é cru demais e o Monitor de Atividade é simples demais.

Experimenta o x free — o comando free do x-cmd, feito especialmente para o macOS — e compreende de relance os estados de memória complexos.

## Início rápido

```bash
x free
```

![x free](/pt-pt/image/mod/free.1_1.webp)

O x free divide as informações de memória em três camadas, cada uma atendendo a necessidades diferentes:

- **Camada Mem and Swap**: confere a memória total e julgue rápido se ela é suficiente. Se tu não queres lidar com jargão, basta focar no reusable.
- **Camada Detail**: vê para onde a memória vai e entenda o uso de memória por finalidade. Esta é a camada-chave para análise de memória e otimização de desempenho.
- **Camada vm_stat**: vê os dados crus das primitivas de baixo nível do sistema. A não ser que tu sejas engenheiro de operações ou geeks, pode ignorar isso no uso diário.


## Filosofia de design

Os objetivos de design centrais do módulo `x free`:

- **Oferecer abstrações utilizáveis para utilizadores de macOS**: reorganizar os dados crus do `vm_stat` numa visão de duas camadas logicamente clara (Detail/vm_stat), tornando compreensível o modelo de memória complexo do macOS
- **Otimizar a exibição para utilizadores de Linux**: simplificar a saída do comando tradicional `free`, trocando o confuso `buff/cache` pelo conceito `reusable` para uma clareza imediata

### Inovação central: um modelo de aproximação baseado em identidades

**Este não é um modelo oficial do macOS — é um framework original de compreensão de memória da equipa do x-cmd.**

Diante das estatísticas de memória complexas do macOS (dezenas de contadores como `wired`, `active`, `inactive`, `speculative`, `purgeable`), derivamos uma **identidade simples**:

```
app + purgeable + cache ≈ active + inactive + spec
```

Essa equação é a ideia central do `x free`:
- **Lado esquerdo (camada Detail):** compreende a memória pela perspetiva do uso — aplicações, caches descartáveis, caches de ficheiro
- **Lado direito (camada vm_stat):** compreende a memória pela perspetiva do estado — active, inactive, speculative

Com essa identidade, **simplificamos as estatísticas complexas de memória do macOS para 6 conceitos** ao mesmo tempo em que **preservamos as informações-chave**: qual memória é dado do utilizador (app), qual é recuperável (purgeable/cache) e qual é reservada pelo sistema (wired).

**O valor desse design**:
- 50% menos campos do que o `vm_stat`, mas retém 90% do entendimento
- Uma camada a mais de abstração que o Monitor de Atividade, ajudando o utilizador a entender "para onde foi a minha memória"
- A codificação por cor e sublinhado torna a recuperabilidade visível de relance

## Uso avançado

### Monitorização em tempo real (acompanha as mudanças de memória)

Para observar as tendências de uso de memória, acrescenta a flag `-s` para uma atualização contínua:

```bash
x free -s 2   # Renovar a cada 2 segundos
```

Pressiona `Ctrl + C` para parar a monitorização.

### Formato CSV (para processamento em lote)

Se precisares importar dados para folhas de cálculo ou scripts:

```bash
x free --csv   # Saída no formato CSV
```

## Perguntas frequentes (FAQ)

### Q: Como saber rápido qual tipo de programa está a comer memória?

Executa o x free e olhe a diferença entre used e app:
- Se o app estiver perto de used, é o próprio programa usando memória (fecha-o, se for preciso)
- Se o app for bem menor que used, é uso de cache (normalmente normal)
- Se o wired ficar alto, o kernel do sistema está a usar demais (considera reiniciar)

### Q: É normal o reusable estar baixo e o computador não ficar lento?

Sim. Um reusable baixo não significa lentidão imediata — significa apenas menos "memória de reserva". O macOS comprime ativamente a memória (compressed), então mesmo que o reusable se aproxime de 0, desde que o compressed não esteja a crescer sem parar, o sistema executa bem. O que tu realmente precisas vigiar é o reusable permanecendo baixo E o compressed crescendo continuamente.

### Q: Qual visão eu devo olhar — Detail ou vm_stat?

Consulta o Detail (camada lógica) no uso diário — ele diz direto quem está a usar memória e o que é recuperável. Consulta o vm_stat (camada física) na depuração — ele bate com os dados oficiais da Apple e é bom para investigar anomalias.

Esse design de duas camadas deixa o modelo de memória complexo do macOS claro e fácil de entender.

### Q: Qual a diferença para o Gestor de Tarefas?

O `x free` exibe dados de classificação de memória mais profissionais:
- **wired**: memória reservada à força pelo kernel do sistema, não pode ser liberada
- **active**: memória ativamente usada pelos programas
- **inactive**: memória temporariamente não usada pelos programas (pode ser recuperada a qualquer momento)
- **compressed**: memória usada após a compressão
- **cache**: cache de ficheiros, pode ser liberado a qualquer momento
