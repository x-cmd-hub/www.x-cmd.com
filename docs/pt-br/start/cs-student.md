---
url: /pt-br/start/cs-student.md
---

# Guia de início rápido para quem é apaixonado por computação

## Por que usar a linha de comando

::::ul
:::li Integrar capacidades diversas
Quando você só precisa fazer uma coisa por um tempo, basta conhecer a interface gráfica do negócio; mas, ao lidar com vários negócios:

Por exemplo, durante o desenvolvimento, para fins de teste, você precisa apontar um domínio no DNS da Alibaba Cloud para um servidor de teste da Tencent Cloud. Você pode abrir duas páginas web separadamente, entrar em cada uma, encontrar as páginas correspondentes e então configurar.

Mas, se você conhece a linha de comando, pode checar o IP do servidor de teste com um comando, definir a resolução do domínio com um segundo comando e verificar se a resolução está funcionando com um terceiro
:::

:::li Comandos como código
Uma vez escritos corretamente, podem ser migrados basicamente para ambientes diferentes:

- Dá para combinar uma série de comandos em scripts
- Usando a Manopla do Infinito do Thanos como analogia: cada comando é uma joia, e a Manopla do Infinito é o x-cmd. A diferença é que o x-cmd também ajuda você a obter as joias automaticamente pelo seu gerenciador de pacotes embutido
:::
::::

## Por que usar o x-cmd

O x-cmd é a cristalização da experiência acumulada em anos de observação do trabalho, com os seguintes objetivos:

::::ul
:::li Resposta rápida em diferentes ambientes
Em diferentes estágios, os engenheiros precisam responder rapidamente a requisitos de desenvolvimento, deploy, depuração e operações em ambientes muito distintos:

- **Sistemas diferentes**: ambiente de desenvolvimento no macOS, servidores Ubuntu, imagens de contêiner alpine, ambientes de demonstração presencial no Windows
- **Shells diferentes**: ambiente de desenvolvimento em zsh, servidores em bash, muitos contêineres (do tipo alpine) só podem usar ash
- **Ambientes de contêiner**: sistemas de contêiner são, em geral, mais enxutos. Embora o ideal seja olhar por meio de logs e ferramentas de monitoramento de contêiner, logs nunca bastam quando o problema acontece — às vezes ainda é preciso entrar no contêiner para depurar
- **Sem rede externa**: os servidores estão em redes internas
- **Redes regionais diferentes**: servidores na China da Alibaba Cloud, ambiente de desenvolvimento na AWS internacional
- **Ambiente sem privilégios**: nos servidores dos clientes, qualquer mudança em nível de sistema exige consideração cuidadosa; por exemplo, um `apt install` que dispara atualizações de dependências e causa quedas teria consequências inaceitáveis
:::

:::li Deploy rápido de scripts
Alguns scripts precisam ser implantados rapidamente em ambientes diferentes:

- Esses scripts são um «ossinho de frango» (jīlèi — literalmente um osso de frango: sem gosto, mas seria desperdício jogar fora). Passar por um processo de release é desproporcional e o custo de gerenciamento é alto, mas é preciso um jeito de usá-los rapidamente em computadores diferentes
- Embora pareça sem importância, em momentos críticos ele pode acertar o alvo e matar com um golpe só, como o "Technique do Dedo Magico" de Huang Yaoshi (tánzhǐ shéntōng)
- Além disso, ele ainda não pode ser tornado público
:::
::::

## Agora, vamos começar

Para a melhor experiência, é recomendado Linux/Mac; se você usar Windows, é recomendado o WSL. O git-bash terá alguma perda de eficiência.

```bash
# Instalação
eval "$(curl https://get.x-cmd.com)"
```

Considerando que todo mundo é novo na linha de comando, os tutoriais vão pender para a interação do usuário, aproveitando ao máximo a IA na exploração.

## Uso básico

### Primeiro, jogue um jogo

Antes de começar, jogue um pouco de Tetris:

```bash
x shtris
```

## De volta ao assunto — o gerenciamento de pacotes do x-cmd

O x-cmd usa shell e awk internamente para cumprir muitas funções, mas muitas funções exigem pacotes open source de terceiros. Para isso, o x-cmd vem com um gerenciador de pacotes que contém 536 ferramentas de linha de comando modernas e poderosas. Diferente do shtris, que usa shell, a maioria dos pacotes são ferramentas binárias.

Por exemplo, ferramentas de linha de comando para checar o disco atual:

```bash
x yazi  # Gerenciador de arquivos
x duf   # Checar o disco atual, substituto moderno do du
x dust  # Alternativa ao du nativo do sistema para ver arquivos
x smart # Checar os dados de hardware do disco
```

Mais referências em [pkg](/pt-br/pkg/.md)

## O objetivo principal do gerenciador de pacotes do x-cmd — instalação e gerenciamento rápidos de motores de script

O x-cmd pode instalar, trocar e gerenciar diferentes runtimes de linguagens de desenvolvimento:

```bash
x env use node=v20.11.1
node -v

x env use node=v19.9.0
node -v
```

Essa ferramenta não foi pioneirada pelo x-cmd; ao desenvolver Java, usava-se o sdkman para gerenciamento, e ao desenvolver node/typescript, usava-se o nvm.

Com essa base, o x-cmd consegue executar código rapidamente:

```bash
x python -c 'print("hello x-cmd")'

x node -e 'console.log("hello x-cmd")'
```

Para o uso diário, implementar funcionalidades em posix shell e awk não é prático; motores de script comuns como python/js/lua são escolhas melhores.

:::details Por que o x-cmd usa implementação sh/awk {open}
1. Tempo de partida mínimo — essa foi a razão para abandonar a implementação em node
2. Shell e awk existem em todos os ambientes posix
3. Implementações binárias são opacas durante o deploy; os scripts sh/awk em si podem se tornar manuais de referência rápidos para usuários seniores nas máquinas alvo

O x-cmd teve tentativas iniciais em typescript/golang/rust/bash; por causa dos motivos acima, superou muitas dificuldades no sh/awk. A filosofia e o design do posix shell/awk definem a forma do x-cmd.
:::

## LLM

Durante a implementação do x-cmd, o LLM surgiu de repente como muito importante — o LLM virou a joia mais poderosa da Manopla do Infinito do x-cmd.

CLI pública de LLM e módulos de aplicação de LLM local foram oferecidos cedo, mas não foram liberados de imediato porque estávamos pensando e tentando integrar, procurando o padrão de uso mais adequado para cenários de linha de comando.

Atualmente, recomenda-se começar pelo gemini pro, já que a versão gratuita tem menos restrições. Referência: [gemini](/pt-br/mod/gemini.md)

É preciso solicitar a access-key do gemini.

Configure o gemini:

```bash
x gemini --cfg init
```

Experimente o chat:

```bash
# Experimente o chat
@gemini como verificar a hora na linha de comando

# Experimente o co
, qual é o meu usuário atual
```
