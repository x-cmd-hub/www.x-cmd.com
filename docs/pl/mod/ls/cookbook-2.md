---
url: /pl/mod/ls/cookbook-2.md
---

# x ls (2) - Przeglądanie informacji o systemie

## Przeglądanie informacji o procesach

`x ls :ps` udostępnia interaktywną aplikację, która pomaga szybko zobaczyć wszystkie działające procesy w bieżącym systemie i ich podstawowe informacje (na przykład identyfikator procesu, zużycie pamięci). Sprawdza się w przypadku użytkowników, którzy często kontrolują procesy.

```sh
x ls :ps
```

![x ls :ps 1](/pl/image/mod/ls.2_1.webp)

![x ls :ps 2](/pl/image/mod/ls.2_2.webp)

- W interaktywnej aplikacji:
   - Użytkownicy mogą korzystać ze skrótów klawiszowych, aby przeglądać kolejne procesy i oglądać szczegółowe informacje o każdym z nich.
   - Po wybraniu procesu i naciśnięciu Enter pojawia się menu skrótów z operacjami na następny krok, takimi jak wyświetlenie szczegółowych informacji czy zakończenie procesu.

## Przeglądanie informacji o procesorze

`x ls :cpu` pozwala szybko zobaczyć konfigurację i stan procesora w bieżącym systemie, w tym model procesora, liczbę rdzeni, liczbę wątków i inne.

```sh
x ls :cpu
```

![x ls :cpu](/pl/image/mod/ls.2_3.webp)

## Przeglądanie informacji o pamięci wirtualnej

`x ls :mem` wyświetla wykorzystanie pamięci wirtualnej w bieżącym systemie, w tym pamięć całkowitą, wykorzystaną, wolną i inne wskaźniki.

```sh
x ls :mem
```

![x ls :mem](/pl/image/mod/ls.2_4.webp)

---
[Więcej] Jeśli chcesz dowiedzieć się więcej o module ls, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/ls
