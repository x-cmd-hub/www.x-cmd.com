---
url: /pt-pt/mod/apk/cookbook-1.md
---

# x apk - Melhoramento do gestor de pacotes do Alpine Linux

O Alpine Linux é apreciado pelo seu design leve e seguro, e o `apk`, o seu gestor de pacotes oficial, é igualmente conciso e eficiente. Mas às vezes queremos uma interação mais amigável, uma troca de mirror mais fácil e uma proteção de segurança mais proativa. `x apk` foi feito para isso, trazendo uma experiência nova sobre o `apk` nativo.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## Exploração interativa: navega pelos pacotes como numa loja de aplicações

Esquece os dias de decorar nomes exatos de pacotes! Basta executar `x apk` e tu entras numa interface interativa de exploração de pacotes (usando por defeito a poderosa ferramenta `fzf`). Nela tu podes:

*   **Pesquisa difusa:** digita palavras-chave em tempo real para filtrar a lista de pacotes dinamicamente.
*   **Pré-visualização ao vivo:** seleciona um pacote e as informações detalhadas aparecem instantaneamente no painel à direita.
*   **Ações práticas:** depois de escolher um pacote, tu podes selecionar diretamente a instalação ou ver mais detalhes.

> Se tu não tiveres o `fzf` instalado, o `x-cmd` descarrega e inicia o `fzf` automaticamente quando tu executas `x apk`, sem necessidade de pré-instalação manual.

```sh
x apk
```

![x apk](/pt-pt/image/mod/apk.1_1.webp)

Essa abordagem interativa derruba bastante a barreira para encontrar e instalar pacotes, especialmente útil quando tu não tens certeza do nome exato do pacote.

## Troca de mirror num clique: Adeus aos downloads lentos

Em algumas redes, conectar direto às fontes oficiais do Alpine pode demorar. `x apk` integra de forma cuidadosa a gestão de mirrors, permitindo que tu troques facilmente para mirrors mais rápidos.

Queres ver quais espelhos de mirror são recomendados?

```sh
x apk mirror ls
```

Depois de executar este comando, tu verás uma lista parecida com a abaixo, com as fontes oficiais e os mirrors mais usados, como Alibaba Cloud, Huawei Cloud, Tsinghua University etc.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

Depois de encontrar o mirror que tu preferes (por exemplo, o `tuna` da Tsinghua), um único comando completa a troca:

```sh
x apk mirror set tuna
```

O `x apk` faz backup automaticamente da tua configuração original, modifica o ficheiro `/etc/apk/repositories` e executa `apk update` para atualizar o índice. A partir daí, aproveita velocidades de download altíssimas! Para restaurar a fonte oficial, usa `x apk mirror unset`.

## Varredura de segurança: defesa proativa, evitando problemas antes que aconteçam

A segurança da cadeia de suprimentos de software está cada vez mais importante. Existem vulnerabilidades conhecidas nos pacotes instalados no teu sistema? `x apk` integra o `osv-scanner`, permitindo que tu varrer com praticidade os pacotes instalados e as tuas dependências à procura de falhas de segurança.

```sh
x apk osv
```

Este comando analisa o ficheiro `/lib/apk/db/installed` e envia a lista de pacotes instalados ao OSV-Scanner para verificação. Após a varredura, ele relata as potenciais vulnerabilidades encontradas, ajudando-te a avaliar os riscos e tomar as medidas adequadas (como atualizar pacotes) em tempo hábil. Isso é essencial para manter a segurança do sistema.

::: tip
`x apk` aprimora muito a experiência do `apk` nativo com a sua interface interativa, a gestão de mirrors e a varredura de segurança integrada. Sejas tu novo no Alpine ou um utilizador de longa data, `x apk` ajuda-te a gerir os teus pacotes de forma mais eficiente e segura. Experimenta!
:::
