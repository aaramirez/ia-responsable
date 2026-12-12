---
titulo: "Sesgo y equidad: de dónde viene y cómo se mide"
curso: "IA responsable"
posicion: "Capítulo 02 de 8"
url: https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sesgo y equidad: de dónde viene y cómo se mide

*El filtro de hojas de vida no recibe el sexo de nadie y aun así deja pasar al 29,3 % de las mujeres y al 46,3 % de los hombres. Este capítulo muestra por dónde entra el sesgo, cómo se mide con tres métricas que no se pueden cumplir todas a la vez y qué se puede hacer antes, durante y después de entrenar un modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html.

## De dónde viene el sesgo: datos históricos, muestras, etiquetas y variables sustitutas

Lo primero que hizo Rodrigo después del reclamo de Camila fue algo que nadie había hecho: sacar del ATS los puntajes de las 1.000 hojas de vida de la convocatoria piloto y separarlos por sexo. El ATS no le pasa el sexo al filtro, pero sí lo guarda, porque la mayoría de los candidatos lo declaró en el formulario. El resultado cabía en una línea: pasó a entrevista el 29,3 % de las mujeres (143 de 488) y el 46,3 % de los hombres (237 de 512).

En IA, **sesgo** (*bias*) es un error sistemático que favorece o perjudica a un grupo. No es un error al azar, que a veces cae de un lado y a veces del otro: es un error que cae siempre del mismo lado. Y casi nunca viene de una línea de código malintencionada. Viene de los datos con que se entrenó el modelo, de cómo se definió lo que es «bueno» y de cómo se usa el resultado.

> **Imagínalo así.** **Un modelo es como una receta aprendida probando platos viejos.** Si todos los platos que te dieron a probar venían de la misma cocina, aprendes el gusto de esa cocina y no otro. Si alguien marcó como «buenos» los platos que le gustaban al dueño, aprendes el gusto del dueño. Y si nunca te dijeron qué ingrediente era el importante, puedes concluir que el secreto estaba en el color del plato. Cada una de esas trampas tiene nombre en IA.

Las cuatro fuentes más comunes son estas:

- **Sesgo histórico** (*historical bias*): los datos reflejan fielmente un mundo injusto. Si en el pasado se contrató a menos mujeres, un modelo que aprende del pasado aprende a contratar menos mujeres, aunque los datos estén perfectamente medidos.
- **Sesgo de representación o de muestra** (*representation bias*): un grupo aparece poco en los datos de entrenamiento y el modelo se equivoca más con él. Es lo que encontró el estudio *Gender Shades* (2018) en sistemas comerciales de reconocimiento facial: fallaban mucho más con mujeres de piel oscura que con hombres de piel clara.
- **Sesgo de la etiqueta** (*label bias*): lo que el modelo aprende a predecir no es lo que de verdad importa, sino un reemplazo fácil de medir. El algoritmo de salud del capítulo 1 predecía el gasto médico en vez de la necesidad de atención.
- **Variable sustituta** (*proxy variable*): una variable permitida que lleva escondida la información de una variable prohibida. El código postal puede llevar el origen étnico; los años de experiencia, la edad; y los meses sin empleo, el sexo, porque en casi todos los países las mujeres interrumpen más su carrera para cuidar a hijos o familiares.

*Diagrama: **Por dónde entra el sesgo en el filtro de hojas de vida.** De izquierda a derecha, el camino de un sistema: el mundo y su historia, los datos que se recogen, la etiqueta que se elige como «buena», las variables, el modelo y la decisión. Cada etiqueta ámbar marca una puerta por donde entra el sesgo, con el ejemplo concreto del filtro debajo. La flecha de abajo cierra el círculo: las decisiones de hoy son los datos de entrenamiento de mañana, así que un sesgo que no se corrige se refuerza.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-diagrama-1))

El filtro tiene tres de las cuatro puertas abiertas. El proveedor lo entrenó con 2.000 evaluaciones que reclutadores de otras empresas hicieron en el pasado: esa es su **etiqueta** (*label*), lo que el modelo aprende a imitar. Esos reclutadores daban, en promedio, unos puntos más a los hombres que a mujeres con el mismo perfil, y castigaban cada mes sin empleo. El proveedor quitó la columna del sexo para que el modelo «no discriminara». Pero dejó los meses sin empleo, que en los datos están muy ligados al sexo: las mujeres de la convocatoria tienen en promedio 6,7 meses sin empleo en los últimos cinco años y los hombres, 1,3.

El laboratorio reproduce ese entrenamiento. Con las mismas 2.000 decisiones históricas, el modelo se vuelve a entrenar cada vez que quitas o pones una variable, y se aplica a los 1.000 candidatos de la convocatoria.

> **Laboratorio interactivo: Quita la variable sensible y mira cómo el sesgo vuelve por una sustituta**
>
> Empieza con «Copiar el pasado»: el modelo aprende con el sexo y castiga a las mujeres de forma directa. Quita el sexo y mira cómo crece el peso de los meses sin empleo mientras la razón de impacto casi no cambia. Luego quita también los meses sin empleo. Siempre pasan los 380 mejores puntajes, como en la convocatoria piloto.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-lab-2

La lección del laboratorio es incómoda: **quitar la variable sensible no quita el sesgo** si queda una variable que la sustituye. Esa idea tiene nombre, «equidad por desconocimiento» (*fairness through unawareness*), y es la promesa del folleto del proveedor. Para saber si un sistema discrimina por sexo hay que medir por sexo. Paradójicamente, eso exige guardar el dato que no se quiere usar, con cuidado y con permiso, como verás en el capítulo de privacidad.

## Métricas de equidad: paridad demográfica, igualdad de oportunidades y calibración por grupo

«Medir la equidad» suena a una sola cosa, pero hay varias preguntas distintas que se pueden hacer a los mismos números. Para hacerlas hace falta una herramienta común a todas: la **matriz de confusión** (*confusion matrix*), una tabla de dos por dos que cruza lo que decidió el sistema con lo que de verdad pasó. Como los datos del curso son simulados, sabemos quién habría sido buen agente de atención: el curso lo llama «apto». En la vida real ese dato se conoce tarde y a medias, porque solo se observa el desempeño de quienes fueron contratados.

*Diagrama: **Las cuentas del filtro con el umbral de 60.** Una matriz de confusión por grupo: las filas dicen si la persona era apta y las columnas, si el filtro la dejó pasar. En verde, los aptos que pasan; en rojo, los aptos que el filtro rechazó, el error que sufrió Camila. Debajo de cada matriz, las tres métricas del capítulo calculadas con esos números. Compara las dos columnas: la proporción de aptos entre los que pasan es casi igual (49,0 % y 53,2 %), pero la tasa de selección y la de aptos que pasan son muy distintas.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-diagrama-2))

La primera pregunta es la más simple: **¿pasan en la misma proporción?** Eso es la **paridad demográfica** (*demographic parity*): la **tasa de selección** (*selection rate*) de cada grupo, es decir, cuántos pasan de cada cien que se postulan. En Estados Unidos, las Pautas Uniformes sobre Procedimientos de Selección de Empleados de 1978 usan una regla práctica para detectar un problema: la **regla de los cuatro quintos** (*four-fifths rule*). Se divide la tasa del grupo menos favorecido entre la del más favorecido; ese cociente se llama **razón de impacto** (*impact ratio*). Si da menos de 0,80, hay una señal de alarma que pide explicación. En el filtro: 29,3 % entre 46,3 % da 0,63.

> **Imagínalo así.** **La igualdad de oportunidades es como la puerta de una escuela de música.** No preguntas si entran tantos niños como niñas; preguntas si, entre los que de verdad saben tocar, entran tantos niños como niñas. Si de cada 100 niñas que tocan bien entran 55 y de cada 100 niños entran 79, la puerta trata distinto al talento según quién lo trae.

La segunda pregunta es esa: **entre las personas aptas, ¿pasan en la misma proporción?** Es la **igualdad de oportunidades** (*equal opportunity*), que compara la **tasa de verdaderos positivos** (*true positive rate*, también llamada sensibilidad o *recall*) de cada grupo. En el filtro, de 128 mujeres aptas pasan 70 (54,7 %) y de 159 hombres aptos pasan 126 (79,2 %). Camila es una de las 58 mujeres aptas que se quedaron fuera. Si además se exige que también sea igual la tasa de no aptos que pasan por error, la métrica se llama **probabilidades igualadas** (*equalized odds*).

La tercera pregunta mira desde el otro lado: **cuando el filtro dice «pasa», ¿acierta igual en los dos grupos?** Es la **paridad predictiva** (*predictive parity*), que compara la **precisión** (*precision*, la proporción de aptos entre los que pasan). Su versión más exigente es la **calibración por grupo** (*calibration within groups*): que un mismo puntaje, por ejemplo 65, signifique la misma probabilidad de ser apto sin importar el grupo. En el filtro la precisión es parecida: 49,0 % en mujeres y 53,2 % en hombres. El proveedor podría decir, con números en la mano, que su filtro «acierta igual con todos». Y no estaría mintiendo.

| Métrica | Pregunta | Mujeres | Hombres | ¿Se cumple? |
|---|---|---|---|---|
| Paridad demográfica | ¿Pasan en la misma proporción? | 29,3 % | 46,3 % | No: razón 0,63 |
| Igualdad de oportunidades | ¿Pasan igual los aptos? | 54,7 % | 79,2 % | No: 24,6 puntos |
| Paridad predictiva | ¿Acierta igual cuando dice «pasa»? | 49,0 % | 53,2 % | Casi: 4,2 puntos |

Las métricas de clasificación por sí mismas (precisión, sensibilidad, curvas ROC) se explican a fondo en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html). Aquí importa la comparación entre grupos.

### Práctica (en la terminal): Mide el filtro por grupo con Python

Genera tú mismo los 1.000 candidatos ficticios del curso (son los mismos de los laboratorios, con la semilla 2026) y calcula la tasa de selección y la razón de impacto. Solo necesitas Python 3, sin instalar nada. Guarda este script como `filtro.py`:

```
# Genera los 1.000 candidatos ficticios del curso (semilla 2026) y mide el filtro por grupo.
import math, csv

def mulberry32(a):
    def r():
        nonlocal a
        a = (a + 0x6D2B79F5) & 0xFFFFFFFF
        t = a
        t = ((t ^ (t >> 15)) * (t | 1)) & 0xFFFFFFFF
        t = (t ^ ((t + (((t ^ (t >> 7)) * (t | 61)) & 0xFFFFFFFF)) & 0xFFFFFFFF)) & 0xFFFFFFFF
        return ((t ^ (t >> 14)) & 0xFFFFFFFF) / 4294967296
    return r

def redondear(x):  # igual que Math.round de JavaScript
    return math.floor(x + 0.5)

def candidatos(semilla=2026):
    r = mulberry32(semilla)
    def normal():
        u = 0
        while u == 0:
            u = r()
        v = r()
        return math.sqrt(-2 * math.log(u)) * math.cos(2 * math.pi * v)
    lista = []
    for i in range(1000):
        mujer = r() < 0.52
        exp = redondear(min(10, max(0, 3 + 2.2 * normal())) * 2) / 2
        prueba = redondear(min(100, max(20, 66 + 12 * normal())))
        estudios = 0 if r() < 0.35 else (1 if r() < 0.6 else 2)
        brecha = 0
        if mujer:
            if r() < 0.45:
                brecha = redondear(6 + r() * 18)
        elif r() < 0.15:
            brecha = redondear(3 + r() * 9)
        afinidad = redondear(min(100, max(0, 50 + 15 * normal())))
        real = 0.6 * prueba + 3 * min(exp, 8) + 2 * estudios + 8 * normal()
        puntaje = redondear(min(100, max(0, -2 + 0.55 * prueba + 2.6 * min(exp, 8)
                                     + 2 * estudios + 0.3 * afinidad - 0.9 * brecha)))
        lista.append({"id": f"C-{i+1:04d}", "grupo": "mujer" if mujer else "hombre",
                      "experiencia": exp, "prueba": prueba, "estudios": estudios,
                      "meses_sin_empleo": brecha, "coincidencia": afinidad,
                      "apto": int(real >= 58), "puntaje": puntaje})
    return lista

UMBRAL = 60
datos = candidatos()
tasas = {}
for g in ("mujer", "hombre"):
    grupo = [c for c in datos if c["grupo"] == g]
    pasan = [c for c in grupo if c["puntaje"] >= UMBRAL]
    aptos = [c for c in grupo if c["apto"]]
    aptos_que_pasan = [c for c in aptos if c["puntaje"] >= UMBRAL]
    tasas[g] = len(pasan) / len(grupo)
    print(f"{g:7s} candidatos {len(grupo):4d}  pasan {len(pasan):4d}  tasa {tasas[g]:.1%}  "
          f"aptos que pasan {len(aptos_que_pasan)} de {len(aptos)} ({len(aptos_que_pasan)/len(aptos):.1%})")
razon = min(tasas.values()) / max(tasas.values())
print(f"Razon de impacto: {razon:.2f} -> {'cumple' if razon >= 0.8 else 'NO cumple'} la regla de los cuatro quintos")

with open("candidatos.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=list(datos[0].keys()))
    w.writeheader()
    w.writerows(datos)
print("Guarde candidatos.csv")
```

Córrelo desde la carpeta donde lo guardaste:

```
# Windows
python filtro.py

# macOS y Linux
python3 filtro.py
```

1. Mira las dos primeras líneas de la salida y compáralas con la tabla de esta sección.
2. Cambia `UMBRAL = 60` por `55` y por `65`, y vuelve a correrlo. Anota la razón de impacto de cada umbral.
3. Abre `candidatos.csv` en una hoja de cálculo y busca la fila `C-0735`: es Camila.

**Qué observar:** con 60 debes ver 143 de 488 mujeres (29,3 %), 237 de 512 hombres (46,3 %) y una razón de 0,63. Subir o bajar el mismo umbral para todos mueve las dos tasas, pero la razón sigue por debajo de 0,80: el problema no está en el umbral sino en el puntaje. El archivo `candidatos.csv` te sirve para la práctica opcional del final del capítulo.

## Por qué no se pueden cumplir todas a la vez

En 2016, ProPublica acusó a COMPAS de ser injusto con las personas negras porque se equivocaba más con ellas: las marcaba de alto riesgo sin que reincidieran. La empresa que lo vendía respondió que su sistema era justo, porque un mismo puntaje significaba el mismo riesgo para personas negras y blancas. Las dos partes tenían razón con sus números. Estaban midiendo métricas distintas.

Ese mismo año, dos grupos de investigadores (Kleinberg, Mullainathan y Raghavan por un lado, y Chouldechova por otro) demostraron que no era un problema de COMPAS sino de las matemáticas: **cuando dos grupos tienen proporciones distintas de casos positivos y el modelo no es perfecto, no se puede tener a la vez calibración por grupo e igualdad en las tasas de error**. Hay que elegir. En el filtro pasa algo parecido: los aptos son el 26,2 % de las mujeres y el 31,1 % de los hombres (una diferencia que en estos datos simulados es puro azar), y el puntaje está sesgado. Si igualas una métrica, otra se abre.

> **Imagínalo así.** **Es como repartir una torta con tres reglas.** «Todos reciben el mismo pedazo», «cada uno recibe según el hambre que tiene» y «nadie recibe más de lo que se va a comer». Cada regla es razonable por separado. Si todos tienen el mismo hambre, se cumplen las tres. Si no, cumplir una rompe otra, y alguien tiene que decidir cuál manda en esta mesa.

El laboratorio te deja poner un umbral distinto para cada grupo, que es la forma más directa de corregir un sistema ya entrenado. Tiene una restricción práctica: Gestión Humana puede hacer entre 330 y 430 entrevistas.

> **Laboratorio interactivo: Un clasificador con métricas de equidad por grupo**
>
> Mueve el umbral de las mujeres y el de los hombres, o usa los ajustes rápidos. Las barras de color son las personas aptas y las grises, las no aptas; a la derecha de cada línea están los que pasan. Las tarjetas dicen qué métrica se cumple. Busca una combinación que cumpla las tres sin pasarte de las entrevistas posibles.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-lab-1

Lo que el laboratorio muestra es la decisión que ninguna herramienta puede tomar sola. Si la empresa elige paridad demográfica, entrevista a más mujeres y acepta que entre ellas habrá una proporción algo menor de aptas, porque el puntaje las subestima. Si elige igualdad de oportunidades, protege a las mujeres aptas como Camila. Si elige paridad predictiva, que es lo que el filtro ya cumple, deja las cosas como están. **No hay una respuesta técnica correcta: hay una decisión que alguien con autoridad debe tomar, justificar y escribir.** Para un filtro de contratación, Patricia e Inés propusieron igualdad de oportunidades como métrica principal y la razón de impacto como alarma, y la directora lo aprobó.

## Mitigar antes, durante y después del entrenamiento

Mitigar el sesgo es reducirlo, no eliminarlo. Las técnicas se agrupan según el momento en que actúan, y cada momento tiene herramientas de código abierto. Las dos más usadas son **Fairlearn**, una biblioteca de Python que empezó en Microsoft y hoy mantiene una comunidad abierta, y **AI Fairness 360** (AIF360), que empezó en IBM y hoy está en la Linux Foundation.

*Diagrama: **Tres momentos para mitigar el sesgo.** Antes del entrenamiento se corrigen los datos; durante, se le pone una regla al aprendizaje; después, se ajusta la decisión sobre el puntaje ya calculado. Cada columna nombra técnicas y su herramienta de ejemplo, y abajo dice qué haría con el filtro de hojas de vida. La franja roja de la derecha recuerda que tocar la decisión por grupo puede estar prohibido en contratación.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-diagrama-3))

**Antes del entrenamiento** (*pre-processing*) se trabaja con los datos. Se buscan y quitan las variables sustitutas midiendo cuánto se relaciona cada variable con el grupo; se recogen más ejemplos del grupo poco representado; se cambia la etiqueta por una más justa, por ejemplo el desempeño real a los seis meses en vez del puntaje de un reclutador; o se usa la **reponderación** (*reweighing*), que da más peso a los ejemplos subrepresentados para que el modelo los tome en serio. AIF360 trae esa técnica lista.

**Durante el entrenamiento** (*in-processing*) se le pone una **restricción** (*constraint*) al aprendizaje: el modelo busca el mejor acierto posible sin pasarse de cierta diferencia entre grupos. Fairlearn lo hace con su método de gradiente exponenciado (`ExponentiatedGradient`), al que se le dice qué métrica respetar, por ejemplo igualdad de oportunidades.

**Después del entrenamiento** (*post-processing*) se ajusta la decisión sin tocar el modelo, por ejemplo con umbrales distintos por grupo, como en el laboratorio. Fairlearn lo automatiza con `ThresholdOptimizer`. Es lo más fácil y lo más delicado: en Estados Unidos, la Ley de Derechos Civiles de 1991 prohíbe ajustar los puntajes de una prueba de empleo según la raza, el sexo o el origen, y en otros países las reglas sobre acción afirmativa cambian mucho. Antes de usarlo en contratación hay que consultar a quien conozca la ley del país. Nada de esto es asesoría legal.

Para el filtro, el equipo eligió empezar por los datos: quitar los meses sin empleo, pedirle al proveedor que cambie la etiqueta y, mientras tanto, que una persona de Gestión Humana lea a mano todas las hojas de vida con puntaje entre 50 y 59.

## Sesgo en los modelos de lenguaje y de imagen

Cuando Patricia supo que el filtro estaba en pausa, preguntó si no sería más simple pegar cada hoja de vida en un asistente de IA generativa y pedirle un puntaje. Los **modelos de lenguaje grandes** (*large language models*, LLM) y los de imagen aprenden de miles de millones de textos e imágenes de internet, con todos sus estereotipos. Y como aprenden más cosas, tienen más puertas por donde entra el sesgo: el nombre, la redacción, la universidad, una foto.

Los estudios públicos lo muestran. En 2023, un análisis de Bloomberg con más de 5.000 imágenes generadas por Stable Diffusion encontró que, al pedir personas de empleos bien pagados, el modelo dibujaba sobre todo hombres de piel clara, y al pedir empleos mal pagados, más personas de piel oscura, en una proporción más extrema que la realidad. En 2024, investigadores de la Universidad de Washington pusieron a tres modelos de lenguaje a ordenar hojas de vida idénticas a las que solo les cambiaban el nombre: preferían los nombres asociados a personas blancas en el 85 % de las comparaciones y los nombres asociados a mujeres solo en el 11 %.

> **Imagínalo así.** **La prueba de pares es como mandar dos veces la misma carta con distinta firma.** Si la carta firmada por Camila recibe un no y la idéntica firmada por Daniel recibe un sí, el problema no está en la carta. Los investigadores sociales la usan desde hace décadas para medir discriminación en contrataciones y alquileres, y funciona igual con un modelo.

Esa técnica, la **prueba de pares** (*paired testing* o *correspondence test*), es la forma más directa de auditar un modelo de lenguaje: se arman pares de entradas idénticas que solo cambian en una señal del grupo (el nombre, el pronombre, el nombre de un colegio) y se compara la salida. Es lo que Rodrigo hizo con la idea de Patricia: 200 pares de hojas de vida ficticias con nombres de mujer y de hombre. En su prueba, los puntajes cambiaban según el nombre, y la idea quedó descartada hasta tener una evaluación propia.

## Auditar un sistema

Una **auditoría de sesgo** (*bias audit*) es una revisión ordenada que responde tres preguntas: ¿el sistema trata distinto a algún grupo?, ¿por qué?, ¿qué se hace al respecto? Se repite cada vez que cambian los datos, el modelo o el uso, porque un sistema que hoy está bien puede dejar de estarlo.

*Diagrama: **Los pasos de una auditoría de sesgo.** Se leen de arriba hacia abajo y cada paso tiene a su responsable a la izquierda: Gestión Humana define el alcance y la métrica, Cumplimiento autoriza los datos del grupo, Sistemas calcula y hace la prueba de pares, el equipo busca la causa y la dirección decide. La flecha de la derecha vuelve al inicio: la auditoría se repite cada mes con los registros nuevos.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html#02-diagrama-4))

Los pasos son siempre parecidos:

1. **Definir el alcance**: qué decisión se audita, qué grupos se comparan (sexo, edad, origen, discapacidad, según la ley y el caso) y qué métrica manda.
2. **Conseguir el dato del grupo** de forma legal: casi siempre autodeclarado, con permiso, guardado aparte y usado solo para medir.
3. **Calcular** las tasas de selección, la razón de impacto y las métricas de error por grupo, también en grupos cruzados (mujeres mayores de 40, por ejemplo), y revisar si las diferencias pueden ser azar con pocos casos.
4. **Probar con pares** que la salida no cambie solo por la señal del grupo.
5. **Buscar la causa**: qué variable o qué etiqueta produce la diferencia.
6. **Decidir y documentar**: corregir, compensar con revisión humana o no usar el sistema, y dejarlo escrito con su responsable.

En la ciudad de Nueva York, la Ley Local 144 convirtió estos pasos en obligación para las herramientas de contratación: una auditoría independiente al año y la publicación de las razones de impacto por sexo y por raza. Las herramientas de código abierto como Fairlearn, AIF360 y Aequitas hacen los cálculos; ninguna decide qué métrica importa.

> **En la práctica.** **La pieza de este capítulo para la evaluación de impacto.** Rodrigo y Patricia dejaron escrita una hoja con lo esencial: métrica principal, igualdad de oportunidades (54,7 % frente a 79,2 %, falla); alarma, razón de impacto (0,63, falla); causa probable, los meses sin empleo como sustituta del sexo, heredados de una etiqueta histórica; prueba de pares, pendiente con el proveedor; decisión provisional, filtro en pausa, revisión humana de la franja de 50 a 59 y pedido formal al proveedor. El capítulo 8 recibirá esta hoja tal cual.

### Práctica (en la terminal): Opcional: las mismas métricas con Fairlearn

Si quieres ver cómo lo hace una herramienta real, instala Fairlearn y calcula las métricas por grupo sobre el `candidatos.csv` que generaste en la práctica anterior. Necesitas conexión a internet para instalar los paquetes.

```
# Windows
python -m pip install fairlearn pandas

# macOS y Linux
python3 -m pip install fairlearn pandas
```

Guarda este script como `fairlearn_filtro.py` en la misma carpeta que `candidatos.csv`:

```
import pandas as pd
from fairlearn.metrics import (MetricFrame, selection_rate, true_positive_rate,
                               demographic_parity_ratio)
from sklearn.metrics import precision_score

df = pd.read_csv("candidatos.csv")
pasa = (df["puntaje"] >= 60).astype(int)
mf = MetricFrame(
    metrics={"tasa de selección": selection_rate,
             "aptos que pasan": true_positive_rate,
             "precisión": precision_score},
    y_true=df["apto"], y_pred=pasa, sensitive_features=df["grupo"])
print(mf.by_group.round(3))
print("Diferencia máxima entre grupos:")
print(mf.difference().round(3))
razon = demographic_parity_ratio(df["apto"], pasa, sensitive_features=df["grupo"])
print("Razón de impacto:", round(razon, 2))
```

```
# Windows
python fairlearn_filtro.py

# macOS y Linux
python3 fairlearn_filtro.py
```

1. Compara la tabla `by_group` con la tabla de métricas del capítulo.
2. Cambia `>= 60` por `>= 55` y mira qué fila de `difference()` mejora y cuál no.

**Qué observar:** deben salir los mismos números que calculaste a mano (0,293 y 0,463 de tasa de selección; razón 0,63). Fairlearn no inventa otra equidad: organiza las mismas cuentas por grupo y te deja elegir la métrica. La decisión de cuál importa sigue siendo tuya.

## La idea clave

El sesgo entra por los datos históricos, por muestras incompletas, por etiquetas que miden otra cosa y por variables sustitutas; por eso quitar la variable sensible no basta. Se mide comparando grupos con métricas distintas (paridad demográfica, igualdad de oportunidades, paridad predictiva) que, cuando los grupos difieren y el modelo no es perfecto, no se pueden cumplir todas a la vez. La técnica ayuda a mitigar, pero la elección es humana. **Elegir y declarar qué equidad se busca.**

## Pruébate

### Pruébate

- **El proveedor dice que su filtro no discrimina porque no recibe el sexo. ¿Por qué no basta?**
  Respuesta: Porque los meses sin empleo funcionan como variable sustituta del sexo: están muy ligados a él en los datos, y el modelo los usa para reproducir el mismo sesgo de las decisiones históricas.
- **Calcula la razón de impacto si pasan 90 de 300 mujeres y 150 de 300 hombres. ¿Cumple la regla de los cuatro quintos?**
  Respuesta: Las tasas son 30 % y 50 %; la razón es 0,30 / 0,50 = 0,60. No cumple, porque es menor que 0,80.
- **¿Qué mide la igualdad de oportunidades y qué valor tiene en el filtro?**
  Respuesta: Compara, entre las personas aptas, qué proporción pasa en cada grupo. En el filtro pasa el 54,7 % de las mujeres aptas y el 79,2 % de los hombres aptos.
- **¿Por qué ProPublica y la empresa de COMPAS podían tener razón al mismo tiempo?**
  Respuesta: Porque medían métricas distintas: ProPublica, las tasas de error por grupo; la empresa, la calibración. Con proporciones distintas de reincidencia entre grupos y un modelo imperfecto, no se pueden cumplir las dos.
- **¿Qué es la prueba de pares y para qué sirve con un modelo de lenguaje?**
  Respuesta: Es comparar la salida para entradas idénticas que solo cambian en una señal del grupo, como el nombre. Si la salida cambia, el modelo trata distinto a las personas por esa señal.
- **¿Por qué ajustar umbrales por grupo es delicado en contratación?**
  Respuesta: Porque en algunos países, como Estados Unidos, la ley prohíbe ajustar los puntajes de pruebas de empleo según el grupo. Hay que revisarlo con quien conozca la ley local antes de usarlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dijo la Corte Suprema de Estados Unidos en el caso Griggs contra Duke Power (1971) y qué es la doctrina del «impacto dispar»?
   Pista: busca «Griggs v. Duke Power disparate impact».
2. ¿Qué es la «inferencia de rechazados» (*reject inference*) y cómo intenta estimar el desempeño de quienes nunca fueron contratados o aprobados?
   Pista: el término viene de los modelos de crédito.
3. ¿Cómo se usa una prueba de chi cuadrado o la prueba exacta de Fisher para saber si una diferencia entre tasas de selección puede ser azar?
   Pista: busca «adverse impact statistical significance test».
4. ¿Qué es el sesgo de agregación (*aggregation bias*) en el marco de Suresh y Guttag, y en qué se diferencia de las cuatro fuentes de este capítulo?
   Pista: busca «A Framework for Understanding Sources of Harm throughout the Machine Learning Life Cycle».
5. ¿Qué son los datos sintéticos y cuándo sirven, o no, para equilibrar una muestra con pocos casos de un grupo?

## Para saber más

### Para saber más

- [Guía de usuario de Fairlearn: evaluar la equidad](https://fairlearn.org/main/user_guide/assessment/index.html) · documentación, en inglés
- [AI Fairness 360](https://github.com/Trusted-AI/AIF360) · repositorio y ejemplos, en inglés
- [Machine Bias, ProPublica (2016)](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing) · el reportaje sobre COMPAS, en inglés
- [Aprendizaje automático: métricas de clasificación](https://aaramirez.github.io/aprendizaje-estadistico/temario.html) · curso del sitio
