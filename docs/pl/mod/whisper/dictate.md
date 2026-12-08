---
url: /pl/mod/whisper/dictate.md
---
# x whisper dictate

Mowa na tekst

## Użycie

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | Ścieżka do pliku audio do rozpoznania |
| `-m`, `--model` &lt;name&gt; |  | Jawnie określ model używany do rozpoznawania |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Zapisz wynik w pliku |
| `-t`, `--threads` &lt;N&gt; |  | Liczba wątków używanych podczas obliczeń |
| `-p`, `--processors` &lt;N&gt; |  | Liczba procesorów używanych podczas obliczeń |
| `-ot`, `--offset-t` &lt;N&gt; |  | Przesunięcie czasu w milisekundach |
| `-on`, `--offset-n` &lt;N&gt; |  | Przesunięcie indeksu segmentu |
| `-d`, `--duration` &lt;N&gt; |  | Czas trwania przetwarzanego dźwięku w milisekundach |
| `-mc`, `--max-context` &lt;N&gt; |  | Maksymalna liczba przechowywanych tokenów kontekstu tekstowego |
| `-ml`, `--max-len` &lt;N&gt; |  | Maksymalna długość segmentu w znakach |
| `-bo`, `--best-of` &lt;N&gt; |  | Liczba najlepszych kandydatów do zachowania |
| `-bs`, `--beam-size` &lt;N&gt; |  | Rozmiar wiązki dla wyszukiwania wiązkowego |
| `-wt`, `--word-thold` &lt;N&gt; |  | Próg prawdopodobieństwa znaczników czasu słów |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Próg entropii dla błędu dekodera |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Próg logarytmicznego prawdopodobieństwa dla błędu dekodera |
| `-l`, `--language` &lt;LANG&gt; |  | Język wypowiedzi |
| `--prompt` &lt;PROMPT&gt; |  | Prompt początkowy |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | Urządzenie OpenVINO używane do wnioskowania kodowania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Zapisz wynik w pliku CSV |
| `--json` | Zapisz wynik w pliku JSON |
| `--txt` | Zapisz wynik w pliku tekstowym |
| `--srt` | Zapisz wynik w pliku srt (napisy) |
| `--karaok` | Wygeneruj skrypt do tworzenia widea karaoke |
| `-fp`, `--font-path` | Ścieżka do czcionki o stałej szerokości dla widea karaoke |
| `-ovtt`, `--output-vtt` | Zapisz wynik w pliku vtt |
| `-sow`, `--split-on-word` | Dziel po słowach, a nie po tokenach |
| `-debug`, `--debug-mode` | Włącz tryb debugowania |
| `-tr`, `--translate` | Tłumacz z języka źródłowego na angielski |
| `-di`, `--diarize` | Diaryzacja mówców dla dźwięku stereofonicznego |
| `-tdrz`, `--tinydiarize` | Włącz tinydiarize (wymaga modelu tdrz) |
| `-nf`, `--no-fallback` | Nie używaj awaryjnego spadku temperatury podczas dekodowania |
| `-ojf`, `--output-json-full` | Dołącz więcej informacji do pliku JSON |
| `-ps`, `--print-special` | Drukuj tokeny specjalne |
| `-pc`, `--print-colors` | Drukuj kolory |
| `-pp`, `--print-progress` | Wyświetlaj postęp |
| `-nt`, `--no-timestamps` | Nie drukuj znaczników czasu |
| `-dl`, `--detect-language` | Zakończ po automatycznym rozpoznaniu języka |
| `-ls`, `--log-score` | Zapisuj najlepsze wyniki dekodera dla tokenów |
| `-ng`, `--no-gpu` | Wyłącz GPU |
