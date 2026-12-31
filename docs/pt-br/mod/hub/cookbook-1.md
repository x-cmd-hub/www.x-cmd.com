---
url: /pt-br/mod/hub/cookbook-1.md
---

# Sem USB, sem Git — scripts na nuvem, o x me:script.sh roda em qualquer lugar

Você terminou um script em uma máquina e, em outra, basta abrir o terminal e rodar `x me:dev.sh` para continuar de onde parou. Sem pendrive, sem Git, sem atrito — desde que a máquina tenha o x-cmd, o seu script está ali esperando.

É isso que o `x hub` entrega: scripts na nuvem, um comando para rodar.

## Início rápido

### Etapa 1: entrar na conta

```bash
x hub login
```

Suporta login com GitHub ou WeChat. A conta é criada automaticamente no primeiro uso.

### Etapa 2: enviar o seu script

```bash
x hub file put example.sh me:example.sh
```

Envia o `example.sh` local para a nuvem no caminho `me:example.sh` (`me:` é a abreviação do seu nome de usuário).

### Etapa 3: baixar da nuvem e rodar

```bash
x me:example.sh
```

O x-cmd baixa automaticamente o script da nuvem e o executa localmente — a sensação é exatamente a de rodar um script local.

## Perguntas frequentes (FAQ)

### Q: Como funciona o caminho de arquivo na nuvem?

Em `me:example.sh`, `me:` é a abreviação do seu nome de usuário — equivale a `your-username:example.sh`. Ao compartilhar com um colega, troque `me` pelo seu nome de usuário real (por exemplo, `u-123456:example.sh`).

### Q: Como um colega roda o meu script se ele não tem o x-cmd?

Peça a ele para instalar — é só um comando:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Depois de instalado, ele pode rodar `x u-xxx:script.sh` com o seu script.

### Q: Qual a diferença entre arquivos privados e públicos?

Por padrão, os uploads são privados (só você pode vê-los). Para compartilhar, acrescente `--public` ao enviar:

```bash
x hub file put --public example.sh me:example.sh
```

Atenção: mesmo com `--public`, só você pode rodar `x me:script.sh`. Para deixar um colega rodar o seu script, você precisa passar a ele o seu nome de usuário.
