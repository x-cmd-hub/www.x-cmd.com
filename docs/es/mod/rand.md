---
url: /es/mod/rand.md
---
# x rand

Generar datos aleatorios, incluidos UUID, enteros, flotantes, cadenas, direcciones de correo electrónico, direcciones IP, etc.

## Ejemplos

Ejemplo: Generar un número entero aleatorio entre 0-32767

```sh
x rand
```

Ejemplo: Generar un número entero aleatorio entre 0-32767

```sh
x rand int
```

Ejemplo: Generar un número entero aleatorio entre 1 y 100

```sh
x rand int 1 100
```

Ejemplo: Generar un número flotante aleatorio entre 0 y 100 con 4 decimales

```sh
x rand float 0 100 4
```

Ejemplo: Generar 6 dígitos aleatorios

```sh
x rand digit 6
```

Ejemplo: Generar UUID

```sh
x rand uuid
```

Ejemplo: Generar un identificador único en formato UUIDv7

```sh
x rand uuidv7
```

Ejemplo: Generar una cadena aleatoria de 16 caracteres

```sh
x rand string 16
```

Ejemplo: Generar 5 cadenas aleatorias de 8 caracteres

```sh
x rand string 8 5
```

Ejemplo: Generar una cadena alfabética aleatoria de 10 caracteres

```sh
x rand alpha 10
```

Ejemplo: Generar una cadena alfanumérica aleatoria de 12 caracteres

```sh
x rand alphanum 12
```

Ejemplo: Generar 8 letras minúsculas aleatorias

```sh
x rand lower 8
```

Ejemplo: Generar 8 letras mayúsculas aleatorias

```sh
x rand upper 8
```

Ejemplo: Generar una dirección de correo electrónico aleatoria

```sh
x rand email
```

Ejemplo: Generar 5 direcciones de correo electrónico aleatorias

```sh
x rand email 5
```

Ejemplo: Generar una dirección IP aleatoria

```sh
x rand ip
```

Ejemplo: Generar 10 direcciones IP aleatorias

```sh
x rand ip 10
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x rand uuid](/es/mod/rand/uuid.md) | Generar UUID (Identificador Único Universal) |
| [x rand uuidv7](/es/mod/rand/uuidv7.md) | Generar un identificador único en formato UUIDv7 |
| [x rand int](/es/mod/rand/int.md) | Generar un número entero aleatorio en el rango especificado |
| [x rand float](/es/mod/rand/float.md) | Generar un número flotante aleatorio en el rango especificado |
| [x rand decimal](/es/mod/rand/decimal.md) | Generar un número decimal aleatorio entre 0 y 1 |
| [x rand digit](/es/mod/rand/digit.md) | Generar una cadena de dígitos aleatoria de la longitud especificada |
| [x rand string](/es/mod/rand/string.md) | Generar una cadena aleatoria (incluidos letras, números y caracteres especiales) |
| [x rand alpha](/es/mod/rand/alpha.md) | Generar una cadena alfabética aleatoria |
| [x rand alphanum](/es/mod/rand/alphanum.md) | Generar una cadena alfanumérica aleatoria |
| [x rand lower](/es/mod/rand/lower.md) | Generar una cadena alfabética aleatoria en minúsculas |
| [x rand upper](/es/mod/rand/upper.md) | Generar una cadena alfabética aleatoria en mayúsculas |
| [x rand email](/es/mod/rand/email.md) | Generar una dirección de correo electrónico aleatoria |
| [x rand ip](/es/mod/rand/ip.md) | Generar una dirección IPv4 aleatoria |
