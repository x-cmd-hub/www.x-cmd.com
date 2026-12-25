---
url: /pt-pt/mod/ccal/cookbook-4.md
---

# Dias propícios e impróprios

Os costumes populares sobre dias propícios e impróprios só podem ser vistas como um fenómeno social e cultural, pertencente a uma forma de misticismo que não pode ser refutada. No entanto, acredito que eles servem a dois propósitos:

1.  **Aliviar a fadiga de decisão**: ao decidir onde almoçar na empresa, nós, que sofremos de fadiga de decisão, escrevemos um gerador de números aleatórios para decidir o restaurante do dia. A meu ver, dias propícios/impróprios podem servir de substituto para números aleatórios, ajudando quem tem fadiga de decisão a alocar a energia decisória nas áreas em que ela é realmente necessária.
2.  **Coordenação da comunidade**: por exemplo, eventos alegres e eventos tristes idealmente não deveriam ocorrer no mesmo dia.

É claro que minha motivação principal é a curiosidade! A curiosidade é a maior força motriz por trás deste [módulo ccal](/pt-pt/mod/ccal.md) ~

## Recursos atualmente integrados ao `x ccal`

```bash
x ccal              # Visão interativa
x ccal i            # Ver hoje
x ccal i 2008-8-8   # Ver o dia da abertura das Olimpíadas de Pequim
x ccal i 2025-6-8   # Ver 8 de junho de 2025. Nota que este dia é um dia San Niang Sha.
```

## Tabus comuns

### [San Niang Sha](https://baike.baidu.com/item/%E4%B8%89%E5%A8%98%E7%85%9E/3683402) (também chamada erroneamente de San Yang Sha)

1.  As cerimônias de casamento devem evitar os dias de San Niang Sha.
2.  História de fundo: San Niang era uma mulher solteira, independente e de mentalidade moderna, que se recusava terminantemente a tolerar demonstrações de afeto. Ao proteger as pessoas solteiras, ela acabou criando ainda mais pessoas solteiras.
3.  Diz-se que, se um casamento acontece num dia de "San Niang Sha", a energia auspiciousa da noiva fica desmedida. Por isso, a noiva deve usar um véu vermelho e ser abrigada sob um guarda-chuva vermelho durante a cerimônia.

A tradição popular diz que os dias 3, 7, 13, 18, 22 e 27 de cada mês lunar são dias de San Niang Sha. No entanto, na prática, também é preciso considerar os Céus e as Terras do dia:

```markdown
O 3º dia coincidindo com um dia Geng Wu
O 7º dia coincidindo com um dia Xin Wei
O 13º dia coincidindo com um dia Wu Shen
O 18º dia coincidindo com um dia Ji You
O 22º dia coincidindo com um dia Bing Wu
O 27º dia coincidindo com um dia Ding Wei
```

Assim, a probabilidade real de ocorrência é bem baixa. Curiosamente, em junho de 2025, o mês em que este módulo foi concluído, o 8º dia é de facto um dia de San Niang Sha.

### Yang Gong Ji

Nos dias de Yang Gong Ji, recomenda-se não realizar casamentos, obras, visitas a parentes, viagens longas ou deslocamentos demorados.

Há treze dias de Yang Gong Ji ao longo do ano: o 13º do 1º mês, o 11º do 2º mês, o 9º do 3º mês, o 17º do 4º mês, o 15º do 5º mês, o 13º do 6º mês, o 11º do 7º mês, o 29º do 7º mês, o 27º do 8º mês, o 25º do 9º mês, o 23º do 10º mês, o 21º do 11º mês e o 19º do 12º mês.

Esse costume é hoje comum em regiões como a cidade de Shijiazhuang e o condado de Lingshou, na província de Hebei, e entre o povo Hakka de Dongshan, em Chengdu, na província de Sichuan.

Referência: [Yang Gong Ji](https://baike.baidu.com/item/%E6%9D%A8%E5%85%AC%E5%BF%8C%E6%97%A5/3630656)

## Os Doze Oficiais do Dia Jian Chu

Os Doze Oficiais do Dia Jian Chu são um método tradicional chinês para escolher datas auspiciousas. Essas doze divindades, chamadas Jian, Chu, Man, Ping, Ding, Zhi, Po, Wei, Cheng, Shou, Kai e Bi, assumem a presideência dos dias em turnos, dentro de um ciclo. A divindade que preside o dia determina a auspiciousidade ou a impropriedade do dia e as atividades adequadas a ele.

A origem dos Doze Oficiais do Dia não é clara, mas pode ser rastreada até o final do período dos Estados Guerreiros. Nos "Livros dos Dias" encontrados nas lâminas de bambu de Jiudian e de Yunmeng, há doze nomes de divindades referidas como "Chu". Com base nas regiões por onde circularam, eles são divididos em Qin Chu, do Estado de Qin, e Chu Chu, do Estado de Chu. Ambas as regiões tinham doze nomes de divindades, que não eram totalmente idênticos, o que sugere uma possível origem comum. Como os calendários usados pelos Estados de Chu e de Qin eram diferentes, o mês e o dia iniciais para calcular o Jian Chu também diferiam, com uma diferença de dois meses entre eles, mas ambos seguiam um ciclo de doze dias. O "Livro dos Dias" em bambu de Qin integrou os Chu Chu e os Qin Chu.

A rima mnemônica para a auspiciousidade das doze estrelas é: "Jian, Man, Ping, Shou são negros; Chu, Wei, Ding, Zhi são amarelos; Cheng e Kai são todos usáveis; Po e Bi não devem ser encontrados."

-   **Dias de Caminho Amarelo (dias propícios)**: Chu, Wei, Ding, Zhi. Entra eles, os dias de Cheng e de Kai são particularmente adequados a todos os assuntos.
-   **Dias de Caminho Negro (dias impróprios)**: Jian, Man, Ping, Shou. Entra eles, os dias de Po e de Bi não são adequados a nenhum assunto.

| Estrela | Explicação |
| :--- | :--- |
| Jian | Refere-se ao começo de algo ainda não concluído. Todos os assuntos podem ser realizados, mas convém evitar obras. |
| Chu  | Refere-se ao sentido de eliminar. É muito auspicious para se livrar do antigo e dar as boas-vindas ao novo. |
| Man  | Refere-se ao sentido de completude. Auspicious para sacrifícios, mas impróprio para os demais assuntos. O mais inadequado para casamentos. |
| Ping | Refere-se ao sentido de lisura. Eventos alegres e tristes podem ser realizados. |
| Ding | Refere-se a tudo estar resolvido. Adequado para adoções, negócios, visitas, provas etc. Impróprio para as demais coisas infelizes. |
| Zhi  | Refere-se à teimosia e inflexibilidade em todos os assuntos. Eventos alegres e tristes devem ser evitados. |
| Cheng | Refere-se à realização de todos os assuntos. Eventos alegres e tristes podem ser realizados. |
| Shou | Refere-se ao sentido de recolher ou reunir. Só é adequado para recolha, cobrança ou enterro. Impróprio para as demais coisas infelizes. |
| Po   | Refere-se ao sentido de quebrar ou estilhaçar. Evita todos os eventos alegres e tristes. Este dia é chamado de dia Xing Po. |
| Wei  | Refere-se ao sentido de cautela em todos os assuntos. Os assuntos podem ser realizados, mas com cuidado; os assuntos maiores devem ser tratados como menores. |
| Kai  | Refere-se à abertura e lisura, tudo pode ser feito. |
| Bi   | Refere-se a estar bloqueado ou fechado. Adequado para recolha ou enterro, mas inadequado para os demais assuntos. |

**Referências:**

-   [Wikipedia: Jian Chu Twelve Deities](https://zh.wikipedia.org/wiki/%E5%BB%BA%E9%99%A4%E5%8D%81%E4%BA%8C%E7%A5%9E)
-   [Baidu Baike: Twelve Day Officers](https://baike.baidu.com/item/%E5%8D%81%E4%BA%8C%E5%BB%BA%E6%98%9F/2146343)
-   [Twelve Day Officers](https://www.huaxia.com/c/2023/06/26/1718541.shtml)

## Rokuyō

O Rokuyō apareceu pela primeira vez em "Kong Ming Liu Yao Xing" (as Seis Estrelas de Zhuge Liang), enquanto outra teoria atribui a sua criação a "Li Chunfeng" da dinastia Tang (um dos autores do Tui Bei Tu).

No Japão, depois da entrada na era Meiji, as anotações que previam a auspiciousidade e a impropriedade nos calendários foram consideradas superstição e proibidas pelo governo. Apenas o "Rokuyō" foi permitido permanecer, o que levou à sua rápida popularização entre o público japonês.

O Rokuyō japonês atual difere da versão antiga chinesa, e até difere do Rokuyō anterior ao final do período de Edo.

O `x ccal` inclui o Rokuyō japonês, em parte por curiosidade e em parte porque esses termos são usados na vida cotidiana.

**Fórmula de cálculo**: `(Mês Lunar + Dia Lunar) % 6`
Um resto zero é Taian, um resto um é Shakku, e a sequência segue abaixo.

O conteúdo a seguir tem como base o [Wikipedia em japonês: Rokuyō](https://ja.wikipedia.org/wiki/%E5%85%AD%E6%9B%9C)

### Taian: Todas as coisas em paz

Taian (たいあん) é considerado um dia adequado a todos os assuntos, o que significa "grande auspiciousidade".

É considerado o dia mais auspicious entre os Rokuyō, dito ser sortudo em todos os empreendimentos, sem resultados malsucedidos. "Taian" vem de "Tai An" (grande paz), por isso atividades como casamentos e o Jōtō-shiki (cerimônia de erguer a viga do telhado) costumam ser realizadas em dias de Taian. Muitas pessoas também escolhem esse dia para o registo de carros, a entrega de veículos, a cerimônia de fundação de prédios ou a entrega de imóveis.

### Shakku: Discórdias --

-   Inadequado para eventos alegres, assuntos oficiais, processos judiciais ou contratos. Apenas o meio-dia (11h às 13h, a hora Wu) é considerado auspicious durante o dia; o restante do tempo é impróprio.
-   Diz-se que o dia Akajita e o dia Akaguchi do Onmyōdō, ou Taishaku (dai chi, "grande vermelho"), foram combinados e se tornaram um dos Rokuyō como dia impróprio. O dia Akajita é considerado o dia presidido pela divindade Akajita, que governa o portão oeste de Júpiter. Entre as seis divindades Rakshasa subordinadas que guardam os portões, a terceira é uma presença ameaçadora, por isso processos judiciais e contratos devem ser evitados nesse dia. Além disso, o dia Akaguchi é considerado o dia presidido pela divindade Akaguchi, que governa o portão leste de Júpiter. Entre as oito grandes divindades demoníacas subordinadas, a quarta, Happatsu-sotsu, é uma presença que atrapalha as discussões das pessoas, por isso processos judiciais e contratos também devem ser evitados nesse dia. O dia Akajita tem um ciclo de 6 dias e o dia Akaguchi tem um ciclo de 8 dias, de modo que os ciclos são diferentes, mas acredita-se que esses foram resumidos e incorporados a um dos Rokuyō, tornando-se o "Shakku".
-   Como este dia contém o ideograma "chi" (vermelho), vale ter cuidado com o fogo e com objetos cortantes. Isso significa estar atento ao que está associado à "morte" neste dia.

**Diferença em relação ao dia Chiku chinês:**

-   O terceiro dia do primeiro mês lunar de cada ano (também chamado de Chi Gou Ri). Segundo os costumes tradicionais chineses, é fácil ter brigas e disputas com outras pessoas nesse dia. Para evitar convites ao conflito verbal, as pessoas não saem para visitar parentes e amigos, mas ficam em casa para adorar as divindades. Por isso, Chi Kou Ri também é chamado de "Xiao Nian Chao" (o pequeno Ano Novo).
-   [Wikipedia](https://zh.wikipedia.org/wiki/%E8%B5%A4%E5%8F%A3)

> **Comentário do autor**: adequado para ficar em casa. O melhor é nem mesmo jogar RPG.

### Senshō: quem age primeiro vence

Senshō (せんしょう ou せんかち na pronúncia japonesa) é um dia adequado para concluir tarefas cedo, incarnando o sentido de "quem age primeiro vence". Diz-se que é auspicious de manhã e impróprio à tarde. Este dia é considerado propício para resolver questões urgentes ou entrar com processos judiciais. No passado, também era escrito como "Sokki" (su xi, alegria rápida) ou "Sokichi" (ji ji, auspiciousidade imediata).

> **Comentário do autor**: não seja uma pessoa de 'esperar para ver'; compra cedo e aproveita cedo.

### Tomobiki: Resultado indefinido

-   Tomobiki (ともびき) é considerado um dia de resultado indefinido, nem bom nem ruim. Alternativamente, interpretado como "nem vitória nem derrota" ou "atrair amigos", pode ser considerado um dia propício.
-   Os dias de Tomobiki são auspicious de manhã e à noite, mas impróprios ao meio-dia.
-   Acredita-se que realizar um funeral num dia de Tomobiki vai "puxar amigos para o submundo" (isto é, a morte). Por isso, os negócios de funeral e os crematórios podem ficar fechados em dias de Tomobiki. No entanto, como o Rokuyō não tem relação com o budismo, algumas seitas (como a Jōdo Shinshū) podem realizar funerais em dias de Tomobiki. Além disso, um número crescente de prefeituras está a abolir a regra de os crematórios fecharem em dias de Tomobiki.
-   Diz-se que a superstição de evitar funerais em dias de Tomobiki nasceu da confusão com "Tomobiki" (you yi), que não tem nenhuma relação com o Rokuyō. Tomobiki (you yi) é um costume que se refere a evitar viagens na direção correspondente ao signo do dia, ou a evitar funerais nesse dia. Devido à pronúncia idêntica, acredita-se que os dois foram confundidos.
-   Além disso, ao lidar com eventos festivos, algumas pessoas interpretam o já mencionado "nem vitória nem derrota" como "harmonia conjugal" e por isso escolhem esse dia para cerimônias de casamento, ou enviam presentes de retorno de casamento nesse dia para "partilhar a felicidade".
-   Embora a leitura "ともびき" seja a comum, a sua origem é a palavra chinesa "Liú Yǐn" (liu yin). Como foi lida em japonês e recebeu os caracteres "ともびき" (you yin), ela não tem relação com o "atrair amigos". "Liú Yǐn" significa que os assuntos atuais continuam ou estagnam, e é um "dia para avaliar a situação e agir". Se as coisas estão boas, elas continuam; se estão ruins, devem ser tomadas contramedidas.

### Senpu: quem age primeiro perde --

Um dia em que questões urgentes devem ser evitadas. Diz-se que disputas e assuntos oficiais também são desfavoráveis, e o melhor é manter a calma em tudo. Significa "quem agir primeiro perde", correspondendo a Senshō. Diz-se que nos dias de Senpu, a manhã é imprópria e a tarde é auspicious.

No passado, "Senpu" às vezes era escrito como "Shōkichi" (xiao ji, auspiciousidade menor) ou "Shūkichi" (zhou ji, auspiciousidade do que cerca), e era considerado um dia propício. A interpretação atual surgiu de uma leitura forçada dos caracteres.

> **Comentário do autor**: não é preciso acordar cedo neste dia; dormir até o meio-dia afasta o desastre.

### Butsumetsu: todos os méritos se dissipam

Butsumetsu (ぶつめつ) é o dia mais impróprio entre os Rokuyō. Originalmente chamado de "Kyomō" (kyo bō, nem vitória nem derrota), mais tarde também foi chamado de "Kūbō" (kū bō). As pessoas interpretaram como se tudo estivesse vazio, então foi renomeado para "Butsumetsu" (butsu metsu, as coisas perecem), e depois transformado para significar a ausência dos méritos do Buda, usando assim o ideograma "fo" (Buda). No entanto, críticos apontam que, historicamente, a notação "fo metsu" apareceu pela primeira vez no "Banreki Ryōmen Kagami", compilado em Enkyō 4 (1747), e as edições seguintes também usaram essa notação, enquanto a notação "butsu metsu" apareceu pela primeira vez no "Ansei Zassho Banreki Taisei" (1854).

O dia de Butsumetsu é considerado inadequado a todos os assuntos. É o dia mais impróprio do Rokuyō, e existe o costume de evitar eventos festivos como casamentos. Poucas pessoas escolhem realizar casamentos nesse dia. Por isso, alguns salões de casamento oferecem descontos nos dias de Butsumetsu. Enquanto outros Rokuyō têm várias leituras, Butsumetsu tem apenas uma, "ぶつめつ".

As pessoas costumam interpretar isso literalmente como o dia do Nirvana (morte) de Buda (Shakyamuni). No "Bunsei Ni U no Toshi Nenjū Kyōkun Uta Zen", de Bunsei 2 (1819), já há uma explicação para Butsumetsu: "Diz-se ser o aniversário da morte de Buda, inadequado a todos os assuntos...". No entanto, como mencionado acima, o Rokuyō não tem origem no budismo e não tem relação com ele. Considera-se que o dia da morte de Shakyamuni é 15 de fevereiro, e é apenas uma coincidência que o 15º dia do segundo mês lunar seja sempre um dia de Butsumetsu.

Alguns também dizem: "Neste dia, é preciso ter cuidado em tudo, a doença se prolonga, mas os serviços budistas são permitidos."

Além disso, alguns interpretam "butsu metsu" (as coisas perecem) como "quando as coisas perecem, coisas novas começam", acreditando que este dia é mais adequado para começar algo novo do que o "Taian".
