---
url: /pt-br/mod/smart/cookbook-1.md
---

# x smart - Seu assistente de saúde de disco no terminal

A saúde do disco é essencial para garantir a segurança dos dados e a operação estável do sistema. O `smartctl` é uma poderosa ferramenta de linha de comando para monitorar e relatar dados SMART (Self-Monitoring, Analysis, and Reporting Technology) de discos rígidos (HDDs) e discos de estado sólido (SSDs). No entanto, usar o `smartctl` diretamente exige instalação manual, lembrar de parâmetros de comando complexos e especificar caminhos de dispositivos, o que pode ser uma barreira para quem não conhece os sistemas Linux/Unix.

O `x smart` foi criado para resolver esses pontos problemáticos. É uma ferramenta de saúde de disco no terminal para todos os usuários, dedicada a oferecer uma experiência conveniente e intuitiva de verificação de saúde de disco na sua linha de comando. Com o `x smart`, você não precisa instalar o `smartctl` nem lembrar de caminhos de dispositivos para ver rapidamente as informações SMART do disco.

::: warning
O comando smartctl precisa rodar com privilégios de root para acessar os dados SMART do disco. Se você é usuário de Linux, o x smart chama automaticamente o módulo sudo para rodar os comandos, sem precisar adicionar o prefixo sudo manualmente
:::

## Início rápido: visão geral interativa dos discos

O uso mais comum e intuitivo do `x smart` é rodar o comando diretamente, o que lista os dispositivos de disco locais em modo interativo, facilitando a seleção do disco que você quer verificar.

```sh
# Equivalente a x smart --app
x smart
```

![smart_app](/pt-br/image/mod/smart.1.webp)

Este comando lista todos os dispositivos de disco disponíveis e pede que você selecione qual disco verificar. Depois da seleção, as informações SMART detalhadas desse disco são exibidas.

## Ver as informações SMART de um disco específico

Se você quiser saber os detalhes de um disco específico, basta adicionar o parâmetro `-a` e o caminho do dispositivo depois do `x smart`:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/pt-br/image/mod/smart.2.webp)

Este comando exibe as informações SMART detalhadas do disco especificado, iguais às exibidas depois de selecionar um disco no modo interativo. É muito útil para automação em scripts ou para verificar rapidamente discos específicos. Caminhos de dispositivo comuns incluem `/dev/sda`, `/dev/nvme0n1` no Linux e `/dev/disk0` no macOS.

## Combine com a IA para uma análise inteligente da saúde do disco

A força do `x smart` está não só em obter os dados brutos, mas também na integração perfeita com os módulos de IA do `x-cmd` (como `@gemini`) para analisar e relatar os dados de saúde do disco de forma inteligente.

### Gerar um relatório de saúde do disco

Você pode canalizar (`|`) a saída do `x smart` diretamente para o módulo "@gemini", deixando a IA gerar um relatório profissional de saúde do disco para você.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/pt-br/image/mod/smart.3.webp)

Este comando usa os dados SMART de `/dev/disk0` como entrada, e o `@gemini` analisa o status de saúde do disco com base nesses dados, gerando um relatório fácil de entender que identifica possíveis problemas e recomendações.

### Discussão interativa sobre o status do disco

Se você quiser se aprofundar em uma métrica específica do disco ou tiver dúvidas sobre o relatório, pode ter uma conversa interativa com a IA.

```sh
x smart -a /dev/disk0 | @gemini
```

Depois de rodar este comando, o `@gemini` inicia uma sessão interativa com os dados SMART do disco já carregados. Você pode fazer perguntas diretamente à IA, como "What is the health status of this disk?", "What does the `Reallocated_Sector_Ct` attribute represent?" ou "Should I be concerned about `Current_Pending_Sector`?", e a IA dará respostas profissionais com base nos dados.

## Buscar na documentação oficial do smartmontools.com

Quando encontrar atributos ou códigos de erro desconhecidos ao ver os dados SMART, ou quiser saber mais sobre o `smartctl`, o `x smart` oferece uma função conveniente de busca na documentação oficial.

```sh
x smart : disk health
```

Este comando usa o DuckDuckGo para buscar o conteúdo "disk health" no site `smartmontools.com`, apresentando os resultados de busca em um formato de tabela interativo. Você pode navegar facilmente pelos resultados para encontrar os materiais oficiais de que precisa.

::: tip
O x smart pode ser combinado com módulos de IA para analisar automaticamente o status de saúde do disco
:::

## Mais informações

Visite nossa página inicial para mais informações: https://x-cmd.com/mod/smart
