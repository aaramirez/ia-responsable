---
titulo: "Derechos de autor y datos de entrenamiento"
curso: "IA responsable"
posicion: "Capítulo 04 de 8"
url: https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Derechos de autor y datos de entrenamiento

*Un modelo aprende de millones de textos, imágenes y programas que alguien escribió, dibujó o fotografió. Este capítulo explica de dónde salen esos datos, qué dicen las leyes y los tribunales a noviembre de 2026, de quién es lo que la IA genera y qué cuidados toma una organización que la usa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html.

En los capítulos anteriores, el filtro de hojas de vida se miró por dentro: a quién trata peor y cómo explicarle a Camila su puntaje de 55. Este capítulo y el siguiente miran **lo que entra**. Aquí, las obras. Cuando Inés, la oficial de cumplimiento, revisó el expediente del filtro, encontró tres preguntas de derechos que nadie se había hecho. ¿Con qué datos entrenó el proveedor su modelo y su analizador? ¿De quién es el aviso de empleo que el equipo de Patricia escribió con un asistente de IA, si el filtro compara cada hoja de vida con ese aviso para calcular la «coincidencia»? ¿Y la imagen de la campaña de contratación, generada con IA y publicada en redes? En el capítulo 5 vienen los datos personales.

Antes de empezar, una advertencia que vale para todo el capítulo: **esto no es asesoría legal**. Explica cómo funcionan las reglas y en qué están los casos más conocidos a noviembre de 2026. Las leyes cambian de un país a otro y los tribunales siguen decidiendo; una decisión concreta se consulta con un abogado de propiedad intelectual de tu país.

## Con qué se entrenan los modelos: rastreo de la web, licencias y conjuntos públicos

> **Imagínalo así.** Imagina a un estudiante que, para aprender a escribir, lee todos los libros de una biblioteca enorme, y también todos los periódicos, foros y recetarios que encuentra en la calle. No copia los libros en su cuaderno: aprende de ellos patrones de cómo se escribe. Pero para leerlos tuvo que fotocopiarlos todos, y a veces recuerda de memoria párrafos enteros. La pregunta legal no es si leer está bien, sino si esas fotocopias y esos recuerdos exactos necesitaban permiso de los autores.

Un **modelo de lenguaje grande** (*large language model*, LLM), el tipo de modelo detrás de los asistentes de IA, aprende a predecir la siguiente palabra a partir de un **corpus** (*corpus*, colección de textos) de billones de palabras. Los modelos de imagen aprenden de miles de millones de pares de imagen y descripción. Esos datos salen de cinco fuentes:

- **El rastreo de la web** (*web crawling*). Un programa llamado **rastreador** (*crawler*) visita páginas, las descarga y sigue sus enlaces. El ejemplo más conocido es **Common Crawl**, una organización sin fines de lucro que publica desde 2008 copias mensuales de miles de millones de páginas; su rastreador se llama CCBot. Muchas empresas de IA tienen además el suyo propio, como GPTBot o ClaudeBot.
- **Conjuntos públicos** (*public datasets*) que alguien ya armó y limpió: C4 y FineWeb (texto filtrado de Common Crawl), LAION-5B (enlaces a imágenes con su descripción) o colecciones de libros, artículos científicos y código. Algunos incluían obras copiadas sin permiso; el caso más citado es Books3, un conjunto de cerca de 190.000 libros tomados de sitios piratas.
- **Contenido con licencia** (*licensed content*): acuerdos pagados con agencias de noticias, bancos de imágenes, editoriales y foros. Desde 2023 se firmaron decenas de estos acuerdos.
- **Datos de los usuarios**: las conversaciones con un asistente, cuando sus condiciones lo permiten. El capítulo 5 vuelve sobre esto.
- **Datos sintéticos** (*synthetic data*): textos o imágenes generados por otro modelo para entrenar al nuevo.

*Diagrama: **Del rastreo al modelo, y los tres puntos donde aparece el derecho de autor.** Se lee de izquierda a derecha. A la izquierda, las cinco fuentes de datos, cada una con su color. En el centro, la línea de producción: descargar y copiar, limpiar y quitar duplicados, entrenar y obtener el modelo, y al final, lo que el modelo genera. Los tres círculos numerados marcan dónde se discute el derecho de autor: ① la copia que se hace para entrenar, ② lo que el modelo guarda de memoria dentro de sus parámetros y ③ la salida que se parece a una obra protegida. Los litigios de este capítulo atacan uno o varios de esos tres puntos.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-diagrama-1))

Lo importante de esa línea de producción es que **copiar es inevitable**. Para entrenar, el texto o la imagen tiene que estar en los discos de quien entrena. Y el **derecho de autor** (*copyright*) es, justamente, el derecho exclusivo del autor a decidir quién copia, distribuye o transforma su obra. Protege la expresión concreta (las palabras, los trazos, el código), no las ideas ni los datos sueltos. Dura toda la vida del autor y varias décadas más, y nace sola, sin registro, en cuanto la obra existe.

Casi todo lo que hay en la web tiene autor, aunque se pueda ver gratis: «público» no quiere decir «sin dueño».

### Práctica (en la terminal): Quién le cierra la puerta a los rastreadores de IA

Vas a leer el archivo `robots.txt` de un medio de comunicación, el lugar donde un sitio dice qué rastreadores pueden entrar. Solo lees un archivo público; no visitas nada más.

```
# Windows (PowerShell)
curl.exe -s https://www.bbc.co.uk/robots.txt | Select-String -Pattern "GPTBot|ClaudeBot|CCBot|Google-Extended" -Context 0,1
curl.exe -s https://es.wikipedia.org/robots.txt | Select-String -Pattern "GPTBot|ClaudeBot|CCBot|Google-Extended" -Context 0,1

# macOS y Linux
curl -s https://www.bbc.co.uk/robots.txt | grep -iE -A1 "gptbot|claudebot|ccbot|google-extended"
curl -s https://es.wikipedia.org/robots.txt | grep -iE -A1 "gptbot|claudebot|ccbot|google-extended"
```

1. Ejecuta la primera línea. Cada bloque dice `User-agent:` (el nombre del rastreador) y `Disallow: /` (no puede entrar a ninguna página).
2. Ejecuta la segunda, con la Wikipedia en español, y compara.
3. Cambia el dominio por el de un periódico de tu país y repite.

**Qué observar:** el medio británico les cierra la puerta a los rastreadores de varias empresas de IA, uno por uno, mientras la Wikipedia no menciona a ninguno (su contenido tiene una licencia libre que permite reutilizarlo citando la fuente). Fíjate en Google-Extended: no es un rastreador aparte, sino una señal para que Google no use el contenido en sus modelos sin dejar de mostrarlo en el buscador. El archivo cambia con el tiempo, y lo que veas puede variar.

## Uso justo, excepciones de minería de textos y exclusión voluntaria

Si copiar para entrenar necesita permiso, nadie podría entrenar un modelo general; si no lo necesita, los autores no reciben nada por el trabajo que hace valioso al modelo. Cada país resolvió este choque a su manera, casi siempre con reglas anteriores a la IA generativa.

**Estados Unidos: el uso justo.** La ley de ese país permite usar obras protegidas sin permiso cuando el uso es **uso justo** (*fair use*). No hay una lista cerrada: un juez decide caso por caso mirando cuatro factores: el propósito del uso (sobre todo si es **transformador**, es decir, si hace algo nuevo con la obra en lugar de reemplazarla), la naturaleza de la obra, cuánto se toma y, el más importante, el efecto sobre el mercado de la obra original. Las empresas de IA dicen que entrenar es transformador; los autores, que el modelo compite con ellos en su propio mercado.

**La Unión Europea: minería de textos con exclusión.** La Directiva 2019/790 creó dos **excepciones de minería de textos y datos** (*text and data mining*, TDM), el análisis automático de grandes cantidades de contenido. La del artículo 3 permite a universidades y centros de investigación minar todo lo que tengan acceso legal. La del artículo 4 permite a cualquiera, también con fines comerciales, minar contenido accesible legalmente, **salvo que el titular se haya reservado ese derecho** de forma adecuada; para contenido en línea, «por medios de lectura mecánica». Esa reserva es la **exclusión voluntaria** (*opt-out*): el autor no tiene que pedir permiso para estar fuera; tiene que avisar que no quiere estar dentro.

El Reglamento europeo de IA agregó una pieza en 2024: quien ofrece un **modelo de propósito general** (*general-purpose AI model*) debe tener una política para respetar esas reservas y publicar un **resumen suficientemente detallado del contenido de entrenamiento**, con una plantilla de la Comisión. A noviembre de 2026, según la [página de la Comisión](https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers), esas obligaciones se aplican desde el 2 de agosto de 2025, la Comisión puede hacerlas cumplir con multas desde el 2 de agosto de 2026 y los modelos lanzados antes de agosto de 2025 tienen hasta el 2 de agosto de 2027. El capítulo 6 explica el Reglamento completo.

**Otros países.** Japón tiene desde 2018 una de las excepciones más amplias (su artículo 30-4) para usos que no buscan disfrutar la obra, como el análisis por máquinas. El Reino Unido solo admite la minería sin fines comerciales y a fines de 2024 abrió una consulta pública para cambiarla. En América Latina, las leyes de derecho de autor tienen listas cerradas de excepciones pensadas antes de la IA, y la discusión está en los proyectos de ley: el de Brasil ([PL 2338/2023](https://www.camara.leg.br/propostas-legislativas/2487262)), aprobado por el Senado en diciembre de 2024 y que a noviembre de 2026 espera el informe de su relator en una comisión especial de la Cámara de Diputados, da a los titulares derecho a una remuneración cuando sus obras se usan para entrenar sistemas comerciales.

*Diagrama: **Cuatro respuestas a la misma pregunta: ¿se puede copiar para entrenar?** Cada fila es una región; las columnas dicen cuál es la regla, quién decide y qué puede hacer el autor. Estados Unidos decide caso por caso en los tribunales con los cuatro factores del uso justo. La Unión Europea permite minar salvo exclusión del autor y pide transparencia a los modelos de propósito general. Japón tiene una excepción amplia con límites. América Latina, en general, no tiene excepción específica y discute proyectos de ley. La barra de la derecha va de «más permiso para entrenar» a «más control del autor».* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-diagrama-2))

### Cómo se excluye un autor, en la práctica

La exclusión voluntaria necesita tecnología, y la que hay es imperfecta:

- **`robots.txt`**: el archivo de la práctica anterior, un convenio de 1994 pensado para buscadores. Funciona por nombre de rastreador, así que hay que conocer y listar a cada uno, y respetarlo es voluntario.
- **Etiquetas y protocolos nuevos**: el protocolo TDMRep, de un grupo comunitario del W3C, permite declarar la reserva en la cabecera de la página o en un archivo del sitio. Desde 2025, el grupo de trabajo **AIPREF** del IETF (*Internet Engineering Task Force*, el organismo que escribe los estándares de Internet) prepara un vocabulario común para decir «sí a buscar, no a entrenar».
- **Bloqueo en la red**: algunos proveedores de infraestructura ofrecen bloquear los rastreadores de IA por defecto o cobrarles por cada visita.

Las tres tienen el mismo límite: **solo miran hacia adelante**. Lo que ya se copió en un conjunto público o se usó para entrenar un modelo no se borra por cambiar `robots.txt` hoy.

> **Laboratorio interactivo: Escribe el robots.txt de un periódico**
>
> Eres responsable del sitio de un periódico ficticio. Marca qué rastreadores dejas entrar y mira el archivo que resulta, qué deja de llegar a cada destino (buscador, entrenamiento de modelos, respuestas en vivo de un asistente) y qué no cambia aunque cierres todo.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-lab-2

## Los litigios abiertos entre autores, medios y empresas de IA

Desde 2023, autores, artistas, medios, discográficas y estudios de cine demandaron a las empresas de IA en varios países; los seguimientos públicos cuentan más de un centenar de casos solo por derecho de autor. Sus argumentos se ordenan con los tres puntos de la figura 1: la **entrada** (copiar para entrenar), el **modelo** (lo que guarda de memoria) y la **salida** (lo que genera).

*Diagrama: **Qué ataca cada demanda.** Tres columnas, una por punto: entrada, modelo y salida. Cada tarjeta es un caso conocido, puesta en la columna de su argumento principal, con el país y el estado a noviembre de 2026. El color de la tarjeta dice cómo va: a favor del titular de los derechos, a favor de la empresa de IA, con acuerdo o todavía sin decisión. Una misma demanda puede tener argumentos en más de una columna; aquí está en la de su argumento central.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-diagrama-3))

El estado de los casos más citados, a noviembre de 2026 (todos siguen moviéndose; revisa una fuente actual antes de citarlos):

| Caso | Dónde | Qué se discute | Estado a noviembre de 2026 |
|---|---|---|---|
| Thomson Reuters contra Ross Intelligence | Estados Unidos | Usar resúmenes jurídicos de una base de datos para entrenar un buscador legal rival | En febrero de 2025, un juez dijo que no era uso justo; en 2026, el tribunal de apelaciones del Tercer Circuito lo confirmó. Ross pidió una nueva audiencia y anunció que irá a la Corte Suprema |
| Bartz contra Anthropic | Estados Unidos | Libros usados para entrenar, algunos bajados de sitios piratas | En junio de 2025, el juez dijo que entrenar con libros comprados era uso justo, pero no guardar copias piratas. Acuerdo de US$ 1.500 millones, unos US$ 3.000 por obra, con aprobación final en julio de 2026 |
| Kadrey contra Meta | Estados Unidos | Libros de sitios piratas en el entrenamiento | En junio de 2025, el juez falló a favor de Meta porque los autores no probaron el daño al mercado, y advirtió que otros demandantes podrían ganar. Quedan reclamos en curso |
| The New York Times contra OpenAI y Microsoft | Estados Unidos | Millones de artículos en el entrenamiento y respuestas que los reproducen | Sin sentencia: en noviembre de 2026 se discuten las peticiones de las dos partes para que el juez decida sin juicio |
| GEMA contra OpenAI | Alemania | Letras de canciones que el modelo repite de memoria | En noviembre de 2025, un tribunal de Múnich dijo que guardarlas en el modelo y repetirlas es reproducción. OpenAI apeló |
| Getty Images contra Stability AI | Reino Unido | Fotos usadas para entrenar un generador de imágenes y su marca de agua en las salidas | En noviembre de 2025, el tribunal dijo que el modelo no es una «copia infractora» porque no guarda las fotos, y halló un uso indebido limitado de la marca. Getty obtuvo permiso para apelar |
| Disney y Universal contra Midjourney | Estados Unidos | Imágenes generadas con personajes de sus películas | Presentada en junio de 2025; sigue en curso |

> **Un caso real.** **Cómo se consiguen los datos importa tanto como para qué se usan.** En el caso Bartz, el juez separó dos cosas que parecen una sola. Entrenar un modelo con libros comprados y escaneados le pareció un uso «enormemente transformador», protegido por el uso justo. Pero descargar cientos de miles de libros de bibliotecas piratas y guardarlos en una biblioteca interna no lo era, aunque después se usaran para entrenar. Esa segunda parte iba a juicio, con una indemnización mínima por cada obra, y la empresa prefirió el acuerdo más grande de la historia del derecho de autor en Estados Unidos. Como es un acuerdo y no una sentencia, no obliga a otros jueces. La lección para cualquier organización: el origen de cada dato tiene que poder demostrarse.

Tres ideas se repiten en las decisiones de 2025 y 2026. La primera: en Estados Unidos, entrenar puede ser uso justo, pero depende de cómo se obtuvieron las obras y de si el modelo compite con ellas; el caso Ross perdió porque su producto reemplazaba al original en el mismo mercado. La segunda: la **memorización** (*memorization*), que el modelo repita una obra casi palabra por palabra, debilita la defensa de las empresas; fue la clave en Múnich y el capítulo 5 la mira desde la privacidad. La tercera: los jueces de distintos países no coinciden.

## ¿De quién es lo que genera la IA?

La otra mitad del problema mira hacia afuera: si el equipo de Patricia le pide a un asistente el texto del aviso de empleo o la imagen de la campaña de contratación, ¿de quién es el resultado?

> **Imagínalo así.** Piensa en una cámara de fotos. La cámara hace casi todo el trabajo técnico, pero la foto es del fotógrafo porque él eligió qué encuadrar, cuándo disparar y con qué luz. Ahora imagina que solo le dices a alguien «tráeme una foto de un atardecer en la playa» y te la trae. Tú pediste la foto, pero no la hiciste. Con la IA pasa algo parecido: lo que importa es cuánto de la forma final decidiste tú.

En casi todos los países, el derecho de autor exige un **autor humano**. En Estados Unidos, la Oficina de Derechos de Autor (*U.S. Copyright Office*) lo dejó escrito en la segunda parte de su informe sobre IA, de enero de 2025: escribir una instrucción (*prompt*) no basta para ser autor de lo que el modelo genera, porque el modelo decide la forma; sí se protegen los aportes humanos perceptibles en la obra final, como un texto propio, la selección y el orden de varios resultados o las modificaciones hechas a mano. El caso del cómic *Zarya of the Dawn* (2023) lo mostró en pequeño: se registró el texto y el orden de las páginas, no las imágenes generadas.

Los tribunales de ese país confirmaron la regla en *Thaler contra Perlmutter*: una persona pidió registrar una imagen hecha por su sistema de IA, poniendo al sistema como único autor. El tribunal de apelaciones dijo que no en 2025, y el 2 de marzo de 2026 la Corte Suprema se negó a revisar el caso. La pregunta que sigue abierta es la del medio: cuánto aporte humano basta.

Otros países van por caminos parecidos con matices. En noviembre de 2023, un tribunal de internet de Pekín reconoció derechos sobre una imagen generada porque el usuario la había ajustado con muchas instrucciones y parámetros.

Dos consecuencias prácticas para una organización:

- **Lo generado sin aporte humano puede no tener dueño.** Un competidor podría copiar el aviso o la imagen sin infringir nada. Para un aviso de empleo da igual; para el logotipo de una marca, no.
- **Las condiciones del proveedor no crean derechos.** Muchos proveedores dicen en su contrato que el resultado «es tuyo». Eso significa que ellos no lo reclaman, no que la ley lo proteja ni que no infrinja derechos de un tercero.

## Riesgos al usar IA en una organización: licencias, código y marcas

Una organización que usa IA no entrena modelos, pero sí publica lo que generan. Los riesgos están en la salida:

- **Parecido con una obra protegida.** Un modelo puede generar un texto, una canción o una imagen muy parecidos a una obra que vio muchas veces, sobre todo si se le pide «al estilo de» un autor concreto o se nombra a un personaje. El estilo en sí no está protegido, pero una copia sustancial sí.
- **Código con licencia.** Los asistentes de programación sugieren código aprendido de repositorios públicos. Si una sugerencia reproduce un fragmento con una **licencia de software libre recíproca** (*copyleft*), como la GPL, que obliga a publicar con la misma licencia el programa que la incluye, el producto de la empresa podría quedar obligado. Varios asistentes ofrecen un filtro que bloquea o señala las sugerencias que coinciden con código público.
- **Marcas y personas.** Una imagen generada puede incluir el logotipo de otra empresa o una marca de agua (como en el caso Getty), y una voz o una cara generadas pueden parecerse a las de una persona real, que tiene derecho sobre su imagen y su voz.
- **Material ajeno en la instrucción.** Si alguien pega en el asistente un informe de un cliente o un libro completo para «resumirlo», el problema empieza antes de la salida: esa copia también necesita permiso, y puede romper un contrato de confidencialidad.

Algunos proveedores grandes ofrecen a sus clientes empresariales una **indemnización** (*indemnification*): se comprometen a defenderlos si un tercero los demanda por derechos de autor sobre lo generado. Tienen condiciones (usar los filtros del proveedor, no buscar la infracción a propósito) y suelen no cubrir las versiones gratuitas. Leer esas condiciones es parte de elegir proveedor, como verás en el capítulo 7.

> **Laboratorio interactivo: Caso por caso: ¿riesgo bajo, medio o alto?**
>
> Diez usos de contenido generado con IA en la empresa ficticia. Elige el nivel de riesgo de cada uno y pulsa «Comparar». Cada tarjeta muestra el criterio del capítulo y los factores que pesan: quién lo verá, cuánto se parece a algo existente, cuánto aportó una persona y qué cubre el contrato. Mira qué factor explica la mayoría de tus diferencias.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-lab-1

## Buenas prácticas: fuentes con licencia, registro y revisión

Cinco hábitos bajan mucho el riesgo, y casi todos son de registro y de proceso:

1. **Fuentes con licencia o propias.** Para entrenar o ajustar un modelo, usar datos propios, de dominio público o con licencias abiertas que lo permitan (como CC0 o CC BY, de la familia **Creative Commons**). Hoy existen conjuntos grandes armados solo con texto de licencia abierta, como Common Pile, de 8 TB.
2. **Registro de procedencia** (*data provenance*). Una ficha por conjunto de datos: de dónde vino, con qué licencia, en qué fecha, qué se quitó. La **hoja de datos** del capítulo 3 es el formato natural para guardarlo.
3. **Registro del aporte humano.** Para lo que se quiere proteger, guardar las versiones, las instrucciones y las modificaciones hechas a mano. Si algún día hay que demostrar autoría, es la prueba.
4. **Revisión antes de publicar.** Todo lo que sale al público pasa por una persona que mira marcas, personajes, rostros y parecidos; para imágenes, una búsqueda inversa de imágenes; para código, una herramienta de **análisis de composición de software** (*software composition analysis*), que detecta fragmentos y licencias de terceros.
5. **Contratos que respondan.** Pedir al proveedor el resumen de sus datos de entrenamiento, saber si indemniza y en qué condiciones, y anotarlo en el inventario de usos (capítulo 7).

### Práctica (en el navegador): Leer la licencia de un conjunto de entrenamiento

Vas a comparar dos conjuntos públicos de texto en Hugging Face, el sitio donde se publican modelos y datos. No hace falta cuenta; las páginas están en inglés.

1. Abre la [ficha de C4](https://huggingface.co/datasets/allenai/c4), un conjunto de texto limpiado a partir de Common Crawl. Busca a la derecha la licencia (*License*) y, en la ficha, la sección *License* o *Licensing Information*.
2. Lee qué dice sobre los términos de Common Crawl y anota el tamaño total.
3. Abre la [página de Common Pile](https://huggingface.co/common-pile) y lee cómo describe el origen de sus textos.
4. Responde: ¿la licencia de C4 te da permiso sobre cada página que contiene, o solo sobre la colección?

**Qué observar:** C4 se publica con una licencia ODC-BY sobre la colección, pero advierte que el contenido sigue los términos de Common Crawl: la licencia de un conjunto no limpia los derechos de cada página que trae dentro. Common Pile, en cambio, solo reúne texto de dominio público o con licencia abierta, y por eso es mucho más pequeño que un rastreo de la web. Esa diferencia de tamaño es el precio de saber de dónde viene cada dato.

*Diagrama: **El camino de una pieza generada antes de publicarse.** Los participantes están arriba y el tiempo corre hacia abajo. ① Una persona del equipo de Patricia pide al asistente aprobado la imagen de la campaña; ② el asistente la genera; ③ la persona la ajusta a mano y guarda las versiones; ④ la revisora busca marcas, rostros y parecidos con una búsqueda inversa; ⑤ si encuentra algo, la pieza vuelve al paso 3; ⑥ si no, se aprueba y ⑦ el registro guarda la herramienta, las instrucciones, el aporte humano y quién aprobó. A la derecha, las fases: generar, ajustar, revisar y registrar.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html#04-diagrama-4))

En el caso del curso, Inés convirtió esto en la pieza que el capítulo aporta a la evaluación de impacto del capítulo 8: un **registro de fuentes y licencias** del filtro, una fila por cada dato u obra que entra o sale, con su origen, su licencia y su estado. Tres filas quedaron abiertas, cada una con un pedido. Al proveedor: el resumen de los datos con que entrenó el modelo y el analizador, y si su contrato indemniza a la empresa. A Patricia: que el aviso de empleo y la imagen de la campaña pasen por el camino de la figura 4 antes de la convocatoria de enero, con el aporte humano registrado. Y otra vez al proveedor: la ficha de procedencia de las 2.000 evaluaciones de reclutadores de otras empresas con que entrenó el modelo. Esa última pregunta abre el capítulo siguiente, porque esas decisiones no son obras: son hojas de vida de personas reales, llenas de datos personales.

## La idea clave

Un modelo es tan legítimo como los datos con que se hizo. Las leyes todavía no dan una respuesta única: Estados Unidos decide caso por caso con el uso justo, Europa permite minar salvo exclusión y exige transparencia, y América Latina discute sus proyectos. Mientras tanto, lo que una organización controla es saber de dónde viene cada dato y cada obra: fuentes con licencia, registro de procedencia, aporte humano documentado y revisión antes de publicar.

## Pruébate

### Pruébate

- **¿Por qué entrenar un modelo implica copiar, aunque el modelo no guarde las obras tal cual?**
  Respuesta: Porque para entrenar, el texto o la imagen tiene que descargarse y guardarse en los discos de quien entrena; esa copia es la que el derecho de autor regula, además de lo que el modelo pueda memorizar o generar.
- **¿Qué diferencia hay entre el uso justo de Estados Unidos y la excepción de minería de textos del artículo 4 de la directiva europea?**
  Respuesta: El uso justo lo decide un juez caso por caso con cuatro factores; la excepción europea permite minar contenido de acceso legal salvo que el titular se haya reservado el derecho de forma legible por máquinas.
- **Un periódico agrega hoy a su `robots.txt` una línea que bloquea a un rastreador de IA. ¿Qué cambia y qué no?**
  Respuesta: Ese rastreador, si respeta el archivo, deja de descargar páginas desde hoy; lo que ya se copió o se usó para entrenar no se borra, y los rastreadores que no se nombran o no respetan el archivo siguen entrando.
- **¿Por qué en el caso Bartz importó de dónde salieron los libros?**
  Respuesta: Porque el juez consideró uso justo entrenar con libros comprados y escaneados, pero no descargar y guardar copias de sitios piratas; esa parte iba a juicio y llevó al acuerdo.
- **Una persona escribe una instrucción y publica sin cambios la imagen que generó el modelo. Según la Oficina de Derechos de Autor de Estados Unidos, ¿quién es el autor?**
  Respuesta: Nadie: la instrucción sola no basta, porque la forma la decidió el modelo. Solo se protegerían aportes humanos perceptibles, como modificaciones, selección u orden.
- **¿Qué cubre, en general, la indemnización que ofrecen algunos proveedores y qué no?**
  Respuesta: La defensa del cliente empresarial si un tercero lo demanda por derechos de autor sobre lo generado, con condiciones como usar los filtros del proveedor; no suele cubrir las versiones gratuitas ni el uso que busca infringir a propósito.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasó en el caso de Google Books (*Authors Guild contra Google*) y por qué las empresas de IA lo citan tanto?
   Pista: busca «Authors Guild v. Google 2015 fair use».
2. ¿Qué son las licencias Creative Commons y en qué se diferencian CC BY, CC BY-NC y CC0?
3. ¿Qué es el Convenio de Berna y por qué, gracias a él, el derecho de autor nace sin registro en casi todos los países?
   Pista: busca «Convenio de Berna OMPI».
4. ¿Qué es el dominio público y cuántos años después de la muerte del autor entra una obra en él en tu país?
   Pista: busca la ley de derecho de autor de tu país y el «plazo de protección».
5. ¿Qué es la doctrina de la «idea y la expresión» y por qué un estilo artístico no se puede proteger?

## Para saber más

### Para saber más

- [Copyright and Artificial Intelligence](https://www.copyright.gov/ai/) · los informes de la Oficina de Derechos de Autor de Estados Unidos, en inglés
- [Directiva (UE) 2019/790 sobre derechos de autor en el mercado único digital](https://eur-lex.europa.eu/eli/dir/2019/790/oj) · artículos 3 y 4 sobre minería de textos
- [Obligaciones de los proveedores de modelos de propósito general](https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers) · Comisión Europea, en inglés
- [Grupo de trabajo AIPREF del IETF](https://datatracker.ietf.org/wg/aipref/about/) · el estándar en preparación para expresar preferencias sobre el uso por IA, en inglés
