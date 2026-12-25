---
url: /pt-pt/mod/man/cookbook-1.md
---

# x man - Comando man melhorado

O comando `x man` é um melhoramento do comando `man` padrão, oferecendo uma experiência mais conveniente de consulta e uso de páginas man, incluindo pesquisa difusa com `fzf`, explicação de comandos com `mankier` e acesso direto às páginas tldr.

## Início rápido

```sh
x man ls          # Ver o manual do ls
x man git         # Ver o manual do git
```

## Uso básico

O uso básico do comando `x man` é o seguinte:

```bash
x man [OPTION] [keyword]
```

Ou usa uma sintaxe mais concisa:

```bash
x man :[keyword]
```

Onde `keyword` é o comando ou a palavra-chave que tu queres consultar.

## Principais recursos

### 1. Pesquisa difusa com fzf

O `x man` usa `fzf` por defeito para fornecer uma lista interativa de páginas man, facilitando encontrar rapidamente a documentação desejada. Experimenta correr `x man` sem nenhum parâmetro:

```bash
x man
```

<!-- ![x man fzf](/pt-pt/image/mod/xman_fzf.png)  *(Substitui pela captura de ecrã real)* -->
*(Substitui `/image/mod/xman_fzf.png` pelo caminho real do ficheiro de captura de ecrã)*

### 2. Acesso direto às páginas tldr

Usa o prefixo `:` para consultar rapidamente as páginas tldr:

```bash
x man :ssh
```

Isso exibe diretamente a página tldr do comando `ssh`, fornecendo instruções de uso do comando concisas e claras.

### 3. Explicar comandos com mankier

Usa a opção `--explain` ou `-e` para obter explicações mais detalhadas dos comandos usando o `mankier`:

```bash
x man -e ssh
```

Isso usa o `mankier` para explicar o comando `ssh`, fornecendo descrições mais fáceis de entender.

### 4. Procurar páginas man por palavra-chave

Usa a opção `-k` para procurar páginas man por palavra-chave:

```bash
x man -k disk
```

Isso usa uma interface interativa para listar todas as páginas man que contêm a palavra-chave "disk".

## Uso avançado

### Configuração personalizada (recurso futuro, apenas perspetiva)

Versões futuras podem oferecer configurações personalizadas, como especificar temas do `fzf` ou outras opções de personalização.

## Resumo

O comando `x man` melhora bastante a eficiência de encontrar e usar páginas man ao integrar ferramentas como `fzf` e `mankier`. Seja para consultar rapidamente a documentação de um comando ou para entender em profundidade o uso de comandos, o `x man` oferece soluções convenientes.
Visita [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) para mais informações.
