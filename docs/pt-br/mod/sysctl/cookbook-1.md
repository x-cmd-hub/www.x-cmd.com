---
url: /pt-br/mod/sysctl/cookbook-1.md
---

# x sysctl | Visualizador aprimorado de parâmetros do kernel

O `sysctl` é o comando para ver e modificar parâmetros do kernel, mas a saída do comando nativo é verbosa e difícil de ler. O **x sysctl** oferece uma interface interativa mais intuitiva, deixando a inspeção de parâmetros do kernel simples e eficiente.

## Início rápido

### Navegação interativa (padrão)

```bash
x sysctl
```

Inicia uma interface TUI interativa no terminal:
- Navegue com as setas do teclado
- Exibição em tempo real dos nomes dos parâmetros e dos valores atuais
- Pressione `q` para sair

### Buscar parâmetros específicos

```bash
x sysctl fz
```

Inicia a busca interativa do fzf:
- Digite palavras-chave para filtrar em tempo real (ex.: `vm` para parâmetros relacionados à VM)
- Suporta correspondência difusa
- Pressione Enter para ver os detalhes do parâmetro selecionado

### Processamento em scripts (formato TSV)

```bash
x sysctl --tsv
```

Saída no formato TSV, adequada para scripts:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## Cenários comuns

### Ver os parâmetros relacionados à memória

```bash
x sysctl fz
# Depois digite: memsize
```

Encontre rapidamente parâmetros relacionados à memória como `hw.memsize`, `hw.memsize_usable`.

### Ver as informações de versão do sistema

```bash
x sysctl | grep kern.osrelease
```

### Exportar todos os parâmetros para um arquivo

```bash
x sysctl --tsv > sysctl_all.txt
```

## Comparação dos formatos de saída

| Formato | Comando | Caso de uso |
|--------|---------|----------|
| **TUI** | `x sysctl` | Navegação interativa |
| **TSV** | `x sysctl --tsv` | Processamento em scripts |
| **CSV** | `x sysctl --csv` | Importação em planilhas |
| **Raw** | `x sysctl --raw` | Formato bruto |

## Comparação com o sysctl nativo

| Recurso | sysctl nativo | x sysctl |
|---------|---------------|----------|
| Navegação interativa | ❌ | ✅ Interface TUI |
| Busca difusa | ❌ | ✅ Suporte a fzf |
| Saída estruturada | ❌ | ✅ TSV/CSV |
| Ver todos os parâmetros | `sysctl -a` | `x sysctl --tsv` |

## Observações

- **Modo somente leitura**: o x sysctl serve principalmente para ver parâmetros; modificá-los ainda exige o `sysctl` nativo
- **Permissões**: alguns parâmetros sensíveis exigem privilégios de root para serem vistos
- **macOS vs Linux**: os nomes dos parâmetros diferem, o x sysctl se adapta automaticamente
