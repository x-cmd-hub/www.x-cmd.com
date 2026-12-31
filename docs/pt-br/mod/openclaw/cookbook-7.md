---
url: /pt-br/mod/openclaw/cookbook-7.md
---

## 🛠️ Início rápido: monte seu assistente de IA privado

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os recursos relacionados a agentes podem trazer certos riscos.<br>Para evitar que os agentes saiam do controle ou fiquem rodando continuamente, o X-CMD fornece a ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta pode funcionar como um "freio de emergência" e realizar as seguintes operações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados;
- Preservação de dados: arquiva os dados de memória do agente;
- Limpeza completa: apaga o diretório de execução original, eliminando o risco de recuperação automática.

Leitura relacionada: [[0201] Não use clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

### 🛠️ Instalar o OpenClaw

Com o x-cmd, você pode instalar dependências e ferramentas de Skill com um único comando, simplificando o processo complexo de instalação em um único passo:

```sh
x openclaw --install
```

⚠️ Embora o OpenClaw seja extremamente poderoso, a adaptação dele ao ecossistema local ainda não é perfeita, e ele envolve permissões sensíveis de controle do computador. **É fortemente recomendado não instalá-lo em computadores pessoais que contenham dados importantes.**

---

### Use o Ollama para impulsionar o OpenClaw

Se você não tem o Ollama, pode instalá-lo com `x ollama install`.

#### 1. Baixar um modelo local

Para uma verificação rápida, vamos usar o llama3.2:3b nesta demonstração:

```bash
x ollama pull llama3.2:3b
```

Recomendação oficial: para uma execução lógica melhor, recomenda-se usar modelos com uma janela de contexto grande (64k tokens ou mais é o sugerido).

#### 2. Configuração e início em um clique

Um único comando conclui a configuração e inicia o gateway:

```bash
x ollama launch openclaw
```

![Usando o Ollama](/pt-br/image/mod/openclaw.7_1.webp)

Na interface interativa de terminal que abrir, confirme o modelo e pressione Tab para seguir para a próxima etapa:

- Para usuários que já inicializaram o OpenClaw: o OpenClaw chama diretamente o modelo local selecionado para iniciar o gateway. Depois você pode acessar `http://127.0.0.1:18789` no navegador para testar se a implantação deu certo.
- Para quem usa o OpenClaw pela primeira vez: o sistema detecta as configurações ausentes e entra automaticamente no modo "Onboarding Wizard" para guiar você na inicialização. Você pode seguir os passos abaixo para concluir a configuração.

### Configurar o OpenClaw (primeiro uso)

Se esta é a sua primeira vez executando, siga estes passos para concluir as configurações principais:

#### 1. Escolha o modo de configuração

Depois de ler e aceitar os termos, selecionamos "Quickstart":

*   **Quickstart**: guia você automaticamente pela configuração principal, que pode ser modificada depois com o comando `configure`.
*   **Manual**: adequado para usuários avançados que quiserem personalizar as configurações detalhadas.

#### 2. Selecione seu modelo de IA

Na etapa "Config handling", escolha "Use existing values" para usar o modelo Ollama especificado no comando `launch`.

#### 3. Pule a configuração de softwares sociais (opcional)

O assistente vai perguntar se você quer configurar softwares sociais. Para colocar o processo funcionando rapidamente, podemos **pular esta etapa** por enquanto e priorizar deixar a interface web funcionando.

![Configuração de software social](/pt-br/image/mod/openclaw.6_5.webp)

### 4. Configure as skills e os hooks

Durante o processo, o sistema vai perguntar se você quer configurar as "skills" predefinidas.

*   **Instalação de skills**: você pode confirmar a instalação diretamente. O assistente costuma perguntar qual gerenciador de pacotes você quer usar; se você tiver o Node.js instalado, escolha **npm**.
*   **Selecione os recursos**: você pode escolher as skills com base nas descrições, ou simplesmente pulá-las (você sempre pode instalá-las depois na conversa).

![Configurar Skills](/pt-br/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se você quer habilitar os três plugins importantes a seguir. Recomenda-se habilitar todos:

*   **`boot-md` (Bootstrapping)**: carrega automaticamente um texto Markdown toda vez que o bot inicia. Você pode escrever regras, preferências ou o contexto do projeto aqui.
*   **`command-logger` (Command Log)**: registra as operações importantes que você faz no terminal. É muito útil para diagnosticar e revisar depois.
*   **`session-memory` (Session Memory)**: salva o estado das conversas, permitindo que o bot "lembre" os contextos anteriores depois de reiniciar.

Após a configuração, selecione **Web UI** e acesse `http://127.0.0.1:18789` no navegador para testar se a implantação deu certo.

---

Modelos locais ≠ onipotentes. Em termos de "inteligência absoluta", eles talvez ainda não alcancem os flagships da nuvem, mas nas três dimensões de **segurança, controlabilidade e baixo custo**, os modelos locais são superiores.

Quando um agente de IA começa a assumir o controle do seu computador, **privacidade e custo são com certeza mais importantes do que o ranking dos modelos.** Ollama + OpenClaw talvez não seja a solução mais chamativa, mas é a opção "tranquilizadora para uso de longo prazo".
