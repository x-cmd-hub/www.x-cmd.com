---
url: /es/mod/ccal/cookbook-4.md
---

# Días favorables y desfavorables

Las costumbres populares sobre los días favorables y desfavorables solo pueden verse como un fenómeno social y cultural, una forma de misticismo que no puede refutarse. Aun así, creo que cumplen dos funciones:

1.  **Aliviar la fatiga de decisión**: Cuando hay que decidir dónde almorzar en la empresa, quienes sufferimos fatiga de decisión escribimos un generador de números aleatorios para decidir el restaurante del día. En mi opinión, los días favorables y desfavorables pueden sustituir a los números aleatorios y ayudar a las personas con fatiga de decisión a repartir su energía decisoria allí donde de verdad hace falta.
2.  **Coordinación de la comunidad**: Por ejemplo, lo ideal es que los eventos alegres y los tristes no coincidan el mismo día.

¡Claro que mi motivación principal es la curiosidad! La curiosidad es el mayor motor detrás de este [módulo ccal](/es/mod/ccal.md) ~

## Funciones ya integradas en `x ccal`

```bash
x ccal              # Vista interactiva
x ccal i            # Ver el día de hoy
x ccal i 2008-8-8   # Ver el día de inauguración de los Juegos Olímpicos de Pekín
x ccal i 2025-6-8   # Ver el 8 de junio de 2025. Ojo: ese día es un día San Niang Sha.
```

## Tabúes comunes

### [San Niang Sha](https://baike.baidu.com/item/%E4%B8%89%E5%A8%98%E7%85%9E/3683402) (también llamado por error San Yang Sha)

1.  Las bodas deberían evitar los días San Niang Sha.
2.  Historia de fondo: San Niang era una mujer independiente y de mentality moderna que se negó rotGwade a tolerar muestras de afecto. Al proteger a las personas solteras, a la vez creaba potencialmente más solteros.
3.  Se dice que si una boda se celebra en un día "San Niang Sha", la energía favorable de la novia será desbordante. Por eso la novia debería llevar un velo rojo y estar protegida por un paraguas rojo durante la ceremonia.

La tradición popular sostiene que el 3, 7, 13, 18, 22 y 27 de cada mes lunar son días San Niang Sha. Sin embargo, en la práctica también hay que tener en cuenta los troncos celestiales y las ramas terrestres del día:

```markdown
El día 3 que coincide con un día Geng Wu
El día 7 que coincide con un día Xin Wei
El día 13 que coincide con un día Wu Shen
El día 18 que coincide con un día Ji You
El día 22 que coincide con un día Bing Wu
El día 27 que coincide con un día Ding Wei
```

Así que la probabilidad real de que ocurra es muy baja. Curiosamente, en junio de 2025, el mes en que se terminó este módulo, el día 8 es efectivamente un día San Niang Sha.

### Yang Gong Ji

En los días Yang Gong Ji se recomienda no celebrar bodas, no realizar obras, no visitar a parientes, no viajar lejos ni hacer recorridos largos.

A lo largo del año hay trece días Yang Gong Ji: el 13 del primer mes, el 11 del segundo, el 9 del tercero, el 17 del cuarto, el 15 del quinto, el 13 del sexto, el 11 del séptimo, el 29 del séptimo, el 27 del octavo, el 25 del noveno, el 23 del décimo, el 21 del undécimo y el 19 del duodécimo.

Esta costumbre está extendida hoy en día en zonas como la ciudad de Shijiazhuang y el condado de Lingshou, en la provincia de Hebei, y entre el pueblo hakka de Dongshan, en Chengdu, provincia de Sichuan.

Referencia: [Yang Gong Ji](https://baike.baidu.com/item/%E6%9D%A8%E5%85%AC%E5%BF%8C%E6%97%A5/3630656)

## Los doce dioses de Jian Chu

Los doce dioses de Jian Chu son un método tradicional chino para elegir fechas favorables. Estas doce divinidades - Jian, Chu, Man, Ping, Ding, Zhi, Po, Wei, Cheng, Shou, Kai y Bi - se turnan cada día en un ciclo. La divinidad que preside cada día determina si el día es favorable o desfavorable y qué actividades le convienen.

El origen de los doce oficiales del día no está claro, pero puede rastrearse hasta finales del período de las Guerras de los Estados. En los "Libros de los Días" hallados en las tablillas de bambú de Jiudian Chu y en las de Yunmeng Qin aparecen doce nombres de divinidades llamados "Chu". Según la región por la que se difundieron, se dividen en Qin Chu, en el estado de Qin, y Chu Chu, en el estado de Chu. Ambas regiones tenían doce nombres de divinidades, que no eran del todo idénticos, lo que sugiere un posible origen común. Como los estados de Chu y Qin usaban calendarios distintos, también diferían el mes y el día de inicio para calcular Jian Chu, con una diferencia de dos meses entre ellos, aunque ambos seguían un ciclo de doce días. El "Libro de los Días" de las tablillas Qin integró tanto Chu Chu como Qin Chu.

La rima mnemotécnica sobre la favorables de las doce estrellas es: "Jian, Man, Ping y Shou son negros; Chu, Wei, Ding y Zhi son amarillos; Cheng y Kai sirven para todo; a Po y Bi mejor no encontrárselos".

-   **Días del camino amarillo (días favorables)**: Chu, Wei, Ding, Zhi. Entre ellos, los días Cheng y Kai son especialmente indicados para cualquier asunto.
-   **Días del camino negro (días desfavorables)**: Jian, Man, Ping, Shou. Entre ellos, los días Po y Bi no son indicados para nada.

| Estrella | Explicación                                                                                     |
| :--- | :--------------------------------------------------------------------------------------------- |
| Jian | Se refiere al comienzo de algo todavía sin terminar. Se puede realizar cualquier asunto, pero conviene evitar las obras. |
| Chu  | Se refiere a la idea de despejar. Es muy favorable para deshacerse de lo viejo y dar la bienvenida a lo nuevo. |
| Man  | Se refiere a la idea de plenitud. Es favorable para los sacrificios, pero desfavorable para lo demás. El menos indicado para bodas. |
| Ping | Se refiere a la idea de buenaventura. Se pueden celebrar tanto los eventos alegres como los tristes. |
| Ding | Se refiere a que todo queda resuelto. Es indicado para adopciones, negocios, visitas, exámenes, etc. Es desfavorable para otros asuntos desafortunados. |
| Zhi  | Se refiere a la terquedad y la rigidez en todos los asuntos. Conviene evitar todos los eventos alegres y tristes. |
| Cheng | Se refiere al logro de todo. Se pueden realizar tanto los eventos alegres como los tristes. |
| Shou | Se refiere a la idea de recoger o reunir. Solo es indicado para recoger, reclamar o enterrar. Es desfavorable para otros asuntos desafortunados. |
| Po   | Se refiere a la idea de romper o quebrantar. Evita todos los eventos alegres y tristes. A este día se le llama el día Xing Po. |
| Wei  | Se refiere a la idea de actuar con cautela en todos los asuntos. Se pueden realizar, pero con cautela; los asuntos grandes deberían tratarse como menores. |
| Kai  | Se refiere a estar abierto y sin obstáculos, se puede hacer cualquier cosa. |
| Bi   | Se refiere a estar bloqueado o cerrado. Es indicado para recoger o enterrar, pero no para otros asuntos. |

**Referencias:**

-   [Wikipedia, los doce dioses de Jian Chu](https://zh.wikipedia.org/wiki/%E5%BB%BA%E9%99%A4%E5%8D%81%E4%BA%8C%E7%A5%9E)
-   [Baidu Baike, los doce oficiales del día](https://baike.baidu.com/item/%E5%8D%81%E4%BA%8C%E5%BB%BA%E6%98%9F/2146343)
-   [Los doce oficiales del día](https://www.huaxia.com/c/2023/06/26/1718541.shtml)

## Rokuyō

Rokuyō apareció por primera vez en "Kong Ming Liu Yao Xing" (las Seis Estrellas de Zhuge Liang), mientras que otra teoría atribuye su creación a "Li Chunfeng" de la dinastía Tang (uno de los autores del Tui Bei Tu).

En Japón, tras entrar en la era Meiji, las anotaciones que predecían la buena y la mala suerte en los calendarios se consideraron superstición y fueron prohibidas por el gobierno. Solo se permitió que quedara "Rokuyō", lo que llevó a su rápida popularización entre la población japonesa.

El Rokuyō japanese actual difiere de la versión china antigua, e incluso difiere del Rokuyō anterior a finales del período Edo.

`x ccal` incluye el Rokuyō japonés, en parte por curiosidad y en parte porque estos términos también se usan en la vida cotidiana.

**Fórmula de cálculo**: `(Lunar Month + Lunar Day) % 6`
Un resto de cero es Taian, un resto de uno es Shakku, y la secuencia es la siguiente.

El siguiente contenido se basa en [Wikipedia en japonés, Rokuyō](https://ja.wikipedia.org/wiki/%E5%85%AD%E6%9B%9C)

### Taian: Todo en paz

Taian (tai-an) se considera un día adecuado para cualquier asunto y significa "muy buena suerte".

Se considera el día más favorable de los Rokuyō, dicho que trae suerte en todos los asuntos y en el que nada sale mal. "Taian" procede de "Tai An" (gran paz), por lo que actividades como las bodas y el Jōtō-shiki (ceremonias de colocación de la viga cumbrera) suelen celebrarse en días Taian. Mucha gente elige también este día para la matriculación de vehículos, la entrega del coche, el primer pico de pala de una obra o la entrega de llaves.

### Shakku: Peleas --

-   No es indicado para eventos alegres, asuntos oficiales, pleitos ni contratos. Solo el mediodía (de 11:00 a 13:00, la hora Wu) se considera favorable durante el día; el resto del tiempo es desfavorable.
-   Se dice que los días Akajita y Akaguchi del Onmyōdō, o Taishaku, se combinaron y se convirtieron en uno de los Rokuyō como día desfavorable. El día Akajita se considera el día que preside la divinidad Akajita, que gobierna la puerta occidental de Júpiter. Entre las seis divinidades rakshasa subordinadas que custodian las puertas, la tercera es una presencia amenazante, así que conviene evitar pleitos y contratos ese día. Además, el día Akaguchi se considera el día que preside la divinidad Akaguchi, que gobierna la puerta oriental de Júpiter. Entre las ocho grandes divinidades demoníacas subordinadas, la cuarta, Happatsu-sotsu, es una presencia que obstaculiza las discusiones de la gente, así que ese día también conviene evitar pleitos y contratos. El día Akajita tiene un ciclo de 6 días y el día Akaguchi uno de 8 días, de modo que los ciclos son distintos, pero se cree que ambos se resumieron e incorporaron a uno de los Rokuyō, hasta convertirse en "Shakku".
-   Como este día lleva el carácter "rojo", hay que tener cuidado con el fuego y los objetos afilados. Es decir, hay que estar atento a todo lo que se asocia con la "muerte".

**Diferencia con el día Chiku chino:**

-   El tercer día del primer mes lunar de cada año (también llamado Chi Gou Ri). Según las costumbres chinas tradicionales, es fácil tener discusiones y disputas con otras personas ese día. Para no provocar conflictos verbales, nadie sale a visitar a parientes y amigos, y se queda en casa para venerar a los dioses. Por eso, Chi Kou Ri también se llama "Xiao Nian Chao" (pequeño Año Nuevo).
-   [Wikipedia](https://zh.wikipedia.org/wiki/%E8%B5%A4%E5%8F%A3)

> **Comentario de Li**: Hecho para quedarse en casa. Mejor ni siquiera jugar a los RPG.

### Senshō: Quien golpea primero, gana

Senshō (sen-shō o sen-kachi en pronunciación japonesa) es un día adecuado para completar tareas cuanto antes, y encarna el sentido de "quien golpea primero, gana". Se dice que es favorable por la mañana y desfavorable por la tarde. Este día se considera favorable para resolver asuntos urgentes o para litigar. Antes también se escribía como "Sokki" (alegría rápida) o "Sokichi" (buena fortuna inmediata).

> **Comentario de Li**: No seas de los que esperan y ven; compra pronto y disfruta pronto.

### Tomobiki: Resultado indeciso

-   Tomobiki (to-mo-bi-ki) se considera un día en el que el resultado es indeciso, ni bueno ni malo. Por el contrario, si se interpreta como "ni ganar ni perder" o como "atraer amigos", puede considerarse un día favorable.
-   Los días Tomobiki son favorables por la mañana y por la tarde, pero desfavorables al mediodía.
-   Se cree que celebrar un funeral un día de Tomobiki "arrastrará a los amigos al inframundo" (es decir, la muerte). Por eso, los negocios del sector funerario y las crematorias pueden cerrar en días Tomobiki. Sin embargo, como el Rokuyō no tiene relación con el budismo, algunas sectas (como el Jōdo Shinshū) sí celebran funerales en días Tomobiki. Además, cada vez son más los ayuntamientos que están aboliendo la norma de que las crematorias cierren los días Tomobiki.
-   Se dice que la superstición de evitar los funerales en los días Tomobiki nació de la confusión con el chino "Tomobiki" (el que arrastra a los amigos), que no tiene nada que ver con el Rokuyō. La costumbre "Tomobiki" consiste en evitar viajar en la dirección que corresponde al signo del animal del día, o en evitar celebrar funerales ese día. Como la pronunciación es idéntica, se cree que ambos se confundieron.
-   Además, a la hora de organizar eventos festivos, algunas personas interpretan el ya citado "ni ganar ni perder" como "armonía conyugal" y por eso eligen ese día para la boda, o envían los obsequios de boda ese día para "compartir la felicidad".
-   Aunque la lectura "to-mo-bi-ki" es la habitual, su origen está en la palabra china "Liú Yǐn". Como se leyó en japonés y se le asignaron los caracteres "Tomobiki", no tiene relación con "atraer amigos". "Liú Yǐn" significa que los asuntos actuales continúan o se estancan, y es un "día para evaluar la situación y actuar". Si las cosas van bien, continúan; si van mal, hay que tomar medidas.

### Senpu: Quien actúa primero, pierde --

Un día en el que conviene evitar los asuntos urgentes. Se dice que las disputas y los asuntos oficiales tampoco son favorables, y lo mejor es mantener la calma en todo. Significa "quien actúa primero pierde", y es el contrario de Senshō. Se dice que en los días Senpu la mañana es desfavorable y la tarde favorable.

En el pasado, "Senpu" a veces se escribía como "Shōkichi" (buena fortuna menor) o "Shūkichi" (buena fortuna envolvente), y se consideraba un día favorable. La interpretación actual surgió de una lectura forzada de los caracteres.

> **Comentario de Li**: No hace falta madrugar este día; dormir hasta mediodía ahuyenta los males.

### Butsumetsu: Todos los méritos se disipan

Butsumetsu (bu-tsu-me-tsu) es el día más desfavorable de los Rokuyō. Originalmente llamado "Kyomō" (ni ganar ni perder), más tarde también se le llamó "Kūbō" (vacío). La gente lo interpretó como que todo está vacío, así que pasó a llamarse "Butsumetsu" (las cosas perecen), y luego se transformó en la ausencia de los méritos del Buda, por lo que se usó el carácter de "Buda". Sin embargo, los críticos señalan que, históricamente, la grafía "Butsumetsu" apareció por primera vez en el "Banreki Ryōmen Kagami" compilado en Enkyō 4 (1747), y que las ediciones posteriores siguieron usando esa grafía, mientras que la grafía de "las cosas perecen" apareció por primera vez en el "Ansei Zassho Banreki Taisei" (1854).

El día Butsumetsu se considera inadecuado para cualquier asunto. Es el día más desfavorable del Rokuyō, y existe la costumbre de evitar eventos festivos como las bodas. Muy poca gente elige celebrar una boda ese día. Por eso, algunos espacios de boda ofrecen descuentos los días Butsumetsu. Mientras que los demás Rokuyō tienen varias lecturas, Butsumetsu solo tiene una: "bu-tsu-me-tsu".

A menudo se interpreta mal de forma literal como el día del Nirvana (la muerte) del Buda (Shakyamuni). En el "Bunsei Ni U no Toshi Nenjū Kyōkun Uta Zen" de Bunsei 2 (1819) ya hay una explicación del Butsumetsu: "Se dice que es el aniversario de la muerte del Buda, inadecuado para cualquier asunto...". Sin embargo, como se ha mencionado antes, el Rokuyō no procede del budismo y no tiene relación con él. El día de la muerte de Shakyamuni se considera el 15 de febrero, y que el 15 del segundo mes lunar sea siempre un día Butsumetsu es solo una coincidencia.

Otros dicen: "Ese día hay que tener cuidado en todo, las enfermedades se alargan, pero los servicios budistas sí están permitidos".

Además, algunos interpretan "las cosas perecen" como "una vez que las cosas perecen, empiezan cosas nuevas", y creen que ese día es más adecuado para iniciar nuevas cosas que "Taian".
