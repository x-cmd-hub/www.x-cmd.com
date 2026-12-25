---
url: /pt-pt/mod/hub/cookbook-2.md
---

# Terminou um documento? Um link para partilhar — como um blog

Tu terminaste uma anotação ou um tutorial em Markdown e queres partilhar — antes, tu enviavas e a pessoa via texto bruto sem renderizar, o que fica bagunçado. O `x hub file share` transforma o teu documento numa página web bonita, com sumário, destaque de código e tipografia responsiva — como um blog pessoal.

Nada precisa de ser instalado do lado de quem lê. É só abrir o link e ler.

## Início rápido

### Etapa 1: enviar (como público)

```bash
x hub file put --public README.md
```

O `--public` torna o documento publicamente acessível. Sem ele, os ficheiros são privados — links externos não funcionam.

### Etapa 2: gerar um link de partilha

```bash
x hub file share README.md
```

Devolve uma URL publicamente acessível.

### Etapa 3: partilhar o link

Envia o link a qualquer pessoa — ela abre no navegador e lê como um post de blog.

Os documentos enviados também podem ser geridos e vistos na web em [hub.x-cmd.com](https://hub.x-cmd.com).

## Perguntas frequentes (FAQ)

### Q: Quais formatos são compatíveis?

ficheiros Markdown (`.md`) são renderizados nativamente com títulos, listas, blocos de código e tabelas corretos. Os trechos de código ganham realce de sintaxe.

### Q: Os links de partilha são permanentes?

Os links são permanentes por defeito. Para definir uma expiração:

```bash
x hub file share --expires 3600 README.md   # expira em 1 hora
```

### Q: Qual a diferença entre documentos privados e públicos?

- **Documentos privados**: só o dono da conta tem acesso — links de partilha não funcionam
- **Documentos públicos** (`--public`): qualquer pessoa com o link de partilha pode ver

### Q: Como atualizo um documento partilhado?

Envia de novo com o mesmo nome de ficheiro — o link de partilha continua o mesmo:

```bash
x hub file put --force --public README.md
```

O `--force` sobrescreve o ficheiro existente.
