---
url: /pl/start/ai-llm.md
---

# Praca z AI/LLM

x-cmd angażuje się we wprowadzaniu możliwości AI/LLM w najprostszy sposób, aby zwiększać wydajność pracy użytkownika.


## Modele lokalne i chmurowe uzupełniają się, każdy pokazuje swoją siłę

1. Opakowaliśmy różne CLI usług LLM w spójny sposób. Użytkownicy mogą bezszelestnie używać `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama) w połączeniu z bieżącym środowiskiem shella (zmienne, pliki), aby rozmawiać z LLM.
2. Uważamy, że lokalny LLM chroni prywatność i uzupełnia chmurowy LLM; nasze rozwiązanie opiera się na bezszelestnej interakcji lokalnego LLM z chmurowym, przy czym każdy pokazuje swoją siłę.
3. W przypadku lokalnych usług modeli skupiamy się na obsłudze [ollama](https://ollama.ai); na podstawie realnego doświadczenia ulepszyliśmy `ls` (podgląd pobranych lokalnie modeli), `la` (podgląd dostępnej listy modeli), `run`, `pull`; dodatkowo na bazie API ollama zaimplementowaliśmy też interfejsy spójne z modułami openai, gemini, mistral i moonshot.


Poniżej prezentacje interakcji z gemini, ollama i gpt-4o przy realizacji zadań.

## Moduły aplikacji AI

Skupiamy się na poprawie doświadczenia pracy z LLM w wierszu poleceń, pomagając użytkownikom sprawniej realizować zadania dzięki wsparciu AI (jiāchí — wzmocnienie):

1. [moduł co -- copilot](https://x-cmd.com/mod/co): x-cmd ulepszy wszystkie klasyczne polecenia, które da się wzmocnić za pomocą LLM. Będziemy dodawać prompty, aby ograniczać halucynacje LLM, z ostatecznym celem, aby modele typu llama 3 8B potrafiły poprawnie generować polecenia na podstawie języka naturalnego użytkownika w większości scenariuszy.
2. Wyniki wszystkich poleceń wiersza poleceń można przesyłać potokiem do CLI LLM implementujących interfejs czatu -- @o ([ollama](/pl/mod/ollama.md)), @gpt ([openai](/pl/mod/openai.md), gpt3.5), @gpt4 ([openai](/pl/mod/openai.md) gpt4), @gemini ([gemini](/pl/mod/gemini.md)) -- albo generując tekst na podstawie promptów użytkownika, albo rozpoczynając rozmowę o wynikach.
3. x-cmd w pełni wykorzysta możliwości LLM, dostarczając moduły aplikacji LLM, takie jak tłumaczenie (tran), pisanie ([writer](/pl/mod/writer.md)), lokalne rozpoznawanie obrazów (llava) i lokalną transkrypcję audio ([whisper](/pl/mod/whisper.md)).

W trakcie prac, warto czekać na ciąg dalszy:

1. Każdą dziedzinę można dostosować. Dzięki temu, że shell w x-cmd łatwo da się łączyć (niánhé) i rozszerzać, wykorzystamy mechanizm modułów x-cmd oraz technologię Agentów LLM, aby rozszerzać funkcje klasycznych poleceń.
2. x-cmd wykorzysta swoje ponad 500 otwartoźródłowych pakietów, aby wlać w LLM więcej energii działania (xíngdònglì).


Poniżej próby z co i tran.


## Powiązane [moduły AI/LLM](/pl/mod/llmf.md)

- Klient API:
  - [openai](/pl/mod/openai.md): klient usługi OpenAI
  - [gemini](/pl/mod/gemini.md): klient usługi Gemini
  - [mistral](/pl/mod/mistral.md): klient usługi Mistral
  - [moonshot](/pl/mod/moonshot.md): klient usługi Moonshot
  - [jina](/pl/mod/jina.md): klient usługi Jina

- Modele lokalne i moduły aplikacji:
  - [ollama](/pl/mod/ollama.md): ulepszenie CLI Ollama (interaktywne ulepszenia ls, la, run, pull) oraz klient usługi
  - [llmf](/pl/mod/llmf.md): ten moduł zapewnia zarządzanie modelami lokalnymi i klienta usługi API opartego na llamacpp
  - llava
  - [whisper](/pl/mod/whisper.md): lokalne rozpoznawanie mowy przez AI

- Aplikacje:
  - tran: moduł tłumaczenia odpowiedni do wielu formatów i środowisk przetwarzania wsadowego (TODO)
  - txt: zarządzanie treścią tekstową z wiersza poleceń
  - md: bardziej elegancki podgląd dokumentów Markdown dzięki podświetlaniu składni. (TODO)
  - chat: narzędzie wiersza poleceń Chatgpt
  - coco: coco zapewnia operacje związane z kodem; nasze moduły językowe obsługują `,` i `,,`
  - co: skrót od copilot, generuje polecenia shella wykonywalne lokalnie, najlepiej jednolinijkowe

## Powiązane [pakiety AI/LLM](/pl/pkg/whispercpp.md)

- [how2](/pl/pkg/how2.md): how2 to narzędzie do znajdowania najprostszego sposobu wykonania zadania w shellu Unixa.
- [catai](/pl/pkg/catai.md): CatAI to oprogramowanie wiersza poleceń napisane w TypeScript, które pozwala użytkownikom uruchamiać modele GGUF (Generalized Galerkin Unstructured Finite element) na własnym komputerze za pośrednictwem interfejsu czatu.
- [whispercpp](/pl/pkg/whispercpp.md): whisper.cpp to lekka biblioteka inteligentnego rozpoznawania mowy napisana w C/C++, port modelu Whisper firmy OpenAI, zaprojektowana tak, by realizować funkcję zamiany audio na tekst za pomocą modeli głębokiego uczenia.
- llamafile:

## TODO

Pojawia się obecnie zbyt wiele oprogramowania AI i nie da się zintegrować wszystkiego w pkg. Poniżej najpierw wymienione nieuzintegrowane narzędzia AI, do których użytkownicy mogą też zajrzeć:

- [LocalAI](https://localai.io/basics/getting_started/)
