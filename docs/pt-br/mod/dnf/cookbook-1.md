---
url: /pt-br/mod/dnf/cookbook-1.md
---

# x dnf - aprimore sua experiência de gerenciamento de pacotes no Fedora/CentOS

Para quem usa Fedora ou CentOS (e outras distribuições baseadas em RPM), o `dnf` é uma ferramenta essencial de gerenciamento de pacotes do dia a dia. O comando `x dnf` traz uma série de melhorias sobre o `dnf` nativo, com o objetivo de simplificar as operações comuns, melhorar a eficiência e a experiência do usuário — especialmente em cenários de rede ruim ou de troca frequente de mirror.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## Exploração interativa: descubra e instale pacotes com facilidade

Canso do fluxo `dnf search` e depois `dnf install`? O `x dnf` oferece uma interface interativa poderosa que completa a busca de pacotes, a exibição de informações e a instalação em uma única visão.

É só digitar no terminal:

```bash
x dnf
```

Por padrão, o `x dnf` abre uma interface de busca difusa baseada em `fzf` (se o seu sistema tiver o `fzf` instalado). Você digita palavras-chave direto para filtrar a lista de pacotes.

::: tip
Se o sistema não tiver o `fzf` instalado, o `x dnf` recorre automaticamente ao `dmenu` ou a outras alternativas.
:::

Nessa interface:

::::ul
:::li **Busca em tempo real**: digite caracteres para filtrar a lista de pacotes em tempo real.
:::
:::li **Pré-visualização das informações**: ao selecionar um pacote, a janela da direita mostra a saída do `dnf info`, para você entender rápido os detalhes do pacote.
:::
:::li **Escolha da ação**: depois de pressionar Enter para selecionar um pacote, um menu aparece para você escolher a próxima ação:
   - **Install**: instala o pacote selecionado.
   - **Reinstall**: reinstala o pacote selecionado.
   - **Info**: mostra de novo as informações detalhadas do pacote.
   - **Browse repo**: abre a página do pacote no site Fedora Packages, no navegador.
   - **dnf --help**: mostra a ajuda nativa do dnf.
   - **EXIT**: sai.
:::
::::

Essa interface interativa simplifica muito o processo de encontrar e instalar um software novo, especialmente quando você não tem certeza do nome exato do pacote.

## Gerenciamento prático do mirror

Acessar os repositórios oficiais do Fedora/CentOS a partir da China às vezes é lento. Trocar para mirrors domésticos é uma otimização comum. O `x dnf` deixa esse processo simples como nada.

### Ver os mirrors disponíveis

O `x-cmd` já traz pré-configurados alguns mirrors domésticos usados com frequência. Você pode listá-los com o comando a seguir:

```bash
x dnf mirror ls
```

A saída fica assim:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

Isso lista o código, a URL e o nome do mirror.

### Troca de mirror em um clique

Quer trocar para o mirror da Aliyun? Basta executar:

```bash
x dnf mirror set ali
```

O `x dnf` completa automaticamente as seguintes operações:

::::ol
:::li **Backup**: faz backup dos arquivos `/etc/yum.repos.d/fedora.repo` e `/etc/yum.repos.d/fedora-updates.repo` atuais (caso você precise restaurar).
:::
:::li **Modificar a configuração**: modifica os arquivos de configuração dos repositórios, comenta as linhas `metalink` e habilita e altera o `baseurl` para apontar para o endereço do mirror da Aliyun correspondente.
:::
:::li **Tratamento de permissões**: se o usuário atual não tiver permissão direta para modificar os arquivos de configuração, o `x dnf` avisa e usa o `sudo` para executar a modificação.
:::
:::li **Renovar o cache**: executa automaticamente `dnf clean all` e `dnf makecache --refresh` para limpar o cache antigo e aplicar o novo mirror.
:::
::::

::: warning
Trocar de mirror modifica os arquivos de configuração de repositório do sistema. Certifique-se de entender o impacto dessas mudanças antes de prosseguir. O `x dnf` faz backup automático dos arquivos de configuração originais; se precisar, você pode restaurá-los manualmente.
:::

Da mesma forma, você pode trocar `ali` por `tuna`, `huawei` ou outros códigos listados por `x dnf mirror ls` para mudar para o mirror correspondente.

## Resumo

O `x dnf` é um assistente poderoso do `dnf` nativo, melhorando de forma significativa a eficiência e a praticidade do gerenciamento de pacotes em sistemas Fedora/CentOS ao oferecer um navegador de pacotes interativo e um gerenciamento de mirror extremamente simplificado. Seja para encontrar e instalar software rápido ou para otimizar a velocidade de download, o `x dnf` economiza bastante tempo e esforço. Experimente o `x dnf` agora e tenha um gerenciamento de pacotes mais suave!
