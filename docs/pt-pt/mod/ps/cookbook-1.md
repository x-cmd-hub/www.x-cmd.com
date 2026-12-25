---
url: /pt-pt/mod/ps/cookbook-1.md
---

# x ps - o teu visualizador de processos de nova geração

Em sistemas Linux ou macOS, o comando `ps` é um velho amigo para ver os processos em execução. Mas às vezes a saída bruta do `ps` é carregada de informação e não muito intuitiva para filtrar e operar. Agora, com o `x ps`, tu podes gerir e entender melhor os processos do teu sistema de um jeito mais moderno e amigável. O `x ps` não só fornece informações claras sobre os processos, como também permite operações interativas e conversão fácil de formato de saída.

## Navegador de processos interativo: `x ps`

Cansado de rolar listas longas de processos no terminal? Basta executar o comando `x ps`, e ele abre um navegador de processos interativo para ti!

```sh
x ps
```

![ps.1_1](/pt-pt/image/mod/ps.1_1.webp)
<!-- *(Diagrama: a interface real exibirá a lista de processos e as opções de operação)* -->

Essa interface interativa (normalmente baseada em `x csv app`) exibe as informações de processo num formato de tabela claro, como PID, uso de CPU, uso de memória, hora de início, detalhes do comando e mais. Melhor ainda, tu podes:

:::: ul
::: li **Navegar**
Percorre a lista de processos com as setas do teclado.
:::
::: li **Agir sobre um processo**
Depois de escolher uma linha, um menu costuma permitir que tu:

- Inspecionar os detalhes daquele PID
- Enviar sinais (TERM, INT, KILL, …)
- Executar outras ações rápidas

:::
::::

::: tip
É como adicionar um frontend gráfico ao teu comando `ps`, mas ele continua a correr no teu terminal — leve e eficiente.
:::

## Saída em formato CSV: `x ps --csv`

Quando tu precisas usar as informações de processo para processamento em scripts, análise de dados ou importação em folhas de cálculo, o formato CSV (Comma-Separated Values) é sem dúvida a melhor escolha. O `x ps` oferece uma opção `--csv` conveniente para converter as informações de processo em CSV estruturado com um clique.

```sh
x ps --csv
```

![ps.1_2](/pt-pt/image/mod/ps.1_2.webp)
<!-- *(Diagrama: mostrando o resultado de ps aux convertido para o formato CSV)* -->

::: tip
Essa saída formatada é muito conveniente para o processamento automatizado posterior.
:::

## Pipes e saída JSON: `ps -ef | x ps --tojson`

A força do `x ps` também está na sua capacidade de se combinar perfeitamente com comandos `ps` tradicionais e outras ferramentas por meio de pipes. Se tu estás habituado à saída do `ps -ef`, ou precisas de converter as informações de processo para o formato JSON para chamadas de API ou aplicações web, o `x ps` resolve isso com facilidade.

```sh
ps -ef | x ps --tojson
```

![ps.1_3](/pt-pt/image/mod/ps.1_3.webp)
<!-- *(Diagrama: mostrando a saída de ps -ef convertida para o formato JSON)* -->

Este comando faz várias coisas:

1.  `ps -ef`: primeiro, executa o comando predefinido `ps -ef`, exibindo as informações brutas dos processos.
2.  `|`: passa a saída do `ps -ef` para o próximo comando através de um pipe.
3.  `x ps --tojson`: o `x ps` recebe a entrada do pipe e a converte de forma inteligente para o formato JSON. Por dentro, ele tenta analisar a entrada num formato parecido com o do ps, depois converte para CSV e, por fim, gera o JSON.

---

O `x ps` amplia bastante a usabilidade e a funcionalidade do comando `ps` tradicional ao oferecer uma interface interativa e uma conversão flexível de formatos. Seja para ver e gerir processos no dia a dia ou para necessidades mais complexas de automação em scripts, o `x ps` pode deixar a tua experiência na linha de comandos mais eficiente e agradável. Experimenta agora mesmo!
