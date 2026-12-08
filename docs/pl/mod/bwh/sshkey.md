---
url: /pl/mod/bwh/sshkey.md
---
# x bwh sshkey

Zarządzaj kluczami SSH swojej VPS.

## Przykłady

Pobiera i wyświetla klucz SSH powiązany z bieżącą VPS.

```sh
x bwh sshkey get
```

Aktualizuje klucz SSH bieżącej VPS.  Podaj nowy klucz SSH jako argument.

```sh
x bwh sshkey update <new_sshkey>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | Zaktualizuj klucze SSH dla poszczególnych maszyn wirtualnych w Hypervisor Vault. |
| [x bwh sshkey get](#x-bwh-sshkey-get) | Pobierz klucze SSH przechowywane w Hypervisor Vault oraz te przechowywane w Billing Portal. |


### x bwh sshkey update

Zaktualizuj klucze SSH dla poszczególnych maszyn wirtualnych w Hypervisor Vault.


- **Użycie**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

Pobierz klucze SSH przechowywane w Hypervisor Vault oraz te przechowywane w Billing Portal.


- **Użycie**:

```sh
x bwh sshkey get
```