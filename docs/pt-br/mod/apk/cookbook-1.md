---
url: /pt-br/mod/apk/cookbook-1.md
---

# x apk - Aprimoramento do gerenciador de pacotes do Alpine Linux

O Alpine Linux é apreciado por seu design leve e seguro, e o `apk`, seu gerenciador de pacotes oficial, é igualmente conciso e eficiente. Mas às vezes queremos uma interação mais amigável, uma troca de mirror mais fácil e uma proteção de segurança mais proativa. `x apk` foi feito para isso, trazendo uma experiência nova sobre o `apk` nativo.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## Exploração interativa: navegue pelos pacotes como em uma loja de aplicativos

Esqueça os dias de decorar nomes exatos de pacotes! Basta rodar `x apk` e você entra numa interface interativa de exploração de pacotes (usando por padrão a poderosa ferramenta `fzf`). Nela você pode:

*   **Busca difusa:** digite palavras-chave em tempo real para filtrar a lista de pacotes dinamicamente.
*   **Pré-visualização ao vivo:** selecione um pacote e as informações detalhadas aparecem instantaneamente no painel à direita.
*   **Ações práticas:** depois de escolher um pacote, você pode selecionar diretamente a instalação ou ver mais detalhes.

> Se você não tiver o `fzf` instalado, o `x-cmd` baixa e inicia o `fzf` automaticamente quando você executa `x apk`, sem necessidade de pré-instalação manual.

```sh
x apk
```

![x apk](/pt-br/image/mod/apk.1_1.webp)

Essa abordagem interativa derruba bastante a barreira para encontrar e instalar pacotes, especialmente útil quando você não tem certeza do nome exato do pacote.

## Troca de mirror em um clique: Adeus aos downloads lentos

Em algumas redes, conectar direto às fontes oficiais do Alpine pode demorar. `x apk` integra de forma cuidadosa o gerenciamento de mirrors, permitindo que você troque facilmente para mirrors mais rápidos.

Quer ver quais espelhos de mirror são recomendados?

```sh
x apk mirror ls
```

Depois de executar este comando, você verá uma lista parecida com a abaixo, com as fontes oficiais e os mirrors mais usados, como Alibaba Cloud, Huawei Cloud, Tsinghua University etc.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

Depois de encontrar o mirror que você prefere (por exemplo, o `tuna` da Tsinghua), um único comando completa a troca:

```sh
x apk mirror set tuna
```

O `x apk` faz backup automaticamente da sua configuração original, modifica o arquivo `/etc/apk/repositories` e executa `apk update` para atualizar o índice. A partir daí, aproveite velocidades de download altíssimas! Para restaurar a fonte oficial, use `x apk mirror unset`.

## Varredura de segurança: defesa proativa, evitando problemas antes que aconteçam

A segurança da cadeia de suprimentos de software está cada vez mais importante. Existem vulnerabilidades conhecidas nos pacotes instalados no seu sistema? `x apk` integra o `osv-scanner`, permitindo que você varrer com praticidade os pacotes instalados e suas dependências em busca de falhas de segurança.

```sh
x apk osv
```

Este comando analisa o arquivo `/lib/apk/db/installed` e envia a lista de pacotes instalados ao OSV-Scanner para verificação. Após a varredura, ele relata as potenciais vulnerabilidades encontradas, ajudando você a avaliar os riscos e tomar as medidas adequadas (como atualizar pacotes) em tempo hábil. Isso é essencial para manter a segurança do sistema.

::: tip
`x apk` aprimora muito a experiência do `apk` nativo com sua interface interativa, o gerenciamento de mirrors e a varredura de segurança integrada. Seja você novo no Alpine ou um usuário de longa data, `x apk` ajuda você a gerenciar seus pacotes de forma mais eficiente e segura. Experimente!
:::
