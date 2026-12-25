---
url: /pt-pt/mod/openclaw/cookbook-7.md
---

## 🛠️ Início rápido: monta o teu assistente de IA privado

::: danger ⚠️ Aviso de segurança
OpenClaw (anteriormente Clawdbot) e os recursos relacionados a agentes podem trazer certos riscos.<br>Para evitar que os agentes saiam do controlo ou fiquem a correr continuamente, o X-CMD fornece a ferramenta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta ferramenta pode funcionar como um "freio de emergência" e realizar as seguintes operações:
- Desligamento forçado: encerra imediatamente todos os processos do agente relacionados;
- Preservação de dados: arquiva os dados de memória do agente;
- Limpeza completa: apaga o diretório de execução original, eliminando o risco de recuperação automática.

Leitura relacionada: [[0201] Não usa clawdbot openclaw como root! x-cmd 0.7.15, um comando para encerrar todos os Agents em execução](https://x-cmd.com/blog/260201)
:::

### 🛠️ Instalar o OpenClaw

Com o x-cmd, tu podes instalar dependências e ferramentas de Skill com um único comando, simplificando o processo complexo de instalação num único passo:

```sh
x openclaw --install
```

⚠️ Embora o OpenClaw seja extremamente poderoso, a adaptação dele ao ecossistema local ainda não é perfeita, e ele envolve permissões sensíveis de controlo do computador. **É fortemente recomendado não instalá-lo em computadores pessoais que contenham dados importantes.**

---

### Usa o Ollama para impulsionar o OpenClaw

Se tu não tens o Ollama, pode instalá-lo com `x ollama install`.

#### 1. Descarregar um modelo local

Para uma verificação rápida, vamos usar o llama3.2:3b nesta demonstração:

```bash
x ollama pull llama3.2:3b
```

Recomendação oficial: para uma execução lógica melhor, recomenda-se usar modelos com uma janela de contexto grande (64k tokens ou mais é o sugerido).

#### 2. Configuração e início num clique

Um único comando conclui a configuração e inicia o gateway:

```bash
x ollama launch openclaw
```

![Usando o Ollama](/pt-pt/image/mod/openclaw.7_1.webp)

Na interface interativa de terminal que abrir, confirma o modelo e pressiona Tab para seguir para a próxima etapa:

- Para utilizadores que já inicializaram o OpenClaw: o OpenClaw chama diretamente o modelo local selecionado para iniciar o gateway. Depois tu podes aceder `http://127.0.0.1:18789` no navegador para testar se a implantação deu certo.
- Para quem usa o OpenClaw pela primeira vez: o sistema deteta as configurações ausentes e entra automaticamente no modo "Onboarding Wizard" para guiar-te na inicialização. Tu podes seguir os passos abaixo para concluir a configuração.

### Configurar o OpenClaw (primeiro uso)

Se esta é a tua primeira vez executando, segue estes passos para concluir as configurações principais:

#### 1. Escolhe o modo de configuração

Depois de ler e aceitar os termos, selecionamos "Quickstart":

*   **Quickstart**: guia-te automaticamente pela configuração principal, que pode ser modificada depois com o comando `configure`.
*   **Manual**: adequado para utilizadores avançados que quiserem personalizar as configurações detalhadas.

#### 2. Seleciona o teu modelo de IA

Na etapa "Config handling", escolhe "Usa existing values" para usar o modelo Ollama especificado no comando `launch`.

#### 3. Salta a configuração de software sociais (opcional)

O assistente vai perguntar se tu queres configurar software sociais. Para colocar o processo funcionando rapidamente, podemos **saltar esta etapa** por enquanto e priorizar deixar a interface web funcionando.

![Configuração de software social](/pt-pt/image/mod/openclaw.6_5.webp)

### 4. Configura as skills e os hooks

Durante o processo, o sistema vai perguntar se tu queres configurar as "skills" predefinidas.

*   **Instalação de skills**: tu podes confirmar a instalação diretamente. O assistente costuma perguntar qual gestor de pacotes tu queres usar; se tu tiveres o Node.js instalado, escolhe **npm**.
*   **Seleciona os recursos**: tu podes escolher as skills com base nas descrições, ou simplesmente pulá-las (tu sempre podes instalá-las depois na conversa).

![Configurar Skills](/pt-pt/image/mod/openclaw.2_2.webp)

Por fim, o assistente vai perguntar se tu queres ativar os três plugins importantes a seguir. Recomenda-se ativar todos:

*   **`boot-md` (Bootstrapping)**: carrega automaticamente um texto Markdown toda vez que o bot inicia. Tu podes escrever regras, preferências ou o contexto do projeto aqui.
*   **`command-logger` (Command Log)**: regista as operações importantes que tu fazes no terminal. É muito útil para diagnosticar e revisar depois.
*   **`session-memory` (Session Memory)**: guarda o estado das conversas, permitindo que o bot "lembre" os contextos anteriores depois de reiniciar.

Após a configuração, seleciona **Web UI** e acesse `http://127.0.0.1:18789` no navegador para testar se a implantação deu certo.

---

Modelos locais ≠ onipotentes. Em termos de "inteligência absoluta", eles talvez ainda não alcancem os flagships da nuvem, mas nas três dimensões de **segurança, controlabilidade e baixo custo**, os modelos locais são superiores.

Quando um agente de IA começa a assumir o controlo do teu computador, **privacidade e custo são com certeza mais importantes do que o ranking dos modelos.** Ollama + OpenClaw talvez não seja a solução mais chamativa, mas é a opção "tranquilizadora para uso de longo prazo".
