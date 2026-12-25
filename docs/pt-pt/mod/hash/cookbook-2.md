---
url: /pt-pt/mod/hash/cookbook-2.md
---

# O MD5 é seguro?

No campo da segurança da informação, o armazenamento e a proteção de palavras-passe constituem uma questão central. O MD5 (Message-Digest Algorithm 5), como função de hash amplamente usada, frequente torna-se objeto de discussão quanto à sua segurança: "o MD5 é seguro?" Essa pergunta não tem uma resposta simples de "sim" ou "não"; depende do cenário de aplicação e do método de implementação. Este artigo vai aprofundar a segurança do MD5 e explorar as práticas mais seguras do que devemos adotar para o armazenamento moderno de palavras-passe e a verificação de integridade de dados.

## TLDR

1.  Para cenários de digest de informação, ainda tem utilidade (mas fique atento ao risco de colisão; não é adequado a cenários de alta segurança).
2.  Para armazenamento de palavras-passe — inseguro.
3.  Para prevenção de adulteração de informação — vulnerável a colisões de hash, inseguro.

## A natureza e as limitações do MD5

O MD5 é uma função de hash criptográfica que recebe uma entrada de comprimento arbitrário (como uma palavra-passe ou um ficheiro) e produz uma saída de comprimento fixo (128 bits, normalmente representada como uma string hexadecimal de 32 caracteres), conhecida como valor de hash ou resumo da mensagem. O MD5 foi projetado originalmente para a verificação de integridade de dados, ou seja, comparar o valor MD5 de um ficheiro para confirmar se ele foi adulterado durante a transmissão.

**Características do MD5:**
1.  **Função unidirecional:** Teoricamente, é impossível derivar a entrada original a partir do valor de hash.
2.  **Comprimento fixo de saída:** Independentemente do comprimento da entrada, o valor de hash da saída tem comprimento fixo.
3.  **Efeito avalanche:** Mesmo uma pequena mudança na entrada original resulta num valor de hash drasticamente diferente.
4.  **Computação rápida:** o MD5 é altamente eficiente em termos de computação.

No entanto, a "rapidez" e a "natureza unidirecional" do MD5 se transformam, paradoxalmente, em vulnerabilidades de segurança nos cenários de armazenamento de palavras-passe.

## MD5 para armazenamento de palavras-passe: por que não é mais recomendado

Antigamente, o MD5 era amplamente usado para armazenamento de palavras-passe por causa da tua propriedade unidirecional. Os desenvolvedores acreditavam que, guardando apenas o hash MD5 de uma palavra-passe, os atacantes não conseguiriam obter diretamente as palavras-passe dos utilizadores mesmo que a base de dados vazasse. No entanto, com os avanços da capacidade computacional e das técnicas de ataque, o MD5 deixou de ser considerado um algoritmo seguro de hash de palavra-passe, ainda mais sem medidas protetoras adicionais.

**O principal motivo está no "ataque de tabela arco-íris":**

Uma tabela arco-íris é uma tabela pré-computada de valores de hash e das respetivas entradas originais (as palavras-passe). Como o cálculo do MD5 é muito rápido, os atacantes podem pré-gerar uma base de dados gigantesco com palavras-passe comuns e os respetivos valores MD5. Uma vez obtidos os valores MD5 vazados, os atacantes encontram rapidamente a palavra-passe original correspondente basta consultar a tabela arco-íris, sem precisar de cálculos complexos.

Por exemplo, se a tua palavra-passe é "password123", o valor de hash MD5 dela é `202cb962ac59075b964b07152d234b70`. Um atacante só precisa de consultar esse valor de hash numa tabela arco-íris para encontrar rápido a palavra-passe original correspondente.

### "Salt": o primeiro passo para reforçar a segurança do hash de palavra-passe

Para enfrentar os ataques de tabela arco-íris, foi introduzido o conceito de "salt".

**O que é "salt"?**
"Salt" é uma string gerada aleatoriamente que é combinada com a palavra-passe original do utilizador (normalmente por concatenação) antes do cálculo do hash. O valor de salt de cada utilizador é único e costuma ser guardado junto com o valor de hash na base de dados (o valor de salt é guardado em texto simples porque o propósito dele é aumentar a complexidade do hash, não ser mantido em segredo).

**Como o salt enfrenta as tabelas arco-íris?**
Com o salt, mesmo que dois utilizadores definam a mesma palavra-passe, os valores de salt diferentes levarão a valores de hash final completamente diferentes. Isso significa que os atacantes não podem mais usar uma única tabela arco-íris genérica para quebrar todas as palavras-passe. Eles teriam de gerar uma tabela arco-íris separada para cada valor de salt único, o que aumenta significativamente o custo computacional e os requisitos de armazenamento do ataque, tornando-o impraticável.

**Exemplo:**
*   palavra-passe do utilizador A: "password123", salt: "abcde" -> MD5("password123abcde") -> Valor de Hash A
*   palavra-passe do utilizador B: "password123", salt: "fghij" -> MD5("password123fghij") -> Valor de Hash B

O Valor de Hash A e o Valor de Hash B serão completamente diferentes.

### Algoritmos de hash de palavra-passe mais seguros: funções de hash lentas

Embora o salt enfrente de forma eficaz as tabelas arco-íris, a rapidez inerente do MD5 continua a ser uma fraqueza. Os atacantes ainda conseguem quebrar hashes MD5 com salt por meio de ataques de força bruta (tentando palavras-passe uma a uma e calculando os respetivos valores de hash). Se o cálculo do MD5 é rápido, um atacante pode testar bilhões de combinações de palavra-passe por segundo.

Para resolver esse problema, o armazenamento moderno de palavras-passe recomenda o uso de "funções de hash lentas", também conhecidas como "funções de hash adaptativas" ou "funções de derivação de chave" (KDFs). Esses algoritmos são projetados para consumir de propósito mais recursos computacionais (tempo de CPU, memória), o que desacelera bastante os ataques de força bruta.

**Algoritmos de hash lentos comuns incluem:**
1.  **bcrypt:** Baseado no algoritmo de cifragem Blowfish, controla o número de iterações de cálculo por meio de um "fator de trabalho" ou "fator de custo", que pode ser ajustado dinamicamente conforme o desempenho do hardware, para manter um certo tempo de cálculo.
2.  **scrypt:** Além do consumo de CPU, também aumenta o consumo de memória, tornando mais difíceis ataques paralelos em grande escala usando hardware especializado (como GPUs).
3.  **Argon2:** Vencedor da Password Hashing Competition (PHC) de 2015, oferece segurança e flexibilidade maiores, permitindo configurar tempo de CPU, memória e paralelismo.

Todos esses algoritmos incorporam mecanismos de salt embebidos e permitem ajustar a tua "lentidão" configurando contagens de iteração ou consumo de memória, adaptando-se a avanços futuros da capacidade computacional.

### Depois de um vazamento de base de dados, qual a importância de quebrar as palavras-passe?

Alguém pode perguntar: "já que a base de dados foi comprometido e a informação vazou, qual o sentido de quebrar as palavras-passe?" Essa pergunta é crucial porque o dano de palavras-passe quebradas vai muito além do vazamento inicial:

1.  **Acesso a sites legítimos:** uma vez quebradas as palavras-passe, os atacantes podem usá-las direto para entrar no site comprometido, obter informações pessoais dos utilizadores, fazer operações ilícitas ou até se passar pelos utilizadores.
2.  **Ataques de "credential stuffing":** esse é um dos ataques subsequentes mais comuns. Muitos utilizadores usam por hábito a mesma palavra-passe, ou palavras-passe parecidas, em sites diferentes. Os atacantes usam os nomes de utilizador e as palavras-passe quebradas de um site (Site A) para tentar entrar em outros sites (Site B, Site C etc.). Devido à disseminação do reuso de palavras-passe, a taxa de sucesso desse tipo de ataque é altíssima, o que pode levar ao comprometimento de contas em várias plataformas.
3.  **Roubo de identidade:** combinado com outras informações vazadas (como nome, e-mail, telefone), palavras-passe quebradas ajudam os atacantes a montar um perfil de utilizador mais completo, permitindo um roubo de identidade ou uma fraude mais profunda.

### Estratégias de defesa abrangentes

Para maximizar a segurança das palavras-passe dos utilizadores, tanto desenvolvedores quanto utilizadores devem adotar uma estratégia de defesa em múltiplas camadas:

**Para desenvolvedores:**
1.  **Usa algoritmos de hash lentos modernos:** abandone algoritmos rápidos como MD5 e SHA-1 e migra para bcrypt, scrypt ou Argon2.
2.  **Imponha o uso de salt:** garante que um valor de salt aleatório, único e suficientemente longo seja gerado para cada utilizador e guardado junto com o valor de hash.
3.  **Ajusta a contagem de iterações/fator de trabalho:** avalia e ajuste regularmente a contagem de iterações ou o fator de trabalho do algoritmo de hash conforme o desempenho do servidor e os requisitos de segurança, garantindo que o tempo de cálculo permaneça numa faixa aceitável (por exemplo, cerca de 200-500 milissegundos por cálculo de hash).
4.  **Implementa a autenticação multifator (MFA):** ofereça aos utilizadores opções de MFA como código de verificação por SMS, TOTP (por exemplo, Google Authenticator) ou chaves de hardware. Mesmo que as palavras-passe sejam quebradas, a MFA consegue impedir de forma eficaz logins não autorizados.
5.  **Limita as tentativas de login:** previna ataques de força bruta e de credential stuffing.
6.  **Auditorias de segurança regulares:** faz varreduras de vulnerabilidades e testes de penetração no sistema.

**Para utilizadores:**
1.  **Usa palavras-passe únicas e complexas:** define palavras-passe diferentes, suficientemente longas e complexas, com letras maiúsculas e minúsculas, números e símbolos, para cada serviço online importante.
2.  **Ativa a autenticação multifator (MFA):** sempre que um site oferecer opções de MFA, não te esqueças de ativá-la. Essa é uma das formas mais eficazes de evitar o roubo de contas.
3.  **Usa um gestor de palavras-passe:** gestores de palavras-passe ajudam a gerar e guardar palavras-passe complexas e únicas, reduzindo bastante o risco de reuso de palavras-passe.
4.  **Fica atento a ataques de phishing:** não clica em links suspeitos nem digita palavras-passe em sites desconhecidos.

## Prevenção de adulteração — Colisões de hash: por que o MD5 não é mais fiável?

O MD5 foi inicialmente amplamente usado para verificar a integridade dos dados. Por exemplo, ao descarregar um software ou ficheiro, era fornecido um checksum MD5. Os utilizadores podiam calcular o valor MD5 do ficheiro descarregado e compará-lo com o checksum oficial para confirmar se o ficheiro tinha sido adulterado durante a transmissão. Esse mecanismo depende da "resistência a colisões" da função de hash, ou seja, é extremamente difícil encontrar duas entradas diferentes que produzam o mesmo valor de hash.

Porém, essa propriedade do MD5 foi quebrada em 2004 pela equipa de criptógrafos chineses da professora Xiaoyun Wang, seguida do surgimento de ataques mais práticos de "colisão de prefixo escolhido".

### O MD5 no uso diário de prevenção de adulteração (e por que falhou)

Vamos pegar um cenário comum como exemplo: tu queres descarregar um ficheiro importante, como uma imagem de sistema Linux de 1GB (ficheiro ISO), para instalar o sistema operativo.

**Antigamente (quando o MD5 era considerado seguro), o processo de prevenção de adulteração era:**

1.  **Lançamento oficial:** o site oficial da distribuição Linux publicava o ficheiro de imagem do sistema e, junto, fornecia o seu valor de hash MD5 (normalmente chamado de MD5 checksum ou MD5sum). Esse valor MD5 era como uma "impressão digital digital" única daquele ficheiro específico.
    *   Por exemplo, o site oficial poderia declarar:
        *   `Linux_Distro_v1.0.iso`
        *   `MD5: 202cb962ac59075b964b07152d234b70` (Este é um valor MD5 de exemplo)

2.  **Download do utilizador:** tu descargas o ficheiro de imagem Linux de 1GB do site oficial.

3.  **Verificação do utilizador:** depois que o download termina, tu ficas com medo de o ficheiro ter sido adulterado durante o processo de download (por exemplo, o site foi hackeado, ou tu descarregaste por um Wi-Fi público inseguro e o ficheiro foi modificado maliciosamente em trânsito). Para verificar, tu usarias uma ferramenta (como o comando `certutil -hashfile` no Windows, ou o comando `md5sum` no Linux/macOS) para calcular o valor de hash MD5 do ficheiro descarregado.

4.  **Comparação dos resultados:**
    *   Se o valor MD5 que tu calculaste **fosse exatamente igual ao fornecido pelo site oficial**, tu concluirias: "Ótimo! O ficheiro que baixei está completo e ninguém o modificou; posso usar com confiança."
    *   Se o valor MD5 que tu calculaste **não correspondesse ao fornecido pelo site oficial**, tu saberias: "Ai, não! O ficheiro pode ter sido corrompido durante o download ou adulterado maliciosamente. Não posso usar este ficheiro e preciso baixá-lo de novo ou procurar outra fonte."

**A intenção por trás desse processo era boa, apoiada no "efeito avalanche" e na "resistência a colisões" do MD5:**
*   **Efeito avalanche:** mesmo que mude um único byte do conteúdo do ficheiro, o valor MD5 muda drasticamente.
*   **Resistência a colisões (cenário ideal):** teoricamente, encontrar dois ficheiros diferentes que produzam o mesmo valor MD5 é extremamente difícil, quase impossível.

### O problema das colisões do MD5: por que ele não é mais seguro?

Porém, essa "resistência a colisões" do MD5 foi quebrada em 2004 pela equipa de criptógrafos chineses da professora Xiaoyun Wang. Isso significa que **os atacantes agora conseguem construir relativamente fácil dois ficheiros completamente diferentes que produzem o mesmo valor de hash MD5 — uma "colisão".**

**O que isso significa para a prevenção de adulteração?**

Imagina um atacante quer que tu baixes um ficheiro de imagem do Linux com um vírus, mas sem que tu descubras. Ele pode fazer isso:

1.  **Preparar o ficheiro malicioso:** o atacante primeiro obtém o ficheiro de imagem Linux limpo publicado pela fonte oficial.
2.  **Criar a colisão:** o atacante explora a vulnerabilidade de colisão do MD5 para fabricar meticulosamente um **ficheiro de imagem Linux malicioso com um vírus**. Esse ficheiro malicioso é completamente diferente em conteúdo do ficheiro oficial limpo, mas, por milagre, o atacante consegue garantir que o valor de hash MD5 desse ficheiro malicioso **seja exatamente igual ao valor de hash MD5 do ficheiro oficial limpo!**
3.  **Substituir o ficheiro:** o atacante, por algum meio (por exemplo, comprometendo o site oficial e substituindo o ficheiro apontado pelo link de download, ou fazendo um "ataque man-in-the-middle" na tua ligação de rede insegura e substituindo o ficheiro em segredo durante o download) troca o ficheiro oficial limpo pelo ficheiro malicioso fabricado.
4.  **utilizador enganado:** quando tu descargas esse ficheiro malicioso substituído, segue o teu hábito de sempre e calcula o valor MD5 dele. Como o atacante o desenhou meticulosamente, o valor MD5 que tu calculas **bate perfeitamente com o valor MD5 fornecido pelo site oficial!**
5.  **Consequências:** tu acreditas por engano que o ficheiro é seguro e não foi adulterado, instala com confiança esse sistema operativo com vírus e acaba com o computador infectado, dados roubados ou até virando parte de uma botnet.

**Simplificando, o problema das colisões do MD5 é este:** antes, cada ficheiro tinha uma impressão digital única, e tu conferias se um ficheiro tinha sido trocado comparando as impressões digitais. Mas agora, um falsificador esperto consegue criar dois ficheiros completamente diferentes que **têm impressões digitais idênticas**. Se tu só conferes a impressão digital, não consegue distinguir o original da falsificação.

Portanto, o MD5 não é mais adequado a cenários de alta segurança de integridade de dados e de prevenção de adulteração. Para essas aplicações, é fortemente recomendado usar algoritmos de hash mais seguros, como SHA-256, SHA-3 ou BLAKE2, que até hoje são considerados ter resistência a colisões suficiente.
