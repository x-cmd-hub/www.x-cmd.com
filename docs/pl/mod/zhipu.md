---
url: /pl/mod/zhipu.md
---
# x zhipu

Użyj modelu AI Zhipu


::: tip
- Oficjalna strona Zhipu: https://bigmodel.cn
- Pobierz klucz API Zhipu: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- W środowisku interaktywnym użyj `x zhipu init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x zhipu --cfg apikey=<apikey>`, aby dodać apikey dostępu.
:::


## Przykłady

Testuj za pomocą modeli AI Zhipu

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x zhipu init](/pl/mod/zhipu/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x zhipu --cfg](/pl/mod/zhipu/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey i model |
| [x zhipu --cur](/pl/mod/zhipu/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
