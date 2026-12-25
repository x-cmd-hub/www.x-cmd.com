---
url: /pt-pt/start/deb.md
---

# Processo de build de pacotes DEB do x-cmd

Para que a comunidade Debian e os desenvolvedores que fazem a revisão (Maintainers / Sponsors) tenham uma visão mais clara do estado atual de empacotamento do `x-cmd`, este é o fluxo completo que usamos para construir pacotes `.deb` autónomos e distribuíveis.

Dado que o `x-cmd` é uma ferramenta puramente em Shell, adotamos uma abordagem de build direto baseada no `dpkg-deb`. Este processo serve principalmente para disponibilizar aos utilizadores, no nosso site oficial, pacotes de instalação binários padronizados.

Estes são os passos detalhados do build:

### 1. Prepara o código-fonte e o diretório de build

Primeiro, descarregamos o pacote de código-fonte mais recente do `x-cmd`. No ambiente de build, criamos um diretório raiz de build dedicado e seguimos rigorosamente o Linux Filesystem Hierarchy Standard (FHS) para estabelecer a estrutura de diretórios correspondente (como `usr/bin/`); depois, colocamos os scripts Shell centrais e os recursos relacionados nos caminhos de destino corretos.

### 2. Configura os metadados centrais (`DEBIAN/control`)

No diretório raiz de build, criamos o diretório `DEBIAN` e escrevemos o ficheiro `control`, que é o mais crítico. Esse ficheiro declara em detalhe as informações básicas do `x-cmd`, incluindo:

* **Package**: nome do pacote e número da versão.
* **Architecture**: dada a natureza multiplataforma dos scripts puramente em Shell, a arquitetura é definida como `all`.
* **Depends**: declara estritamente as dependências de runtime exigidas (como `bash` e as ferramentas de sistema necessárias), para garantir a resolução correta das dependências quando instalado via APT.

### 3. Configura os scripts de ciclo de vida (`DEBIAN/postinst` e `postrm`)

Para garantir uma experiência sem problemas durante a instalação e a desinstalação, escrevemos os scripts de hook correspondentes:

* **`postinst`**: executado após a extração do pacote, usado para inicializar variáveis de ambiente ou configurações de permissão necessárias.
* **`postrm`**: garante que o ambiente do sistema seja restaurado ao estado original durante a desinstalação, limpando as configurações residuais que já não são usadas.

### 4. Adiciona os ficheiros predefinidos (`DEBIAN/changelog` e `copyright`)

Entendemos a importância da conformidade open source e do rastreio de versões. Por isso, no diretório `DEBIAN/`, mantemos simultaneamente:

* **`changelog`**: regista o histórico de iterações de versão e as mudanças centrais.
* **`copyright`**: declara claramente a licença open source do `x-cmd` e a titularidade dos direitos de autor do código, garantindo a conformidade com os padrões básicos da comunidade open source.

### 5. Executa o build seguro (`dpkg-deb`)

Quando todos os ficheiros e metadados estiverem prontos, usamos o comando a seguir para o empacotamento final:

```bash
dpkg-deb --root-owner-group --build x-cmd
```

### 6. Executa a auto-verificação de conformidade (`lintian`)

Depois de gerar o pacote binário final, usamos habitualmente a ferramenta oficial de inspeção de qualidade do Debian para fazer a varredura:

```bash
lintian x-cmd.deb
```

Corrigimos iterativamente os avisos e erros reportados pelo `lintian` para garantir que a estrutura e a sintaxe do pacote cumpram os padrões.
