---
url: /pl/mod/lsio.md
---
# x lsio

LinuxServer.io to projekt społeczności skupiony na dostarczaniu wysokiej jakości obrazów kontenerów Docker. Oferowane obrazy obejmują różnorodne popularne aplikacje i narzędzia serwerowe, takie jak nginx, ffmpeg i inne.

Ten moduł został zaprojektowany, aby pomóc użytkownikom lepiej korzystać z obrazów udostępnianych przez LinuxServer.io.

## Przykłady

Wyświetl wszystkie obrazy Dockera dostarczane przez zespół linuxserver.io.

```sh
x lsio ls
```

Pobierz README.md obrazu linuxserver/code-server.

```sh
x lsio readme code-server
```

Wygeneruj plik szablonu compose dla konfiguracji obrazu linuxserver/nginx.

```sh
x lsio init nginx
```

Włącz czat z AI na podstawie zawartości pliku README.md obrazu linuxserver/ffmpeg.

```sh
x lsio chat ffmpeg
```

Przeszukaj witrynę linuxserver.io w poszukiwaniu wskazanej treści

```sh
x lsio : ffmpeg
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x lsio ls](/pl/mod/lsio/ls.md) | Wyświetl wszystkie obrazy Dockera dostarczane przez linuxserver.io |
| [x lsio readme](/pl/mod/lsio/readme.md) | Pobierz README.md wskazanego obrazu Dockera linuxserver |
| [x lsio init](/pl/mod/lsio/init.md) | Wygeneruj plik szablonu compose do zbudowania obrazu konfiguracyjnego |
| [x lsio chat](/pl/mod/lsio/chat.md) | Rozpocznij czat z AI na podstawie zawartości pliku README.md obrazu |
| [x lsio ddgo](/pl/mod/lsio/ddgo.md) | Przeszukaj witrynę linuxserver.io w poszukiwaniu wskazanej treści |
