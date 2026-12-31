---
url: /pt-br/mod/free/cookbook-5.md
---

# Por que as estatísticas de memória do ps e do top são sempre imprecisas? O x free tem a resposta com o PSS

Você talvez já tenha notado isso: a memória somada de todos os processos dá várias vezes a RAM física real. Esse é um defeito inerente do método de contabilização RSS (Resident Set Size) usado por padrão pelo `ps` e pelo `top`.

O x free usa PSS por padrão para calcular a memória dos processos, evitando essa armadilha.

## PSS vs RSS

- **RSS**: conta em dobro a memória compartilhada, o que leva a números inflados
- **PSS**: divide a memória proporcionalmente, mais perto do valor real

## O exemplo do PostgreSQL

![x free](/pt-br/image/mod/free.1_2.webp)

Pense no PostgreSQL. Esse banco depende muito de memória compartilhada — uma única consulta de tabela ou um acerto de cache pode envolver dezenas de processos lendo e escrevendo a mesma região de memória ao mesmo tempo.

No ps, você pode ver o RSS de todos os processos postgres somando 413 MB, mas o x free reporta apenas 112 MB usando PSS.

O motivo é que o RSS conta em dobro os segmentos de memória compartilhada. Cada processo postgres inclui essa memória compartilhada no seu próprio RSS, então o total acaba inflado em quase 4x. Com a contabilização por PSS do x free, a memória compartilhada é dividida proporcionalmente entre os processos que a usam — 413 MB no RSS viram cerca de 112 MB no PSS, muito mais perto do uso real de memória física.

Então, quando você vir "a máquina ainda tem RAM livre, mas a memória somada dos processos está nas alturas", pode apostar que o culpado é o RSS.

## Perguntas frequentes (FAQ)

### Q: Por que a memória total dos processos passa várias vezes da RAM física real?

Esse é um defeito inerente do RSS. O RSS conta a memória residente real de cada processo, mas bibliotecas compartilhadas e segmentos de memória compartilhada são contados de novo para cada processo que os usa. Pegue uma biblioteca compartilhada de 50MB carregada por 4 processos — o RSS conta como 200MB. O PSS divide a memória compartilhada proporcionalmente, contando como 50MB no total (12,5MB por processo), e a soma do PSS de todos os processos bate com a memória física real.

### Q: Por que o PostgreSQL é especialmente afetado?

O PostgreSQL usa muito memória compartilhada — dados de tabelas, buffers e índices vivem todos em regiões compartilhadas. Quanto mais processos envolvidos, mais vezes o RSS conta a mesma memória em dobro, amplificando o erro. O PSS dá uma visão precisa.

### Q: Quando devo olhar o PSS em vez do RSS?

Quando você suspeita que a máquina está com pouca memória mas não consegue identificar nenhum vilão óbvio, ou quando quer analisar com precisão o tamanho real de memória de um processo específico — troque para o x free e ele vai mostrar um número mais preciso.
