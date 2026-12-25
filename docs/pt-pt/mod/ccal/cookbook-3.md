---
url: /pt-pt/mod/ccal/cookbook-3.md
---

# Sistemas de cronologia

## Nosso país adota o calendário gregoriano

O calendário gregoriano, conhecido como calendário ocidental durante a dinastia Qing, é o calendário padrão usado na China. Depois da fundação da República da China, o senhor Sun Yat-sen, ao assumir a presidência provisória, emitiu imediatamente a "Ordem para Adotar o Calendário Solar".

Em 27 de setembro de 1949, a Primeira Sessão Plenária da Conferência Política Consultiva do Povo Chinês decidiu que a República Popular da China adotaria o sistema de cronologia da Era Comum (AD), universalmente usado.

> **AD 1 == Yuanshi 1**: o imperador Ping da dinastia Han, Liu Kan, subiu ao trono no ano anterior à Era Comum 1 (BC 1). Por ser jovem, Wang Mang exercia o poder e mudou o nome da era para [`Yuanshi`](https://baike.baidu.com/item/%E5%85%83%E5%A7%8B/3167180) no ano seguinte (isto é, Era Comum 1). Portanto, o `primeiro ano de Yuanshi` do imperador Ping da dinastia Han é a `Era Comum 1`. Isso acrescenta mais uma peça de evidência ao argumento de que `[Wang Mang era um viajante do tempo](https://www.bing.com/search?q=王莽是个穿越者)`.

## Não existe ano zero na Era Comum e a representação numérica dos anos a.C.

O sistema de cronologia da Era Comum designa o ano do nascimento de Jesus como o primeiro ano, isto é, a Era Comum 1 (AD 1). O ano anterior à Era Comum 1 (BC 1) é o ano anterior ao primeiro ano, e não a Era Comum 0.
Portanto, o ano seguinte ao BC 1 é o AD 1.

Para facilitar o cálculo, para os anos anteriores à Era Comum usa-se um sinal negativo, e o valor numérico é aumentado num:

| Evento | Representação numérica | Cronologia da Era Comum |
| :--- | :--- | :--- |
| Artigo escrito | 2025 | AD 2025 |
| Nascimento de Jesus, o imperador Ping da dinastia Han muda a era (ano 1 de Yuanshi) | 1 | AD 1 |
| Qin Shi Huang destrói Qi e unifica a China | -220 | BC 221 |
| Batalha de Muye, o rei Wu conquista Yin | -1045 | BC 1046 |

Isso também **dá origem** a uma pergunta — o século 21 começa em 2000 ou em 2001?

Os documentos oficiais em geral reconhecem 2001 como o primeiro ano do século 21 e 2000 como o último ano do **século 20**. Por exemplo, o [Discurso de Ano Novo de 2001: Vamos criar juntos um belo novo século](https://www.gov.cn/gongbao/content/2001/content_61231.htm) menciona "estender as congratulações pelo primeiro Ano Novo do novo século".

## Cronologia de Xuanyuan (Imperador Amarelo), calendário taoista

1.  Usa o calendário lunar tradicional chinês, e não o calendário gregoriano.
2.  Segundo os ensinamentos taoistas, o Imperador Amarelo começou a reinar aos 20 anos de idade, o que corresponde a 2697 a.C.
3.  Portanto, a fórmula é `(Calendário Lunar) Ano + 2697 Anos`.

-   [Baidu Baike sobre a "Cronologia do Imperador Amarelo"](https://baike.baidu.com/item/%E9%BB%84%E5%B8%9D%E7%BA%AA%E5%B9%B4/3152927)
-   [Proposta da CPPCC: proposta para estabelecer a cronologia de Xuanyuan (XY)](https://ihistory.ifeng.com/mip/43334638/news.shtml)

Divergências:

1.  O processo de cálculo não é necessariamente aceite de forma ampla. A era é distante, e os textos históricos podem conter erros ou falsificações, sem suporte arqueológico, o que torna difícil a unificação.
2.  A "Ordem para Adotar o Calendário Solar" do senhor Sun Yat-sen também introduziu a cronologia do Imperador Amarelo como referência. A "Circular sobre Mudança de Calendário e Era" estipulou: "A República da China adotará o calendário solar, tendo o 4609º ano da era do Imperador Amarelo, que é o 13º dia do 11º mês do ano Xinhai, como o primeiro dia do primeiro ano da República da China."
3.  O calendário do Imperador Amarelo amplamente usado tem base no calendário lunar, mas a proposta da CPPCC mencionada acima, para ser compatível com o calendário gregoriano, usa diretamente `(Calendário Gregoriano) Ano + 2697`.

Abordagem atual:

1.  Acredito que, assim como os Céus e as Terras, o calendário do Imperador Amarelo tem mais a ver com o culto à cultura tradicional.
2.  Como o calendário gregoriano é amplamente usado, mudar a era traria custos. Portanto, o papel da cronologia do Imperador Amarelo não é de uso prático, mas de tributo.
3.  Dado isso, ela deve ser levada adiante de forma consistente, usando o calendário lunar tradicional chinês como base para a cronologia do Imperador Amarelo. A implementação atual do [`x ccal`](/pt-pt/mod/ccal.md) **calcula a cronologia do Imperador Amarelo com base no calendário lunar**.

Adotamos o termo mais conciso `Xuanyuan xxxx Ano`:

1.  `(O Imperador Amarelo) recebeu o estado em Youxiong, residiu no Monte Xuanyuan, tomando-o como seu nome e também como seu apelido.`
2.  Consulta a [Wikipedia](https://zh.wikipedia.org/wiki/%E9%BB%84%E5%B8%9D) para referência.
3.  A lenda diz que ele nasceu no terceiro dia do terceiro mês lunar; um provérbio popular diz: "No segundo dia do segundo mês, o dragão ergue a cabeça; no terceiro dia do terceiro mês, Xuanyuan nasce."

## Calendário budista

1.  O ano do Nirvana de Buda (Shakyamuni) é o primeiro ano do calendário budista — 543 a.C.
2.  Surgem divergências sobre usar o ano do calendário gregoriano ou do lunar. Nota que os fusos horários de países diferentes podem gerar diferenças na data da lua cheia.
3.  A data específica do Nirvana de Buda (Dia de Vesak) varia entre as diferentes tradições budistas. Por exemplo, as regiões budistas do Theravada (como a Tailândia, o Sri Lanka etc. e partes de Yunnan, na China) costumam fixá-la no décimo quinto dia do quarto mês lunar (o dia da lua cheia do quarto mês), enquanto o Japão a designa como 8 de abril do calendário gregoriano.

Como o [`x ccal`](/pt-pt/mod/ccal.md) é voltado principalmente para os utilizadores chineses, a sua implementação usa o ano do Nirvana de Buda (543 a.C.) como o primeiro ano do calendário budista. Quanto à data específica do Nirvana de Buda (Dia de Vesak), a data difere entre as tradições; por exemplo, as regiões budistas do Theravada costumam fixá-la no décimo quinto dia do quarto mês lunar.

**Primeira Conferência Budista:**

-   [Site da conferência](https://wfbhq.org/general-conference-detail.php?id=015000018)
-   [Comunicado da conferência](https://wfbhq.org/uploads/conferences/015000018/01505/Resolution-1st.pdf)
-   [Ata da conferência](https://wfbhq.org//uploads/conferences/015000018/01507/Record-of-Proceedings-1st.pdf)

> Citação: A Conferência também pediu aos governos dos países onde existem comunidades budistas que reconheçam o primeiro dia de lua cheia de maio como Dia de Buda ou Dia de Vesak.

Esta citação refere-se a uma resolução da Primeira Conferência da Fellowship Mundial dos Budistas sobre a data do Dia de Vesak, sugerindo que o primeiro dia de lua cheia de maio no calendário gregoriano seja reconhecido como Dia de Vesak; esse é o dia do Nirvana, que é o primeiro dia do primeiro ano do calendário budista.

**Artigo de divulgação científica citado neste texto:**

[Em que calendário o "Dia de Buda" é comemorado?](https://www.163.com/dy/article/F6AG8O7L05239F82.html)
