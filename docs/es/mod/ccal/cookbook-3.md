---
url: /es/mod/ccal/cookbook-3.md
---

# Sistemas de cronología

## Nuestro país adopta el calendario gregoriano

El calendario gregoriano, conocido como calendario occidental durante la dinastía Qing, es el calendario estándar que se usa en China. Tras la fundación de la República de China, el señor Sun Yat-sen, al asumir la presidencia provisional, promulgó de inmediato la «Orden para adoptar el calendario solar».

El 27 de septiembre de 1949, la Primera Sesión Plenaria de la Conferencia Consultiva Política del Pueblo Chino decidió que la República Popular China adoptaría el sistema de cronología de la Era Común (EC), que se usa en todo el mundo.

> **EC 1 == Yuanshi 1**: El emperador Ping de Han, Liu Kan, subió al trono en el año anterior al primer año de la Era Común (a. C. 1). Por su corta edad, Wang Mang ejerció el poder y cambió el nombre de la era a [`Yuanshi`](https://baike.baidu.com/item/%E5%85%83%E5%A7%8B/3167180) al año siguiente (es decir, en el primer año de la Era Común). Por tanto, el `primer año de Yuanshi` del emperador Ping de Han es `EC 1`. Esta es otra prueba que se suma al argumento de que `[Wang Mang era un viajero del tiempo](https://www.bing.com/search?q=王莽是个穿越者)`.

## No hay año cero en la Era Común y la representación numérica de los años antes de Cristo

La cronología de la Era Común fija como primer año el del nacimiento de Jesús, es decir, el primer año de la Era Común (EC 1). El año anterior al primer año de la Era Común (a. C. 1) es el año previo al primer año, no el año cero de la Era Común.
Por tanto, el año que sigue al a. C. 1 es el EC 1.

Para facilitar los cálculos, en los años anteriores a la Era Común se usa un signo negativo y el valor numérico se incrementa en uno:

| Evento                                     | Representación numérica | Cronología de la Era Común |
| :---------------------------------------- | :----------------------- | :-------------------- |
| Artículo escrito                           | 2025                     | EC 2025               |
| Nacimiento de Jesús, el emperador Ping de Han cambia la era (Año Yuanshi 1) | 1                        | EC 1                  |
| Qin Shi Huang destruye Qi y unifica China  | -220                     | a. C. 221             |
| Batalla de Muye, el rey Wu conquista Yin      | -1045                    | a. C. 1046            |

Esto **da lugar** además a una pregunta: ¿comienza el siglo XXI en el año 2000 o en el 2001?

Los documentos oficiales suelen reconocer 2001 como el primer año del siglo XXI y 2000 como el último año del siglo **XX**. Por ejemplo, el [Discurso de Año Nuevo de 2001: Creemos juntos un nuevo siglo hermoso](https://www.gov.cn/gongbao/content/2001/content_61231.htm) menciona «extender las felicitaciones por la primera Fiesta de Año Nuevo del nuevo siglo».

## Cronología de Xuanyuan (el Emperador Amarillo), calendario daoísta

1.  Usa el calendario lunar tradicional chino, no el calendario gregoriano.
2.  Según la enseñanza daoísta, el Emperador Amarillo comenzó a gobernar a los 20 años, lo que corresponde al 2697 a. C.
3.  Por tanto, la fórmula es `(Año del calendario lunar) + 2697 años`.

-   [Baidu Baike sobre la «Cronología del Emperador Amarillo»](https://baike.baidu.com/item/%E9%BB%84%E5%B8%9D%E7%BA%AA%E5%B9%B4/3152927)
-   [Propuesta de la CPPCC: Propuesta para establecer la cronología de Xuanyuan (XY)](https://ihistory.ifeng.com/mip/43334638/news.shtml)

Discrepancias:

1.  El proceso de cálculo no está necesariamente aceptado de forma general. La era está muy lejos, los textos históricos pueden contener errores o falsificaciones y falta apoyo arqueológico, lo que dificulta unificarla.
2.  La «Orden para adoptar el calendario solar» del señor Sun Yat-sen también introdujo la cronología del Emperador Amarillo como sistema de referencia. La «Circular sobre el cambio de calendario y de era» estipula: «La República de China adopta el calendario solar, y el día 13 del mes 11 del año Xinhai, que es el año 4609 de la era del Emperador Amarillo, será el primer día del primer año de la República de China».
3.  El calendario del Emperador Amarillo más usado se basa en el calendario lunar, pero la propuesta de la CPPCC mencionada, para ser compatible con el calendario gregoriano, usa directamente `(Año del calendario gregoriano) + 2697`.

Enfoque actual:

1.  Creo que, igual que los troncos celestiales y las ramas terrestres, el calendario del Emperador Amarillo es sobre todo un homenaje a la cultura tradicional.
2.  Como el calendario gregoriano está muy extendido, cambiar la era tendría un coste. Por tanto, el papel de la cronología del Emperador Amarillo no es el uso práctico, sino el homenaje.
3.  En consecuencia, debería aplicarse de forma coherente, tomando el calendario lunar tradicional chino como base de la cronología del Emperador Amarillo. La implementación actual de [`x ccal`](/es/mod/ccal.md) **calcula la cronología del Emperador Amarillo a partir del calendario lunar**.

Hemos adoptado el término más conciso `Año Xuanyuan xxxx`:

1.  `(El Emperador Amarillo) recibió el estado en Youxiong, residió en la colina de Xuanyuan y por eso la adoptó como nombre y también como título.`
2.  Consulta [Wikipedia](https://zh.wikipedia.org/wiki/%E9%BB%84%E5%B8%9D) como referencia.
3.  La leyenda dice que nació el tercer día del tercer mes lunar; un dicho popular es: «El segundo día del segundo mes, el dragón levanta la cabeza; el tercer día del tercer mes, nace Xuanyuan».

## Calendario budista

1.  El año del Nirvana del Buda (Shakyamuni) es el primer año del calendario budista: 543 a. C.
2.  Hay discrepancias sobre si se usa el año del calendario gregoriano o el del calendario lunar. Ten en cuenta que las zonas horarias de distintos países pueden llevar a que el día de la luna llena varíe.
3.  La fecha concreta del Nirvana del Buda (Vesak) varía entre las distintas tradiciones budistas. Por ejemplo, las regiones del budismo theravada (como Thailandia, Sri Lanka y partes de Yunnan en China) suelen fijarla el día quince del cuarto mes lunar (el día de la luna llena del cuarto mes), mientras que Japón la señala el 8 de abril del calendario gregoriano.

Como [`x ccal`](/es/mod/ccal.md) está pensado principalmente para usuarios chinos, su implementación usa el año del Nirvana del Buda (543 a. C.) como primer año del calendario budista. Respecto a la fecha concreta del Nirvana del Buda (Vesak), la fecha difiere según la tradición; por ejemplo, las regiones del budismo theravada suelen fijarla el día quince del cuarto mes lunar.

**Primera Conferencia Budista:**

-   [Sitio web de la conferencia](https://wfbhq.org/general-conference-detail.php?id=015000018)
-   [Comunicado de la conferencia](https://wfbhq.org/uploads/conferences/015000018/01505/Resolution-1st.pdf)
-   [Actas de la conferencia](https://wfbhq.org//uploads/conferences/015000018/01507/Record-of-Proceedings-1st.pdf)

> Cita: La Conferencia también prometió a los gobiernos de los países donde se encuentran comunidades budistas reconocer el primer día de luna llena de mayo como Día del Buda o día de Vesak.

Esta cita hace referencia a una resolución de la Primera Conferencia de la World Fellowship of Buddhists sobre la fecha del día de Vesak, y propone que el primer día de luna llena de mayo en el calendario gregoriano se reconozca como día de Vesak; ese es el día del Nirvana, es decir, el primer día del primer año del calendario budista.

**Artículo de divulgación al que se refiere este texto:**

[¿Con qué calendario se celebra el cumpleaños del Buda?](https://www.163.com/dy/article/F6AG8O7L05239F82.html)
