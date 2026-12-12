---
titulo: "Transparencia y explicabilidad"
curso: "IA responsable"
posicion: "Capítulo 03 de 8"
url: https://aaramirez.github.io/ia-responsable/03-transparencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transparencia y explicabilidad

*Camila preguntó dos cosas: por qué la rechazaron y si alguien leyó su hoja de vida. Este capítulo arma las dos respuestas: avisar cuándo hay IA, explicar una decisión de forma que la persona la entienda, documentar el modelo en una tarjeta y dar un camino real para pedir que lo revise una persona.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/03-transparencia.html.

El capítulo 2 midió el sesgo del filtro desde afuera, comparando tasas por grupo. Pero la pregunta de Camila era otra, y más personal: «¿Por qué me rechazaron? ¿Alguien leyó mi hoja de vida?». Patricia no pudo contestarla porque el proveedor no explica cómo pesa cada variable. Un sistema que decide sobre personas y no puede decir por qué es como un juez que dicta sentencia sin fundamentos.

Este capítulo trata dos ideas que se confunden a menudo. La **transparencia** (*transparency*) es decir que hay IA, qué hace y con qué datos. La **explicabilidad** (*explainability*) es poder decir por qué el sistema produjo un resultado concreto. La primera es un aviso; la segunda, una respuesta. Las dos se necesitan.

## Transparencia: avisar que hay IA y etiquetar el contenido generado

> **Imagínalo así.** **Piensa en la etiqueta de un alimento.** No te dice cómo se cocinó, pero te dice qué tiene adentro, si trae algo a lo que eres alérgico y quién lo fabricó. Con esa información decides si lo comes. La transparencia de un sistema de IA cumple la misma función: no explica cada cálculo, pero te dice que hay un sistema, qué decide y a quién reclamar.

Hay tres situaciones donde se espera un aviso:

- **Cuando la IA decide o ayuda a decidir sobre ti.** Camila nunca supo que un sistema puntuaba su hoja de vida. En la ciudad de Nueva York, la [Ley Local 144](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) (capítulo 1) obliga a avisar a los candidatos al menos diez días hábiles antes de usar una herramienta automatizada de contratación. El reglamento europeo de protección de datos exige informar de la existencia de decisiones automatizadas y dar «información significativa sobre la lógica aplicada».
- **Cuando conversas con una IA.** Un asistente virtual debe decir que no es una persona. El [Reglamento europeo de IA](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) lo exige desde el 2 de agosto de 2026 en su artículo 50, salvo que sea evidente (situación a noviembre de 2026).
- **Cuando el contenido fue generado.** Las imágenes, audios, videos y textos sintéticos deben poder reconocerse como tales. El mismo artículo 50 pide a los proveedores marcarlos de forma legible por máquina, y a quien publica un **ultrafalso** (*deepfake*), decir que lo es. El capítulo 6 explica el calendario completo de esa ley.

Avisar parece trivial y no lo es. Un aviso enterrado en el párrafo 14 de una política de privacidad cumple la letra y no sirve a nadie. El aviso útil llega en el momento de la decisión, con palabras simples, y dice qué hace el sistema, qué datos usa y cómo pedir una revisión.

> **En la práctica.** **El aviso que Patricia escribió para la convocatoria de enero.** Va en el formulario de postulación, antes del botón «Enviar», y cabe en cinco líneas: «Usamos un sistema automatizado que ordena las postulaciones según tu experiencia, el resultado de la prueba escrita, tus estudios, la coincidencia con el aviso y los meses sin empleo de los últimos cinco años. No usa tu sexo ni tu edad. Ninguna postulación se rechaza sin que una persona de Gestión Humana la revise. Puedes pedir una explicación de tu resultado y una revisión escribiendo a seleccion@ejemplo.com. Más información en nuestra política de datos».

## Explicabilidad global y de una decisión

Explicar un modelo puede querer decir dos cosas distintas. La **explicación global** (*global explanation*) describe cómo decide el modelo en general: qué variables pesan más y en qué dirección. La **explicación local** (*local explanation*) describe por qué el modelo dio este resultado a esta persona.

> **Imagínalo así.** **La receta y el pastel que se hundió.** La receta dice cómo se hace un pastel en general: tanta harina, tantos huevos, tantos minutos de horno. Pero si tu pastel se hundió, la receta no te dice por qué; necesitas saber qué pasó con el tuyo: abriste el horno antes de tiempo. La explicación global es la receta; la local, el diagnóstico de tu pastel.

Algunos modelos se explican solos. Un modelo lineal, que suma cada variable multiplicada por un peso, o un árbol de decisión corto se pueden leer directamente: son modelos **interpretables** (*interpretable*). Otros, como una red neuronal o un conjunto de cientos de árboles, son una **caja negra** (*black box*): funcionan, pero nadie puede seguir el cálculo con la vista. Para esos se usan métodos que miran el modelo desde afuera:

- **Importancia de variables** (*feature importance*): cuánto empeora el modelo si se desordena una variable. Es una explicación global.
- **Valores SHAP** (*SHapley Additive exPlanations*): reparten el resultado de una persona entre sus variables, como se reparte una cuenta entre quienes comieron. Cada variable recibe su **aporte** (*contribution*), positivo o negativo, frente al promedio. Es la explicación local más usada; cómo se calcula a fondo está en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).
- **LIME** (*Local Interpretable Model-agnostic Explanations*): ajusta un modelo simple solo alrededor del caso que se quiere explicar.
- **Explicaciones contrafactuales** (*counterfactual explanations*): dicen qué tendría que cambiar para que el resultado fuera otro. «Si X hubiera sido Y, habrías pasado».
- **Modelo sustituto** (*surrogate model*): un modelo simple entrenado para imitar al complejo. Si lo imita bien, su explicación sirve para entender al otro.

Rodrigo no tenía acceso al modelo del proveedor, pero sí a los 1.000 puntajes que el filtro calculó. Con ellos entrenó un modelo sustituto lineal y descubrió que imitaba al filtro casi a la perfección: el puntaje sube 0,55 por cada punto de la prueba, 2,6 por cada año de experiencia, 2 por cada nivel de estudios, 0,3 por cada punto de coincidencia con el aviso, y **baja 0,9 por cada mes sin empleo**.

### Práctica (en la terminal): Abre la caja negra con un modelo sustituto

Vas a hacer lo que hizo Rodrigo: estimar los pesos del filtro solo con sus entradas y salidas, y repartir el puntaje de Camila entre sus variables. Necesitas Python 3 y el archivo `candidatos.csv` que genera la primera práctica del capítulo 2 (si no lo tienes, corre esa práctica primero). Guarda este código como `explica.py` en la misma carpeta:

```
import csv

VARIABLES = ["prueba", "experiencia", "estudios", "coincidencia", "meses_sin_empleo"]
filas = list(csv.DictReader(open("candidatos.csv", encoding="utf-8")))
X = [[1.0] + [float(f[v]) for v in VARIABLES] for f in filas]
y = [float(f["puntaje"]) for f in filas]

# Mínimos cuadrados: resolver (X'X) b = X'y con eliminación de Gauss
n = len(X[0])
A = [[sum(x[i] * x[j] for x in X) for j in range(n)] + [sum(x[i] * yy for x, yy in zip(X, y))] for i in range(n)]
for c in range(n):
    p = max(range(c, n), key=lambda r: abs(A[r][c]))
    A[c], A[p] = A[p], A[c]
    for r in range(n):
        if r != c:
            k = A[r][c] / A[c][c]
            A[r] = [a - k * b for a, b in zip(A[r], A[c])]
b = [A[i][n] / A[i][i] for i in range(n)]

pred = [sum(bi * xi for bi, xi in zip(b, x)) for x in X]
media_y = sum(y) / len(y)
r2 = 1 - sum((a - p) ** 2 for a, p in zip(y, pred)) / sum((a - media_y) ** 2 for a in y)
print("Pesos estimados del filtro (modelo sustituto lineal):")
for v, bi in zip(VARIABLES, b[1:]):
    print(f"  {v:17s} {bi:+.2f} puntos por unidad")
print(f"  R2 = {r2:.3f}  (1 = el sustituto imita al filtro a la perfeccion)")

medias = {v: sum(float(f[v]) for f in filas) / len(filas) for v in VARIABLES}
camila = next(f for f in filas if f["id"] == "C-0735")
print(f"\nCamila (C-0735): puntaje {camila['puntaje']}; promedio de todos: {media_y:.1f}")
for v, bi in zip(VARIABLES, b[1:]):
    aporte = bi * (float(camila[v]) - medias[v])
    print(f"  {v:17s} valor {camila[v]:>5s}  promedio {medias[v]:6.1f}  aporte {aporte:+6.1f}")
```

Ejecútalo:

```
# Windows
python explica.py

# macOS y Linux
python3 explica.py
```

1. Anota los cinco pesos y el valor de R2.
2. Mira los aportes de Camila: ¿cuál la sube más y cuál la baja más?
3. Cambia `"C-0735"` por `"C-0001"` y compara: tiene el mismo puntaje, 55, por razones muy distintas.

**Qué observar:** el sustituto recupera pesos muy cercanos a 0,55; 2,6; 2; 0,3 y −0,9, con un R2 de casi 1: el filtro se comporta como una suma de pesos, aunque el proveedor no lo diga. El puntaje de Camila queda cerca del promedio (55,6) porque su prueba le suma unos 10 puntos y sus 19 meses sin empleo le quitan unos 13,5. Para un modelo lineal, estos aportes frente al promedio son exactamente sus valores SHAP. Con un modelo más complejo, el sustituto imitaría peor y habría que usar SHAP o LIME directamente.

*Diagrama: **La receta y el pastel: explicación global y local del filtro.** A la izquierda, la explicación global: cuánto mueve el puntaje cada variable en el conjunto de los 1.000 candidatos; la prueba escrita y los meses sin empleo son las que más pesan. A la derecha, la explicación local de Camila, en forma de cascada: parte del puntaje promedio (55,5), cada barra suma o resta el aporte de una variable y la última llega a su puntaje, 55, a cinco puntos del umbral de 60. La barra roja de los meses sin empleo es la que la deja afuera.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-diagrama-1))

## Explicaciones que sirven a la persona afectada

Ahora Patricia tiene una explicación técnica: «φ(prueba) = +10,4; φ(meses sin empleo) = −13,6; valor base 55,5; puntaje 55; umbral 60». Es exacta y no le sirve a Camila para nada. Una explicación es buena si la persona que la recibe la entiende y puede hacer algo con ella.

Las investigaciones sobre cómo explican las personas, como las del investigador Tim Miller, coinciden en cuatro rasgos de una buena explicación para alguien afectado:

- **Contrastiva**: responde «¿por qué yo no, si otros sí?», no «¿cómo funciona todo?».
- **Selectiva**: da dos o tres razones, las que más pesaron, no la lista completa.
- **Accionable**: dice qué podría cambiar el resultado, si algo puede cambiarlo.
- **Honesta**: no esconde la razón incómoda ni la disfraza.

La explicación contrafactual cumple casi todo eso en una frase. Para Camila, el laboratorio calcula los cambios mínimos: con 9 puntos más en la prueba, o con dos años más de experiencia, o con 13 meses sin empleo en lugar de 19, habría llegado a 60. Ahí aparece algo que ninguna tabla de métricas mostraba con tanta claridad: el cambio que la habría hecho pasar es **haber cuidado a su hijo seis meses menos**. Nadie puede cambiar su pasado. Una explicación honesta no solo informa a la persona; también deja a la vista la variable sustituta del capítulo 2. Por eso explicar es también una forma de auditar.

> **Laboratorio interactivo: Explica una decisión del filtro a la persona rechazada**
>
> Elige una candidata o candidato con puntaje 55 y compara las dos explicaciones: la técnica, con sus aportes, y la que se le podría enviar. Mueve los controles para probar «¿y si…?» y mira cuánto cambia el puntaje. Fíjate en qué cambios son posibles para la persona y cuáles no.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-lab-1

> **Un caso real.** **Un puntaje que decide también es una decisión automatizada.** En diciembre de 2023, el Tribunal de Justicia de la Unión Europea resolvió el caso SCHUFA: una empresa calculaba un puntaje de solvencia y los bancos lo usaban para aprobar o negar créditos. La empresa decía que ella no decidía nada, solo daba un número. El tribunal respondió que, si ese número juega un papel determinante en la decisión, calcularlo ya es una decisión automatizada con todas sus protecciones. En febrero de 2025, en otro caso de puntaje de crédito, el mismo tribunal precisó que la persona tiene derecho a que le expliquen «el procedimiento y los principios realmente aplicados», de forma que entienda qué datos se usaron y cómo; el secreto comercial no anula ese derecho, aunque puede llevar a que una autoridad o un juez revise la información protegida. Con un puntaje y un umbral de 60, el filtro está exactamente en ese lugar.

## Tarjetas de modelo y hojas de datos

Si cada usuario de un modelo tuviera que hacer su propio modelo sustituto para entenderlo, la transparencia sería un privilegio de quien sabe programar. La solución es que quien construye el modelo lo documente de forma estándar, como los fabricantes de medicamentos documentan sus productos en el prospecto.

En 2019, un grupo de investigadores de Google propuso las **tarjetas de modelo** (*model cards*): un documento corto que acompaña a cada modelo y responde siempre las mismas preguntas. Para qué sirve y para qué no; con qué datos se entrenó y se evaluó; qué métricas tiene, **separadas por grupo**; qué limitaciones y riesgos se conocen. Un año antes, otro grupo había propuesto las **hojas de datos para conjuntos de datos** (*datasheets for datasets*), el equivalente para los datos: por qué se crearon, qué contienen, cómo se recogieron, con qué permiso, qué se limpió, para qué no deberían usarse y quién los mantiene.

*Diagrama: **Dos documentos que viajan con el modelo.** A la izquierda, la hoja de datos, con sus siete secciones; a la derecha, la tarjeta de modelo, con las suyas. La flecha del centro muestra que la tarjeta cita a la hoja en su sección de datos de entrenamiento. Debajo, en verde, las secciones que alimentan los capítulos de datos y derechos (procedencia, licencias, datos personales); en ámbar, las que alimentan el capítulo de sesgo (métricas por grupo). Abajo, las dos llegan a la evaluación de impacto del capítulo 8.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-diagrama-2))

Hoy son práctica común. Hugging Face, el sitio donde se publican modelos abiertos, pone una tarjeta en la página de cada modelo. Los grandes proveedores publican tarjetas de sistema de sus modelos principales. Y el Reglamento europeo de IA convirtió parte de esa idea en obligación: la **documentación técnica** y las **instrucciones de uso** de los sistemas de alto riesgo, y la documentación de los modelos de propósito general, piden casi las mismas secciones.

### Práctica (en el navegador): Lee la tarjeta de un modelo famoso

Vas a leer la tarjeta de BERT, un modelo de lenguaje de 2018 que se usa todavía en miles de sistemas, también en clasificadores de texto. No necesitas cuenta; la página está en inglés.

1. Abre la [tarjeta de BERT base en Hugging Face](https://huggingface.co/google-bert/bert-base-uncased) y anota sus secciones.
2. Busca *Training data*: ¿con qué textos se entrenó?
3. Busca *Limitations and bias* y lee los ejemplos de «The man worked as a [MASK].» y «The woman worked as a [MASK].».
4. Compara con la lista de secciones de una tarjeta de modelo de este capítulo: ¿qué falta?

**Qué observar:** la tarjeta dice con qué libros y páginas de Wikipedia se entrenó y muestra, con ejemplos, que el modelo completa oficios distintos para hombres y mujeres (carpintero, mesero y mecánico frente a enfermera, mesera y empleada doméstica). Es una tarjeta honesta sobre el sesgo, pero no trae métricas separadas por grupo ni dice para qué usos no se recomienda en detalle. Si un clasificador de hojas de vida usara BERT por dentro, heredaría ese sesgo, y la tarjeta es el primer lugar donde se ve.

Para el filtro, Inés pidió al proveedor su tarjeta de modelo. Recibió un folleto comercial de dos páginas. El laboratorio muestra qué tenía y qué faltaba.

> **Laboratorio interactivo: Completa la tarjeta de modelo del filtro**
>
> Cada sección de la tarjeta muestra lo que dice el folleto del proveedor. Para cada una, elige: dejarla como está, completarla con lo que el equipo ya sabe por los capítulos 1 y 2, o pedírsela al proveedor. Mira cómo sube la tarjeta, qué secciones críticas siguen vacías y el texto final de la tarjeta, listo para el expediente.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-lab-2

## Marcas de agua y procedencia del contenido (C2PA)

La explicabilidad mira las decisiones. Con la IA generativa aparece otra pregunta de transparencia: ¿esta imagen, este audio o este texto los hizo una persona o una máquina? Hay tres tecnologías, y ninguna basta sola.

- **Metadatos.** Un archivo puede llevar escrito en su interior que fue generado. La norma IPTC, que usan los medios para sus fotos, tiene un valor para eso. El problema es que se pierden con una captura de pantalla o al subir el archivo a muchas redes sociales.
- **Marcas de agua invisibles** (*invisible watermarks*): un patrón escondido en los píxeles, el sonido o la elección de palabras, que un detector reconoce. SynthID, de Google DeepMind, marca imágenes, audio, video y texto de sus modelos. Sobreviven mejor a los recortes y a la compresión, pero se pueden degradar o borrar con trabajo, y cada empresa tiene su propio detector.
- **Credenciales de contenido** (*Content Credentials*), el estándar **C2PA** (*Coalition for Content Provenance and Authenticity*, coalición por la procedencia y autenticidad del contenido). Es un **manifiesto** firmado criptográficamente que viaja con el archivo y registra quién lo creó, con qué herramienta, si intervino la IA y qué ediciones se hicieron. La firma permite comprobar que nadie lo alteró. Lo usan cámaras, programas de edición y varios generadores de imágenes.

*Diagrama: **Cómo viaja una credencial de contenido C2PA.** Participantes arriba: el generador de imágenes, el programa de edición, la red social y la persona que verifica. ① El generador crea la imagen y le adjunta un manifiesto firmado que dice «generada con IA», con la huella del archivo; ② el editor recorta la imagen y agrega su propia entrada firmada; ③ la imagen se publica; ④ quien verifica la sube a un verificador, que comprueba las firmas y la huella y muestra la historia completa. ⑤ En la rama punteada, alguien toma una captura de pantalla: el manifiesto se pierde y el verificador ya no encuentra credenciales, aunque una marca de agua invisible podría seguir ahí. A la derecha, las fases: crear, editar, publicar y verificar.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-diagrama-3))

La lección de esta sección es de humildad. La ausencia de una marca no prueba que algo sea humano, y los **detectores de texto generado** que prometen adivinarlo sin marca fallan demasiado: OpenAI retiró el suyo en 2023 por su baja precisión, y varios estudios mostraron que marcan injustamente como «escritos por IA» los textos de personas que escriben en una segunda lengua. Por eso las reglas se apoyan en marcar desde el origen, no en adivinar después. Para un caso como el filtro, la consecuencia práctica es no rechazar una hoja de vida porque «parece escrita con IA».

## El derecho a pedir revisión humana

La transparencia y la explicación sirven de poco si la persona no puede hacer nada con ellas. La pieza que cierra el capítulo es el derecho a que una persona revise la decisión.

El reglamento europeo de protección de datos da, desde 2018, el derecho a no quedar sujeto a una decisión basada **únicamente** en un tratamiento automatizado con efectos significativos, y cuando esa decisión se permite, el derecho a obtener intervención humana, expresar el propio punto de vista e impugnarla. La ley brasileña (LGPD) da el derecho a pedir la revisión de esas decisiones, y la nueva ley chilena (Ley 21.719) prevé la revisión por una persona. El Reglamento europeo de IA agrega dos piezas: los sistemas de alto riesgo deben diseñarse para la **supervisión humana** (*human oversight*), y la persona afectada por una decisión basada en uno de ellos tiene derecho a una explicación clara del papel que tuvo el sistema (artículo 86). Ninguna de estas reglas es asesoría legal para tu caso; cada país las aplica a su modo.

> **Imagínalo así.** **Revisar no es firmar.** Un supervisor que firma 200 informes en diez minutos no revisó nada: solo puso su nombre. Una revisión de verdad es la del médico que pide una segunda opinión: el segundo médico mira los estudios, examina al paciente y puede decir que el primero se equivocó.

La **revisión humana significativa** (*meaningful human review*) tiene cuatro condiciones, y el sesgo de automatización del capítulo 1 explica por qué cada una importa:

1. **Autoridad**: quien revisa puede cambiar la decisión sin pedirle permiso a nadie.
2. **Información**: ve la hoja de vida completa y la explicación del puntaje, no solo el número.
3. **Tiempo**: tiene minutos por caso, no segundos.
4. **Registro**: se anota cuántas decisiones se cambian. Si la revisión nunca cambia nada, probablemente no está revisando.

*Diagrama: **La revisión que pidió Camila.** Participantes arriba: Camila, el ATS, Gestión Humana (Patricia) y el registro de revisiones. ① Camila pide revisión con el enlace del aviso; ② el ATS abre el caso y lo asigna con un plazo; ③ Patricia recibe la hoja de vida completa y la explicación del puntaje; ④ lee la hoja y la explicación, y ve que el puntaje cae por los meses sin empleo; ⑤ cambia la decisión: Camila pasa a entrevista; ⑥ el registro anota el cambio y su razón; ⑦ Camila recibe la respuesta con la explicación en palabras simples. A la derecha, las fases: pedir, revisar, decidir y responder.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/03-transparencia.html#03-diagrama-4))

Así terminó el caso de Camila. Con la revisión humana de la franja de 50 a 59 que el equipo decidió en el capítulo 2, Patricia leyó su hoja de vida completa, vio cuatro años y medio de experiencia y uno de los mejores resultados en la prueba escrita, y la invitó a una entrevista. Le escribió una respuesta de cinco líneas: qué variables usaba el filtro, cuál la había bajado, que una persona había revisado su caso y que estaba invitada a la entrevista. Fue la primera vez que alguien le contestó la pregunta que hizo un domingo a las tres de la mañana.

Para la evaluación de impacto del capítulo 8, este capítulo deja tres piezas: el aviso a los candidatos, la tarjeta de modelo con sus vacíos y el procedimiento de revisión con su registro de cambios.

## La idea clave

La transparencia dice que hay IA y qué hace; la explicabilidad dice por qué decidió lo que decidió, en general y en cada caso; la tarjeta de modelo lo deja por escrito; y la revisión humana le da a la persona un camino para corregir el error. Una buena explicación también es una auditoría: la de Camila dejó a la vista que el filtro la castigaba por haber cuidado a su hijo. **Lo que no se puede explicar no debería decidir sobre personas.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre transparencia y explicabilidad?**
  Respuesta: La transparencia es avisar que hay IA, qué hace y con qué datos; la explicabilidad es poder decir por qué el sistema dio un resultado concreto.
- **¿Qué es una explicación local y en qué se diferencia de una global?**
  Respuesta: La local explica el resultado de una persona (por qué Camila sacó 55); la global explica cómo decide el modelo en general (qué variables pesan más en todos los casos).
- **Rodrigo no tenía acceso al modelo del proveedor. ¿Cómo estimó sus pesos?**
  Respuesta: Con un modelo sustituto: entrenó un modelo lineal con las entradas y los 1.000 puntajes del filtro, y como lo imitaba casi a la perfección, sus pesos sirven para explicar al filtro.
- **¿Qué reveló la explicación contrafactual del caso de Camila?**
  Respuesta: Que con 13 meses sin empleo en vez de 19 habría pasado: el cambio que necesitaba era sobre su pasado, imposible de cambiar, y eso dejó a la vista que los meses sin empleo funcionan como variable sustituta del sexo.
- **¿Qué secciones debe tener una tarjeta de modelo?**
  Respuesta: Detalles del modelo, uso previsto y usos fuera de alcance, factores o grupos relevantes, métricas (separadas por grupo), datos de entrenamiento y de evaluación, limitaciones y consideraciones éticas.
- **¿Por qué una credencial C2PA no prueba que una imagen sin credencial sea humana?**
  Respuesta: Porque la credencial viaja en el archivo y se pierde, por ejemplo, con una captura de pantalla o al subirla a algunas redes; su ausencia no dice nada sobre el origen.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor de Shapley en la teoría de juegos cooperativos y quién lo propuso?
   Pista: busca «valor de Shapley 1953».
2. ¿Qué son las tarjetas de sistema (*system cards*) que publican los grandes proveedores de modelos de lenguaje y qué agregan a las tarjetas de modelo?
3. ¿Cómo funciona una firma digital con clave pública y por qué permite comprobar que nadie alteró un manifiesto C2PA?
   Pista: busca «firma digital clave pública explicada».
4. ¿Qué es la interpretabilidad mecanicista (*mechanistic interpretability*) y qué intenta descubrir dentro de un modelo de lenguaje?
5. ¿Por qué los juristas discuten si el reglamento europeo de protección de datos contiene un verdadero «derecho a la explicación»?
   Pista: busca «Wachter Mittelstadt Floridi right to explanation 2017».

## Para saber más

### Para saber más

- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) · el artículo de 2019 que propuso las tarjetas de modelo, en inglés
- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) · el artículo que propuso las hojas de datos, en inglés
- [Documentación de SHAP](https://shap.readthedocs.io/en/latest/) · la biblioteca de explicaciones locales, en inglés
- [Coalition for Content Provenance and Authenticity (C2PA)](https://c2pa.org/) · el estándar de credenciales de contenido, en inglés
