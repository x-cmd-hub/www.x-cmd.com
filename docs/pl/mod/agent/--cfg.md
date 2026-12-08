---
url: /pl/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Konfiguracja trwała (zapisywana do pliku, obowiązuje między sesjami powłoki)


::: info Kluczowe opcje konfiguracji:
- zero_harness: domyślne narzędzie AI (wewnętrznie czasem nazywane "harness")



Rodzina Claude: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Inne: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Przykłady

Przykład: ustaw Claude jako domyślne narzędzie

```sh
x agent --cfg zero_harness=claude
```

Przykład: wyświetl bieżącą konfigurację

```sh
x agent --cfg cat
```

Przykład: zresetuj całą konfigurację

```sh
x agent --cfg clear
```

## Użycie

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Czyści całą konfigurację i przywraca wartości domyślne |
| [x agent --cfg cat](#x-agent-cfg-cat) | Wyświetla aktualnie zapisane wartości konfiguracji |


### x agent --cfg clear

Czyści całą konfigurację i przywraca wartości domyślne


- **Użycie**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

Wyświetla aktualnie zapisane wartości konfiguracji


- **Użycie**:

```sh
x agent --cfg cat
```