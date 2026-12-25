---
url: /pt-pt/mod/hub/cookbook-1.md
---

# Sem USB, sem Git — scripts na nuvem, o x me:script.sh executa em qualquer lugar

Tu terminaste um script numa máquina e, em outra, basta abrir o terminal e executar `x me:dev.sh` para continuar de onde parou. Sem pendrive, sem Git, sem atrito — desde que a máquina tenha o x-cmd, o teu script está ali esperando.

É isso que o `x hub` entrega: scripts na nuvem, um comando para executar.

## Início rápido

### Etapa 1: entrar na conta

```bash
x hub login
```

Tem suporte a login com GitHub ou WeChat. A conta é criada automaticamente no primeiro uso.

### Etapa 2: enviar o teu script

```bash
x hub file put example.sh me:example.sh
```

Envia o `example.sh` local para a nuvem no caminho `me:example.sh` (`me:` é a abreviação do teu nome de utilizador).

### Etapa 3: descarregar da nuvem e executar

```bash
x me:example.sh
```

O x-cmd descarrega automaticamente o script da nuvem e o executa localmente — a sensação é exatamente a de executar um script local.

## Perguntas frequentes (FAQ)

### Q: Como funciona o caminho de ficheiro na nuvem?

Em `me:example.sh`, `me:` é a abreviação do teu nome de utilizador — equivale a `your-username:example.sh`. Ao partilhar com um colega, troca `me` pelo teu nome de utilizador real (por exemplo, `u-123456:example.sh`).

### Q: Como um colega executa o meu script se ele não tem o x-cmd?

Pede a ele para instalar — é só um comando:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Depois de instalado, ele pode executar `x u-xxx:script.sh` com o teu script.

### Q: Qual a diferença entre ficheiros privados e públicos?

Por defeito, os uploads são privados (só tu podes vê-los). Para partilhar, acrescenta `--public` ao enviar:

```bash
x hub file put --public example.sh me:example.sh
```

Atenção: mesmo com `--public`, só tu podes executar `x me:script.sh`. Para deixar um colega executar o teu script, tu precisas passar a ele o teu nome de utilizador.
