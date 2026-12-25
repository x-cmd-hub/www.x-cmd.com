---
url: /pt-pt/mod/theme.md
---
# x theme

Usar o tema do prompt da linha de comandos e gerir globalmente o estilo de apresentação de todos os componentes interativos relacionados com o x.

Se quiseres ver mais temas online, acede a https://x-cmd.com/theme/


::: tip
A variável `___X_CMD_THEME_RELOAD_DISABLE` controla se o tema é carregado
:::


## Exemplos

Abrir o cliente de pré-visualização do tema para escolher o tema

```sh
x theme
```

Mostrar as configurações de tema atualmente em uso.

```sh
x theme current
```

Usar e definir o tema 'robby' como tema do prompt

```sh
x theme use robby
```

Tentar usar emoji de festival no tema atual

```sh
x theme feature try emoji -t festival
```

Definir o recurso global do tema para ativar os recursos transitórios por defeito

```sh
x theme feature use transient_enable always
```

Definir o recurso global do tema para desativar os recursos transitórios por defeito

```sh
x theme feature use transient_enable never
```
## Introdução



O módulo `theme` é usado para gerir globalmente o estilo de exibição de todos os widgets relacionados ao `x`. Assim como a compatibilidade do x-cmd, o `theme` pode ser usado com ash, dash, bash e zsh.



Os temas definidos no `theme` não afetam apenas a exibição do prompt de comando, como também o esquema de cores dos widgets interativos fornecidos pelo x-cmd, como o esquema de cores do widget de tabela comumente usado no x-cmd, que é ajustado conforme a cor do tema `theme` muda.



Já existem muitas boas soluções para melhorar a exibição da linha de comandos, como oh-my-zsh, oh-my-bash e zinit.



No processo de implementação do módulo `theme`, além de tentarmos ao máximo acompanhar os predecessores acima mencionados em termos de funcionalidade, o que mais nos preocupa é como o módulo `theme` consegue perceber o ambiente para fazer os ajustes e oferecer a melhor experiência de uso.



Em termos de desempenho, já identificamos os problemas de eficiência ao usar o **MSYS** no Windows (como o git-for-windows) e fizemos os ajustes e adaptações necessários.



## Tentativas de perceção e adaptação ao ambiente


1. Quebra automática de linha em caminhos longos - quando o caminho atual a ser exibido é muito longo, o Prompt quebra automaticamente em várias linhas para garantir a visibilidade e o conforto na digitação dos comandos.
2. Perceber se é vscode, gnome (o terminal do sistema com o fundo vermelho-escuro padrão no Ubuntu) ou apple terminal, e mudar o tema da linha de comandos de acordo.
3. Usar htag (host tag) para marcar se o servidor local está em ambiente de produção ou de desenvolvimento. Para mais detalhes, consulta o `x htag --help` do htag, e fornecer lembretes para ambientes de produção importantes.
4. Perceber se o terminal suporta 8 cores, 256 cores ou cores reais, e ajustar as cores automaticamente.
5. Mostrar ou ocultar informações com base no tipo de pasta de projeto (git? node? python?).



## Temas e `l`



Os recursos de perceção de ambiente mencionados acima não são oferecidos por todos os esquemas de temas atuais. O esquema de temas padrão mais completo do que hoje oferece esses recursos é o `l`.



Quanto ao design dos temas oficiais da série `l`, as prioridades de design são:
1. Experiência de interação com comandos (ajudando a digitar comandos corretos rapidamente, obtendo de forma clara os resultados e o status de conclusão).
2. Sobrevivência em terminais padrão de vários tipos (projetado com as 8 cores do sistema para simplificar os efeitos e reduzir o impacto no desempenho do sistema).
3. O conforto no uso a longo prazo tem prioridade sobre os efeitos visuais.



## Temas personalizados



Consideramos a configurabilidade, mas como ainda estamos a observar e ajustando, recomendamos que os utilizadores usem primeiro os temas fornecidos. Oferecemos três opções de design para quem quer personalizar os seus temas:
1. Personalizar o esquema de cores com base num tema usando variáveis de ambiente.
2. Personalizar a exibição dos widgets reimplementando certas funções com base num tema.
3. Redefinir as funções de tema e criar um novo tema, mas as funções de widget do tema oficial podem ser reaproveitadas.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x theme ls](/pt-pt/mod/theme/ls.md) | Listar todos os temas |
| [x theme use](/pt-pt/mod/theme/use.md) | Usar o tema do prompt da linha de comandos globalmente |
| [x theme unuse](/pt-pt/mod/theme/unuse.md) | Desativar o tema |
| [x theme try](/pt-pt/mod/theme/try.md) | Testar o tema na sessão atual |
| [x theme untry](/pt-pt/mod/theme/untry.md) | Cancelar o tema definido pelo comando 'try' |
| [x theme update](/pt-pt/mod/theme/update.md) | Atualizar o pacote de recursos do tema |
| [x theme font](/pt-pt/mod/theme/font.md) | Usar o módulo font para descarregar tipos de letra |
| [x theme current](/pt-pt/mod/theme/current.md) | Mostrar o tema do prompt atualmente em uso |
| [x theme feature](/pt-pt/mod/theme/feature.md) | Gerir os recursos do tema atual |
| [x theme statusline](/pt-pt/mod/theme/statusline.md) | Gerir o componente de linha de estado do Claude Code |
