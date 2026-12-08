---
url: /pl/mod/claw/cookbook-3.md
---

# Podłączenie do czatów grupowych Feishu

Ten przewodnik pomoże Ci szybko skonfigurować i uruchomić monitorowanie czatów grupowych Feishu. Postępuj zgodnie z poniższymi krokami, aby podłączyć bota do grupy Feishu, i wybierz — zależnie od preferencji — sterowanie monitorowaniem za pomocą **poleceń w czacie prywatnym** albo **poleceń w terminalu**.

## Wymagania wstępne

Przed rozpoczęciem monitorowania czatu grupowego upewnij się, że spełnione są te wymagania:

- **Bot został dodany do czatu grupowego**: najpierw dodaj bota do grupy Feishu, którą chcesz monitorować
- **Aplikacja ma uprawnienie „odbieraj wszystkie wiadomości w grupie"**: w [konsoli dewelopera Feishu](https://open.feishu.cn/app) uzyskaj uprawnienie aplikacji `im:message.group_msg`

![feishu scope](/pl/image/mod/claw.2_2.webp)

Gdy wymagania są spełnione, możesz wybrać jedną z dwóch metod poniżej:

## Włączanie monitorowania czatu grupowego przez czat prywatny

> 💡 **Wymaganie dla tej metody**: x claw musi działać w tle z co najmniej jedną podłączoną platformą IM — kanał czatu prywatnego nie ogranicza się do Feishu. Polecenie możesz wysłać w czacie prywatnym **WeChat / Feishu / Telegram / WeChat Work**, aby włączyć monitorowanie grup Feishu. Przewodniki konfiguracji: [WeChat](/pl/mod/claw/cookbook-1.md) · [Feishu](/pl/mod/claw/cookbook-2.md) · [WeChat Work](/pl/mod/claw/cookbook-4.md) · [Telegram](/pl/mod/claw/cookbook-5.md).

Po prostu wyślij mu polecenie w czacie prywatnym, a on otworzy kanał w tle:

- **Włącz monitorowanie konkretnej grupy**: powiedz mu „Włącz monitorowanie dla [Dev Tech Group]"
- **Włącz monitorowanie wszystkich grup**: powiedz mu „Włącz monitorowanie dla wszystkich moich grup Feishu"

## Zarządzanie połączeniami czatów grupowych w terminalu

Jeśli wolisz precyzyjną kontrolę z terminala lokalnego lub serwerowego, wykonaj poniższe kroki:

### Krok 1: Podłącz czaty grupowe

Zależnie od potrzeb wybierz odpowiednie polecenie:

- **Podłącz konkretny czat grupowy**:

```bash
# 1. Pobierz identyfikator grupy (zaczyna się od oc_)
x feishu group ls
# 2. Podmień poniższy identyfikator na właśnie znaleziony, a następnie uruchom
x claw connect feishu:oc_xxx
```

- **Podłącz wszystkie czaty grupowe**:

```bash
x claw connect feishu:groups

```

### Krok 2: Uruchom lub sprawdź usługę

- **Jeśli `x claw` jeszcze nie działa**, uruchom: `x claw start`
- **Jeśli `x claw` już działa**: nie trzeba restartować — przejdź prosto do grupy Feishu i sprawdź odpowiedź bota.

## FAQ

### P: Dlaczego AI czasem odpowiada wolno?

To dlatego, że x feishu stosuje mechanizm **Adaptive Polling**. Aby uniknąć osiągania limitów API Feishu i zoptymalizować wykorzystanie zasobów, x feishu dynamicznie dostosowuje interwał odpytywania wiadomości na podstawie ostatniej aktywności każdej grupy:

| Aktywność grupy | Czas od ostatniej wiadomości | Interwał odpytywania |
| --- | --- | --- |
| Aktywna | W ciągu 1 minuty | 2 sekundy |
| Normalna | W ciągu 5 minut | 10 sekund |
| Nieaktywna | Ponad 5 minut | 30 sekund |
