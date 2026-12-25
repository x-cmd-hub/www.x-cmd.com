---
url: /pt-pt/mod/openclaw/cookbook-1.md
---

# Instalação rápida do openclaw

::: danger
⚠️ Aviso de segurança
OpenClaw (anteriormente conhecido como Clawdbot) e os seus recursos relacionados a agentes podem trazer certos riscos. Para evitar que um agente sai do controlo ou fique a correr continuamente, o X-CMD fornece uma ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta serve como um "freio de emergência" e pode realizar as seguintes ações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados
- Preservação de dados: arquiva os dados de memória do agente
- Limpeza completa: apaga o diretório de execução original para eliminar o risco de recuperação automática

Leitura relacionada: [[0201] Não usa clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

## Prévia rápida

```bash
# Se tu ainda não instalaste o x-cmd, executa este comando
eval "$(curl https://get.x-cmd.com)"

# Se tu estás no macOS mas não tens o brew, instala o brew primeiro
x install brew

# Instalar o openclaw e as versões mais recentes dos comandos e ambientes exigidos pelas skills comuns
x openclaw --install
```

## Explicação detalhada

### Se tu ainda não instalaste o x-cmd, basta abrir o terminal:

O x-cmd é um kit de ferramentas de linha de comandos com recursos poderosos tanto para utilizadores humanos quanto para IA. Ele também simplifica os métodos de instalação de muitas ferramentas.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
Se tu ainda não sabes como instalar, consulta https://x-cmd.com/start
:::

Observa que tu podes precisar de uma versão mais nova do x-cmd para ter o módulo openclaw, executa:

```bash
x upgrade beta
```

### Instalar o clawdbot/openclaw

Para usar melhor o clawdbot/openclaw, criamos o módulo openclaw. Os utilizadores podem instalá-lo e usá-lo com um clique:

```bash
x openclaw --install
```

![openclaw-install](/pt-pt/image/mod/openclaw.1_1.webp)

::: warning
Este comando instala não só o openclaw, mas também as ferramentas de linha de comandos comuns necessárias para executar o openclaw, como ferramentas de comunicação etc. Além disso, se tu estiveres no macOS, ele vai chamar o brew para instalar as ferramentas específicas do macOS
:::

Se tu não tens o brew, pode executar `x i brew` para instalar o brew rapidamente:

![install-brew](/pt-pt/image/mod/openclaw.1_2.webp)

## Próximo passo -- Configuração

::: info
Não se preocupe, isso também é simples, só exige mais paciência
:::
