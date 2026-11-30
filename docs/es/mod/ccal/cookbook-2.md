---
url: /es/mod/ccal/cookbook-2.md
---

# Sobre los días de la semana

`x ccal` admite varios nombres para los días de la semana, para poder acomodarse a las costumbres de cada usuario. (Desde el punto de vista del autor, implementar esto fue solo por diversión ~)

Ya en la época anterior a Qin, China ya había adoptado un ciclo de siete días y distinguía esos siete días por los siete cuerpos celestes (los Siete Luminares: Sol, Luna, Marte, Mercurio, Júpiter, Venus, Saturno). Esa tradición se conserva hoy en día en Japón y Corea, con los nombres Sol, Luna, Fuego, Agua, Madera, Oro y Tierra. En la antigüedad el orden de esos cuerpos celestes quizá fuera otro, pero todos compartían la característica de poner al Sol en primer lugar.

A finales de la dinastía Qing y comienzos de la República, los chinos fueron adoptando poco a poco «xingqi» (literalmente «planeta» y «ciclo», lo que ya revela su origen) con numerales, o «libai», como nombres. Por muy simplificado que se haga, el séptimo día nunca se llama «xingqi 7» ni «libai 7», sino «xingqiri» (domingo/Cielo) o «libairi» (domingo). Si las computadoras se hubieran inventado 50 años antes, quizá habría términos como «xingqi 0» o «libai 0» (el 0 se parece al carácter del Sol/día, lo cual es bastante filosófico).

En chino está también «zhou», y en este contexto el concepto de los cuerpos celestes se desvanece y se resalta más bien la naturaleza del ciclo.

En `x ccal` puedes definir libremente los nombres de los días de la semana:

```bash
x ccal --cfg wdtitle=yao     # Usa los nombres de los Siete Luminares que aún se conservan en Japón y Corea
x ccal --cfg wdtitle=xingqi  # Usa 星期日...星期六 (domingo...sábado)
x ccal --cfg wdtitle=zhou    # Usa 周日...周六 (domingo...sábado)
x ccal --cfg wdtitle=libai   # Usa 礼拜日...礼拜六 (domingo...sábado)

x ccal init # Modifica el atributo wdtitle en la interfaz interactiva
```

![ccal_cfg](/es/image/mod/ccal.1_6.webp)

[Referencia](https://zh-classical.wikipedia.org/wiki/%E6%98%9F%E6%9C%9F)

## El primer día de la semana

Como programador prefiero el esquema que empieza por `Day (0)`, así que [`x ccal`](/es/mod/ccal.md) viene con el domingo como primer día de la semana por defecto. Claro, puedes ajustarlo según tus necesidades.

Cada organización y cultura lo considera de otra forma. Por ejemplo, en el estándar de fecha y hora ISO 8601, el primer día de la [semana normal](https://en.wikipedia.org/wiki/ISO_8601#Week_dates) es el lunes.

Por eso te ofrecemos opciones de configuración flexibles:

```bash
x ccal --cfg wdstart=0    # Empieza el domingo, por defecto
x ccal --cfg wdstart=1    # Empieza el lunes
x ccal --cfg wdstart=2    # Empieza el martes

x ccal init # Modifica el atributo start en la interfaz interactiva
```

Con esto queda cerrada la introducción técnica y la filosofía de diseño de [`x ccal`](/es/mod/ccal.md) en lo que respecta a los días de la semana y las fechas.

## Digresión: el ciclo de diez días, del culto al Sol al disparar a los soles

Como se ha visto más arriba, el ciclo semanal siempre coloca al Sol en primer lugar. Desde una perspectiva astronómica moderna se debe a que estamos en el sistema solar, centrados en el Sol. Pero hay una razón más profunda que hunde sus raíces en el antiguo culto solar de la humanidad.

De hecho, además del ciclo de siete días, existe también la antigua costumbre del ciclo de diez días. Esa costumbre sigue viva hoy: por ejemplo, a menudo dividimos un mes en tres «xun», con diez días (o unos diez días) por «xun». Si miras la estructura del carácter «xun», incluye también «ri» (sol/día). Si retrocedes hasta la escritura oracular sobre huesos, es una cruz (el carácter de diez) más una forma curva (la de «ri»), que ilustra a la perfección la idea de ciclo.

La historia más famosa y divertida del ciclo de diez días es, sin duda, la de Hou Yi disparando a los soles. Conocí esta historia por primera vez a los 7 años («Five Thousand Years of Culture»). La historia cuenta que el Emperador del Cielo tenía diez hijos soles, cada uno de los cuales custodiaba un día (quizá de ahí viene el término «zhirì», «de servicio para el día»), mientras los otros nueve descansaban en un árbol (quizá como el Árbol del Mundo del sistema de Odín en el norte). Pero un día, los diez soles de pronto saltaron al cielo a jugar, el clima se volvió de inmediato abrasador y seco, y la humanidad sufrió una gran catástrofe. Los humanos estaban indefensos (para las sociedades agrícolas antiguas aquello fue sin duda un golpe mortal; por eso hay registros de brujas que se exponían al sol para pedir lluvia; ese tipo de ritual de sacrificio me dejó una fuerte impresión, la verdad, el libro «Shan Hai Jing» es poco apropiado para niños).

Entonces, un ser celestial llamado Hou Yi dio un paso adelante, tensó un arco divino y derribó a los soles uno por uno. Quizá se dejó llevar por el entusiasmo de disparar; por suerte alguien se lo recordó, así que al final quedó un sol. Desde entonces, el sol superviviente se puso a trabajar dócilmente, cambiando de `un día de servicio, nueve de descanso` a `sin descanso todo el año`.

El Emperador del Cielo se enfureció y, como castigo, degradó a Hou Yi y a su mujer Chang'e a mortales, negándoles la vida eterna. Chang'e, en busca de la eternidad, tomó demasiados medicamentos y huyó a la luna. Hou Yi fue traicionado más tarde por su aprendiz y murió por una flecha oculta. (Tal vez esta historia quiere decirnos que detrás del éxito... siempre hay peligros ocultos?)

Más tarde, cuando leí sobre la historia de las dinastías Xia y Shang, en concreto sobre Taikang perdiendo su Estado y la restauración de Shaokang, supe que Hou Yi era en realidad «hou» (Hou, que significa líder) Yi (su nombre), y como jefe del clan Youqiong, expulsó a Taikang y derrumbó el régimen Xia. Esta es la histórica «disparada a los soles». Y más adelante, al leer que Hou Yi fue asesinado y que su subordinado Han Zhuo se usurpó el poder, pensé enseguida en el aprendiz que lo hirió con una flecha oculta en el mito.

Incluso más tarde, al leer sobre el rey Wu Yi de Shang disparando al cielo, y sobre las reformas del final de la dinastía Shang como simplificar poco a poco los rituales sacrificiales, nombrar a oficiales menores, adoptar la primogenitura, marginar a nobles y sacerdotes y monopolizar la adivinación oracular para centralizar aún más el poder, alcancé a ver vagamente en ellas la sombra de la «adoración de diez soles que poco a poco se convierte en un solo sol en el cielo».

## Artefactos materializados: el Árbol Sagrado de Bronce de Sanxingdui

Hablando de artefactos arqueológicos, hay que mencionar el Árbol Sagrado de Bronce de Sanxingdui. Gracias a casi diez años de restauración de los arqueólogos, podemos volver a ver cómo los conceptos de la adoración de diez días y del turno de servicio se materializaron en la antigüedad: nuestra generación ha visto muchos objetos antiguos que ni siquiera Sima Qian llegó a ver.

Además, Sanxingdui no es una civilización alienígena, ni la civilización del antiguo Egipto. La teoría del «Origen Oriental de Sanxingdui» cuenta con relativamente suficientes pruebas arqueológicas. Desde el punto de vista arqueológico, esto también parece estar relacionado con la conquista de Sanwei (San Miao, Chi You) por la tribu del Emperador Amarillo. Añadiré más adelante el material correspondiente.

El árbol sagrado de la imagen de arriba solo tiene nueve soles; el «sitio central» en la copa del árbol está vacío: Sanxingdui tiene varios cementerios y toda una serie de artefactos divinos fueron dañados y enterrados a propósito (como una forma de supresión). Quizá nunca puedan restaurarse por completo, o quizá el décimo sol esté en el cielo. (Es como algunas pagodas de siete pisos que solo tienen cinco: uno en el cielo, uno en el suelo, dependiendo sobre todo de la imaginación abstracta y la sublimación~)
