---
url: /pl/mod/mac/tidsudo.md
---
# x mac tidsudo

Zarządzanie obsługą TouchID dla uwierzytelniania sudo

## Przykłady

Używaj odcisku palca (TouchID) do uwierzytelniania sudo, z powrotem do weryfikacji hasłem w razie niepowodzenia

```sh
x mac tidsudo enable
```

Sprawdzić bieżący stan uwierzytelniania TouchID

```sh
x mac tidsudo status
```

Wyłącz TouchID dla uwierzytelniania sudo i przywróć weryfikację wyłącznie hasłem

```sh
x mac tidsudo disable
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Sprawdzić, czy TouchID jest włączony dla uwierzytelniania sudo |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | Używaj odcisku palca (TouchID) do uwierzytelniania sudo, z powrotem do weryfikacji hasłem w razie niepowodzenia |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | Wyłącz TouchID dla uwierzytelniania sudo i przywróć weryfikację wyłącznie hasłem |


### x mac tidsudo status

Sprawdzić, czy TouchID jest włączony dla uwierzytelniania sudo


- **Użycie**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

Używaj odcisku palca (TouchID) do uwierzytelniania sudo, z powrotem do weryfikacji hasłem w razie niepowodzenia


- **Użycie**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

Wyłącz TouchID dla uwierzytelniania sudo i przywróć weryfikację wyłącznie hasłem


- **Użycie**:

```sh
x mac tidsudo disable
```