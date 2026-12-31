---
url: /pt-br/mod/hash/cookbook-2.md
---

# O MD5 é seguro?

No campo da segurança da informação, o armazenamento e a proteção de senhas constituem uma questão central. O MD5 (Message-Digest Algorithm 5), como função de hash amplamente usada, frequente se torna objeto de discussão quanto à sua segurança: "o MD5 é seguro?" Essa pergunta não tem uma resposta simples de "sim" ou "não"; depende do cenário de aplicação e do método de implementação. Este artigo vai aprofundar a segurança do MD5 e explorar as práticas mais seguras que devemos adotar para o armazenamento moderno de senhas e a verificação de integridade de dados.

## TLDR

1.  Para cenários de digest de informação, ainda tem utilidade (mas fique atento ao risco de colisão; não é adequado a cenários de alta segurança).
2.  Para armazenamento de senhas — inseguro.
3.  Para prevenção de adulteração de informação — vulnerável a colisões de hash, inseguro.

## A natureza e as limitações do MD5

O MD5 é uma função de hash criptográfica que recebe uma entrada de comprimento arbitrário (como uma senha ou um arquivo) e produz uma saída de comprimento fixo (128 bits, normalmente representada como uma string hexadecimal de 32 caracteres), conhecida como valor de hash ou resumo da mensagem. O MD5 foi projetado originalmente para a verificação de integridade de dados, ou seja, comparar o valor MD5 de um arquivo para confirmar se ele foi adulterado durante a transmissão.

**Características do MD5:**
1.  **Função unidirecional:** Teoricamente, é impossível derivar a entrada original a partir do valor de hash.
2.  **Comprimento fixo de saída:** Independentemente do comprimento da entrada, o valor de hash da saída tem comprimento fixo.
3.  **Efeito avalanche:** Mesmo uma pequena mudança na entrada original resulta em um valor de hash drasticamente diferente.
4.  **Computação rápida:** o MD5 é altamente eficiente em termos de computação.

No entanto, a "rapidez" e a "natureza unidirecional" do MD5 se transformam, paradoxalmente, em vulnerabilidades de segurança nos cenários de armazenamento de senhas.

## MD5 para armazenamento de senhas: por que não é mais recomendado

Antigamente, o MD5 era amplamente usado para armazenamento de senhas por causa da sua propriedade unidirecional. Os desenvolvedores acreditavam que, guardando apenas o hash MD5 de uma senha, os atacantes não conseguiriam obter diretamente as senhas dos usuários mesmo que o banco de dados vazasse. No entanto, com os avanços da capacidade computacional e das técnicas de ataque, o MD5 deixou de ser considerado um algoritmo seguro de hash de senha, ainda mais sem medidas protetoras adicionais.

**O principal motivo está no "ataque de tabela arco-íris":**

Uma tabela arco-íris é uma tabela pré-computada de valores de hash e das respectivas entradas originais (as senhas). Como o cálculo do MD5 é muito rápido, os atacantes podem pré-gerar um banco de dados gigantesco com senhas comuns e os respectivos valores MD5. Uma vez obtidos os valores MD5 vazados, os atacantes encontram rapidamente a senha original correspondente basta consultar a tabela arco-íris, sem precisar de cálculos complexos.

Por exemplo, se a sua senha é "password123", o valor de hash MD5 dela é `202cb962ac59075b964b07152d234b70`. Um atacante só precisa consultar esse valor de hash em uma tabela arco-íris para encontrar rápido a senha original correspondente.

### "Salt": o primeiro passo para reforçar a segurança do hash de senha

Para enfrentar os ataques de tabela arco-íris, foi introduzido o conceito de "salt".

**O que é "salt"?**
"Salt" é uma string gerada aleatoriamente que é combinada com a senha original do usuário (normalmente por concatenação) antes do cálculo do hash. O valor de salt de cada usuário é único e costuma ser guardado junto com o valor de hash no banco de dados (o valor de salt é guardado em texto simples porque o propósito dele é aumentar a complexidade do hash, não ser mantido em segredo).

**Como o salt enfrenta as tabelas arco-íris?**
Com o salt, mesmo que dois usuários definam a mesma senha, os valores de salt diferentes levarão a valores de hash final completamente diferentes. Isso significa que os atacantes não podem mais usar uma única tabela arco-íris genérica para quebrar todas as senhas. Eles teriam de gerar uma tabela arco-íris separada para cada valor de salt único, o que aumenta significativamente o custo computacional e os requisitos de armazenamento do ataque, tornando-o impraticável.

**Exemplo:**
*   Senha do Usuário A: "password123", salt: "abcde" -> MD5("password123abcde") -> Valor de Hash A
*   Senha do Usuário B: "password123", salt: "fghij" -> MD5("password123fghij") -> Valor de Hash B

O Valor de Hash A e o Valor de Hash B serão completamente diferentes.

### Algoritmos de hash de senha mais seguros: funções de hash lentas

Embora o salt enfrente de forma eficaz as tabelas arco-íris, a rapidez inerente do MD5 continua sendo uma fraqueza. Os atacantes ainda conseguem quebrar hashes MD5 com salt por meio de ataques de força bruta (tentando senhas uma a uma e calculando os respectivos valores de hash). Se o cálculo do MD5 é rápido, um atacante pode testar bilhões de combinações de senha por segundo.

Para resolver esse problema, o armazenamento moderno de senhas recomenda o uso de "funções de hash lentas", também conhecidas como "funções de hash adaptativas" ou "funções de derivação de chave" (KDFs). Esses algoritmos são projetados para consumir de propósito mais recursos computacionais (tempo de CPU, memória), o que desacelera bastante os ataques de força bruta.

**Algoritmos de hash lentos comuns incluem:**
1.  **bcrypt:** Baseado no algoritmo de cifragem Blowfish, controla o número de iterações de cálculo por meio de um "fator de trabalho" ou "fator de custo", que pode ser ajustado dinamicamente conforme o desempenho do hardware, para manter um certo tempo de cálculo.
2.  **scrypt:** Além do consumo de CPU, também aumenta o consumo de memória, tornando mais difíceis ataques paralelos em grande escala usando hardware especializado (como GPUs).
3.  **Argon2:** Vencedor da Password Hashing Competition (PHC) de 2015, oferece segurança e flexibilidade maiores, permitindo configurar tempo de CPU, memória e paralelismo.

Todos esses algoritmos incorporam mecanismos de salt embutidos e permitem ajustar a sua "lentidão" configurando contagens de iteração ou consumo de memória, adaptando-se a avanços futuros da capacidade computacional.

### Depois de um vazamento de banco de dados, qual a importância de quebrar as senhas?

Alguém pode perguntar: "já que o banco de dados foi comprometido e a informação vazou, qual o sentido de quebrar as senhas?" Essa pergunta é crucial porque o dano de senhas quebradas vai muito além do vazamento inicial:

1.  **Acesso a sites legítimos:** uma vez quebradas as senhas, os atacantes podem usá-las direto para entrar no site comprometido, obter informações pessoais dos usuários, fazer operações ilícitas ou até se passar pelos usuários.
2.  **Ataques de "credential stuffing":** esse é um dos ataques subsequentes mais comuns. Muitos usuários usam por hábito a mesma senha, ou senhas parecidas, em sites diferentes. Os atacantes usam os nomes de usuário e as senhas quebradas de um site (Site A) para tentar entrar em outros sites (Site B, Site C etc.). Devido à disseminação do reuso de senhas, a taxa de sucesso desse tipo de ataque é altíssima, o que pode levar ao comprometimento de contas em várias plataformas.
3.  **Roubo de identidade:** combinado com outras informações vazadas (como nome, e-mail, telefone), senhas quebradas ajudam os atacantes a montar um perfil de usuário mais completo, permitindo um roubo de identidade ou uma fraude mais profunda.

### Estratégias de defesa abrangentes

Para maximizar a segurança das senhas dos usuários, tanto desenvolvedores quanto usuários devem adotar uma estratégia de defesa em múltiplas camadas:

**Para desenvolvedores:**
1.  **Use algoritmos de hash lentos modernos:** abandone algoritmos rápidos como MD5 e SHA-1 e migre para bcrypt, scrypt ou Argon2.
2.  **Imponha o uso de salt:** garanta que um valor de salt aleatório, único e suficientemente longo seja gerado para cada usuário e guardado junto com o valor de hash.
3.  **Ajuste a contagem de iterações/fator de trabalho:** avalie e ajuste regularmente a contagem de iterações ou o fator de trabalho do algoritmo de hash conforme o desempenho do servidor e os requisitos de segurança, garantindo que o tempo de cálculo permaneça numa faixa aceitável (por exemplo, cerca de 200-500 milissegundos por cálculo de hash).
4.  **Implemente a autenticação multifator (MFA):** ofereça aos usuários opções de MFA como código de verificação por SMS, TOTP (por exemplo, Google Authenticator) ou chaves de hardware. Mesmo que as senhas sejam quebradas, a MFA consegue impedir de forma eficaz logins não autorizados.
5.  **Limite as tentativas de login:** previna ataques de força bruta e de credential stuffing.
6.  **Auditorias de segurança regulares:** faça varreduras de vulnerabilidades e testes de penetração no sistema.

**Para usuários:**
1.  **Use senhas únicas e complexas:** defina senhas diferentes, suficientemente longas e complexas, com letras maiúsculas e minúsculas, números e símbolos, para cada serviço online importante.
2.  **Ative a autenticação multifator (MFA):** sempre que um site oferecer opções de MFA, não se esqueça de ativá-la. Essa é uma das formas mais eficazes de evitar o roubo de contas.
3.  **Use um gerenciador de senhas:** gerenciadores de senhas ajudam a gerar e guardar senhas complexas e únicas, reduzindo bastante o risco de reuso de senhas.
4.  **Fique atento a ataques de phishing:** não clique em links suspeitos nem digite senhas em sites desconhecidos.

## Prevenção de adulteração — Colisões de hash: por que o MD5 não é mais confiável?

O MD5 foi inicialmente amplamente usado para verificar a integridade dos dados. Por exemplo, ao baixar um software ou arquivo, era fornecido um checksum MD5. Os usuários podiam calcular o valor MD5 do arquivo baixado e compará-lo com o checksum oficial para confirmar se o arquivo tinha sido adulterado durante a transmissão. Esse mecanismo depende da "resistência a colisões" da função de hash, ou seja, é extremamente difícil encontrar duas entradas diferentes que produzam o mesmo valor de hash.

Porém, essa propriedade do MD5 foi quebrada em 2004 pela equipe de criptógrafos chineses da professora Xiaoyun Wang, seguida do surgimento de ataques mais práticos de "colisão de prefixo escolhido".

### O MD5 no uso diário de prevenção de adulteração (e por que falhou)

Vamos pegar um cenário comum como exemplo: você quer baixar um arquivo importante, como uma imagem de sistema Linux de 1GB (arquivo ISO), para instalar o sistema operacional.

**Antigamente (quando o MD5 era considerado seguro), o processo de prevenção de adulteração era:**

1.  **Lançamento oficial:** o site oficial da distribuição Linux publicava o arquivo de imagem do sistema e, junto, fornecia o seu valor de hash MD5 (normalmente chamado de MD5 checksum ou MD5sum). Esse valor MD5 era como uma "impressão digital digital" única daquele arquivo específico.
    *   Por exemplo, o site oficial poderia declarar:
        *   `Linux_Distro_v1.0.iso`
        *   `MD5: 202cb962ac59075b964b07152d234b70` (Este é um valor MD5 de exemplo)

2.  **Download do usuário:** você baixa o arquivo de imagem Linux de 1GB do site oficial.

3.  **Verificação do usuário:** depois que o download termina, você fica com medo de o arquivo ter sido adulterado durante o processo de download (por exemplo, o site foi hackeado, ou você baixou por um Wi-Fi público inseguro e o arquivo foi modificado maliciosamente em trânsito). Para verificar, você usaria uma ferramenta (como o comando `certutil -hashfile` no Windows, ou o comando `md5sum` no Linux/macOS) para calcular o valor de hash MD5 do arquivo baixado.

4.  **Comparação dos resultados:**
    *   Se o valor MD5 que você calculou **fosse exatamente igual ao fornecido pelo site oficial**, você concluiria: "Ótimo! O arquivo que baixei está completo e ninguém o modificou; posso usar com confiança."
    *   Se o valor MD5 que você calculou **não correspondesse ao fornecido pelo site oficial**, você saberia: "Ai, não! O arquivo pode ter sido corrompido durante o download ou adulterado maliciosamente. Não posso usar este arquivo e preciso baixá-lo de novo ou procurar outra fonte."

**A intenção por trás desse processo era boa, apoiada no "efeito avalanche" e na "resistência a colisões" do MD5:**
*   **Efeito avalanche:** mesmo que mude um único byte do conteúdo do arquivo, o valor MD5 muda drasticamente.
*   **Resistência a colisões (cenário ideal):** teoricamente, encontrar dois arquivos diferentes que produzam o mesmo valor MD5 é extremamente difícil, quase impossível.

### O problema das colisões do MD5: por que ele não é mais seguro?

Porém, essa "resistência a colisões" do MD5 foi quebrada em 2004 pela equipe de criptógrafos chineses da professora Xiaoyun Wang. Isso significa que **os atacantes agora conseguem construir relativamente fácil dois arquivos completamente diferentes que produzem o mesmo valor de hash MD5 — uma "colisão".**

**O que isso significa para a prevenção de adulteração?**

Imagine um atacante quer que você baixe um arquivo de imagem do Linux com um vírus, mas sem que você descubra. Ele pode fazer isso:

1.  **Preparar o arquivo malicioso:** o atacante primeiro obtém o arquivo de imagem Linux limpo publicado pela fonte oficial.
2.  **Criar a colisão:** o atacante explora a vulnerabilidade de colisão do MD5 para fabricar meticulosamente um **arquivo de imagem Linux malicioso com um vírus**. Esse arquivo malicioso é completamente diferente em conteúdo do arquivo oficial limpo, mas, por milagre, o atacante consegue garantir que o valor de hash MD5 desse arquivo malicioso **seja exatamente igual ao valor de hash MD5 do arquivo oficial limpo!**
3.  **Substituir o arquivo:** o atacante, por algum meio (por exemplo, comprometendo o site oficial e substituindo o arquivo apontado pelo link de download, ou fazendo um "ataque man-in-the-middle" na sua conexão de rede insegura e substituindo o arquivo em segredo durante o download) troca o arquivo oficial limpo pelo arquivo malicioso fabricado.
4.  **Usuário enganado:** quando você baixa esse arquivo malicioso substituído, segue o seu hábito de sempre e calcula o valor MD5 dele. Como o atacante o desenhou meticulosamente, o valor MD5 que você calcula **bate perfeitamente com o valor MD5 fornecido pelo site oficial!**
5.  **Consequências:** você acredita por engano que o arquivo é seguro e não foi adulterado, instala com confiança esse sistema operacional com vírus e acaba com o computador infectado, dados roubados ou até virando parte de uma botnet.

**Simplificando, o problema das colisões do MD5 é este:** antes, cada arquivo tinha uma impressão digital única, e você conferia se um arquivo tinha sido trocado comparando as impressões digitais. Mas agora, um falsificador esperto consegue criar dois arquivos completamente diferentes que **têm impressões digitais idênticas**. Se você só confere a impressão digital, não consegue distinguir o original da falsificação.

Portanto, o MD5 não é mais adequado a cenários de alta segurança de integridade de dados e de prevenção de adulteração. Para essas aplicações, é fortemente recomendado usar algoritmos de hash mais seguros, como SHA-256, SHA-3 ou BLAKE2, que até hoje são considerados ter resistência a colisões suficiente.
