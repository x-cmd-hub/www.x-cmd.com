---
url: /pt-pt/mod/wifi/cookbook-1.md
---

# Não apenas ver informações de WiFi — analisa, conecta e gere as redes salvas

Os comandos de WiFi no macOS são longos e difíceis de lembrar — o `networksetup` precisa de uma sequência enorme de parâmetros só para analisar, e o `airport` exige descobrir o caminho dele primeiro. Fazendo operações no local ou ajudando alguém a diagnosticar problemas de rede? Tu nunca vais lembrar desses comandos.

O `x wifi` não apenas mostra informações — ele analisa, conecta e gere as redes salvas. A força do sinal é codificada por cor, então tu não precisas adivinhar qual sinal é mais forte.

## Início rápido

```bash
x wifi                        # informações do adaptador + redes disponíveis
```

![x wifi](/pt-pt/image/mod/wifi.1_1.webp)

Subcomandos organizados por finalidade:

- **`x wifi`**: informações do adaptador + redes disponíveis, uma visão rápida do ambiente WiFi atual
- **`x wifi scan`**: varre os APs por perto, com a força do sinal codificada por cor
- **`x wifi connect SSID password`**: conecta direto ao WiFi
- **`x wifi prefer ls`**: lista todas as redes salvas

## Perguntas frequentes

### Q: Muitos SSIDs aparecem como `<redacted>` nos resultados do scan?

Essa é uma restrição de privacidade do macOS. A partir do macOS 10.15, aplicações sem os Serviços de Localização habilitados não conseguem aceder aos SSIDs de WiFi. Solução: vai em Ajustes do Sistema → Privacidade e Segurança → Serviços de Localização e habilita os Serviços de Localização para a tua aplicação de terminal (Terminal, iTerm2 etc.).

### Q: Qual a diferença entre stat e scan?

- **`x wifi stat`**: mostra todas as redes disponíveis (ligação atual + analisadas), com a ligação atual marcada por `*` na coluna CUR, além do tipo de adaptador e informações de status
- **`x wifi scan`**: analisa apenas as redes por perto, com uma coluna SAVED extra que marca as redes conhecidas ou preferidas
- Resumindo: stat foca no "a que estou conectado", scan foca no "o que está ao meu redor"

### Q: Como me conecto a uma rede corporativa (EAP / 802.1X)?

O `x wifi connect` tem suporte a atualmente apenas WPA/WPA2 Personal (autenticação predefinida por palavra-passe). Ele não tem suporte a autenticação corporativa EAP/802.1X (como PEAP, EAP-TLS, EAP-TTLS etc.).
