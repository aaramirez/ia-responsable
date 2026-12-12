---
titulo: "Evaluación de impacto: el caso completo"
curso: "IA responsable"
posicion: "Capítulo 08 de 8"
url: https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluación de impacto: el caso completo

*La convocatoria de enero de 2027 se hace con el filtro solo si pasa una evaluación. Este capítulo la hace completa: describe el sistema y a quiénes afecta, junta lo que midieron los capítulos 2 a 7, decide si el filtro sigue, cambia o se apaga, y deja un plan para vigilarlo después. Al final, la ruta del curso queda llena.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html.

Es diciembre de 2026. La directora de operaciones tiene en la agenda del comité de IA un solo punto: «Filtro de hojas de vida: ¿se usa en la convocatoria de enero?». Para contestarlo pidió un documento que junte todo lo que el equipo aprendió desde el reclamo de Camila. Ese documento es una evaluación de impacto, y armarlo es el trabajo de este capítulo.

Nada aquí es nuevo: cada pieza salió de un capítulo anterior. Lo nuevo es ponerlas juntas, en orden, y obligarse a terminar con una decisión. Como en todo el curso, esto no es asesoría legal: es un método de trabajo que después revisa quien conozca la ley del país.

## Qué es una evaluación de impacto algorítmico

Una **evaluación de impacto algorítmico** (*algorithmic impact assessment*, AIA) es un análisis escrito, hecho **antes** de usar un sistema, de cómo puede afectar a las personas, qué medidas reducen esos efectos y si vale la pena usarlo. Termina en una recomendación y se actualiza mientras el sistema vive.

> **Imagínalo así.** **Es el estudio de impacto ambiental de una represa.** Nadie discute que la represa dará energía. Lo que el estudio pregunta es qué pasa con el río abajo, con los pueblos que quedan bajo el agua y con los peces que ya no podrán subir. A veces la respuesta es construirla igual, con una escalera para peces y un plan para las familias; a veces es construirla en otro lugar; y a veces, no construirla. Lo importante es que la pregunta se hace antes de echar el concreto.

La idea aparece con varios nombres, según quién la pide y qué mira:

- La **evaluación de impacto relativa a la protección de datos** (*data protection impact assessment*, DPIA), que exigen muchas leyes de datos personales cuando un tratamiento puede afectar mucho a las personas. Su detalle está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).
- La **evaluación de impacto en los derechos fundamentales** (FRIA) del artículo 27 de la Ley de IA europea, obligatoria para algunos responsables del despliegue de sistemas de alto riesgo, como viste en el capítulo 6.
- La evaluación de impacto del reglamento peruano de IA: obligatoria para las entidades públicas antes de usar un sistema de riesgo alto y voluntaria para las privadas, que si la hacen deben guardar la documentación al menos tres años.
- La [Directiva sobre la toma de decisiones automatizada](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592) del gobierno de Canadá, que desde 2019 obliga a sus organismos a llenar un cuestionario público de evaluación antes de usar un sistema que decide sobre personas, y les asigna un nivel de impacto de I a IV con requisitos crecientes.
- La norma **ISO/IEC 42005**, publicada en 2025, que da guías para evaluar el impacto de un sistema de IA dentro del sistema de gestión de la ISO/IEC 42001 del capítulo 7.

Todas comparten la misma columna vertebral, que es la que sigue este capítulo.

*Diagrama: **Cómo se hace la evaluación de impacto del filtro.** Los participantes están arriba: Patricia (dueña del caso), Rodrigo (datos), Inés (cumplimiento), la voz de los candidatos y el comité de IA. El tiempo corre hacia abajo. ① Patricia describe el sistema y su propósito; ② Rodrigo entrega las mediciones de sesgo y de datos; ③ Inés revisa transparencia, derechos, privacidad y ley; ④ se consulta a candidatos de convocatorias anteriores y a los representantes de los trabajadores; ⑤ el equipo propone medidas y el riesgo que queda; ⑥ el comité decide: seguir, cambiar o no hacerlo; ⑦ Patricia aplica las condiciones; ⑧ el tablero vuelve cada mes al comité. A la derecha, las fases: describir, revisar, consultar, decidir y vigilar.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html#08-diagrama-1))

Fíjate en el paso ④. Una evaluación hecha solo por quienes quieren usar el sistema tiene un punto ciego: las personas afectadas. Consultarlas no significa pedirles permiso, sino escuchar cómo se ve el sistema desde el otro lado del correo de rechazo.

## Describir el sistema, las personas afectadas y los datos

La primera parte de la evaluación no opina: describe. Si la descripción está mal, todo lo demás se apoya en arena. Patricia la escribió con la ficha del inventario del capítulo 7 en la mano:

| Pregunta | Respuesta para el filtro |
|---|---|
| ¿Qué hace y para qué? | Ordena las hojas de vida de una convocatoria con un puntaje de 0 a 100, para que Gestión Humana entreviste primero a los más adecuados |
| ¿Qué decisión toma o influye? | Quién pasa a entrevista. En el piloto, el rechazo era automático por debajo de 60 |
| ¿Quién lo construyó y quién lo usa? | Un proveedor de software de recursos humanos; lo usa la empresa ficticia en su ATS |
| ¿Qué datos usa? | Cinco variables extraídas de la hoja de vida: experiencia, prueba escrita, estudios, coincidencia con el aviso y meses sin empleo |
| ¿A quiénes afecta? | A los candidatos externos (1.000 en el piloto, 488 mujeres y 512 hombres), a los reclutadores y, de forma indirecta, a los clientes que atenderán los nuevos agentes |
| ¿Qué pasa si se equivoca? | Una persona apta pierde la oportunidad de un empleo sin saber por qué; la empresa pierde buenos candidatos y se expone a reclamos |
| ¿Qué alternativa hay? | Leer las hojas de vida a mano, como antes: unas tres semanas de trabajo de dos personas por convocatoria |

La última fila es la que más se olvida y la que más pesa. Una evaluación compara el sistema con su alternativa real, no con un mundo perfecto. Leer a mano también tiene sesgos (los de cada reclutador) y también se equivoca, solo que más despacio y sin dejar números para medirlo.

Las **personas afectadas** (*affected persons*) merecen una mirada aparte, porque no todas lo están igual. Las mujeres que interrumpieron su carrera para cuidar a alguien, como Camila, son el grupo que el capítulo 2 encontró perjudicado. Las personas mayores podrían estarlo por los años de experiencia, y quienes escriben su hoja de vida con un formato poco común, por el analizador. La evaluación nombra cada grupo y dice cómo se va a medir lo que le pasa.

### Práctica (en el navegador): Responde la evaluación de impacto algorítmico del gobierno de Canadá

Canadá publica su cuestionario de evaluación como una herramienta web abierta, gratuita y sin registro, en inglés y en francés. Vas a responderlo pensando en el filtro, aunque esté hecho para el sector público.

1. Abre la [herramienta de evaluación de impacto algorítmico](https://canada-ca.github.io/aia-eia-js/) y elige el idioma.
2. Responde las preguntas de riesgo como si el filtro decidiera quién pasa a entrevista en un organismo público, con rechazo automático.
3. Al final, anota el nivel de impacto que te da y el puntaje de riesgo.
4. Vuelve a las preguntas de mitigación y responde como si ya tuvieras revisión humana de los casos dudosos, aviso a los candidatos y monitoreo. Mira si cambian el puntaje y el nivel.

**Qué observar:** el cuestionario pregunta casi lo mismo que este capítulo: qué decide el sistema, a quién afecta, si los efectos se pueden revertir, qué datos usa y quién revisa. El nivel de impacto depende sobre todo de lo que está en juego para las personas, y las medidas bajan el puntaje pero no siempre el nivel. La herramienta es de otro país y de otro sector: sirve para ver el método, no para saber qué exige la ley del tuyo.

## Revisar sesgo, transparencia, derechos y privacidad

La segunda parte junta las piezas que dejó cada capítulo, las mismas que anunciaba la ruta del curso en el capítulo 1. Cada una llega con su evidencia, su estado y la medida propuesta:

| Pieza | Qué se encontró | Estado | Medida |
|---|---|---|---|
| **Daños y responsables** (capítulo 1): daños posibles y quién responde | Un rechazo automático sin explicación ni a quién reclamar; nadie respondía por el filtro | Corregido en diseño | Dueña con nombre, camino de reclamo con plazo y decisión de la directora |
| **Sesgo** (capítulo 2): métricas por grupo | Pasa el 29,3 % de las mujeres y el 46,3 % de los hombres: razón de impacto 0,63. Entre los aptos, 54,7 % frente a 79,2 %. Causa probable: los meses sin empleo, sustituta del sexo | Falla | Quitar los meses sin empleo; que el proveedor cambie la etiqueta; revisión humana de la franja de 50 a 59; medir de nuevo antes de lanzar |
| **Transparencia** (capítulo 3): explicación y tarjeta de modelo | El proveedor no explica cómo pesa cada variable; su «tarjeta de modelo» era un folleto de dos páginas; la explicación contrafactual de Camila mostró que la bajaron los meses sin empleo | En curso | Aviso a los candidatos; tarjeta de modelo completa; procedimiento de revisión humana con registro de cambios |
| **Derechos de autor** (capítulo 4): registro de fuentes y licencias | No hay resumen de los datos de entrenamiento del proveedor; los avisos generados con IA no tenían revisión | Pendiente | Pedir el resumen; revisar los avisos antes de publicarlos |
| **Privacidad** (capítulo 5): mapa de datos personales | El ATS enviaba el PDF completo al proveedor, sin plazo de borrado | Corregido en diseño | Enviar solo las cinco variables con un código; acuerdo de tratamiento de datos sin entrenamiento y con retención máxima |
| **Ley** (capítulo 6): nivel de riesgo y obligaciones | Alto riesgo en la Ley de IA europea (Anexo III, punto 4) y en el reglamento peruano (art. 24) | Conocido | Cumplir como si aplicara: supervisión humana, registros, información a candidatos y a los trabajadores |
| **Gobierno** (capítulo 7): ficha del inventario | Sin ficha, sin dueña y sin evaluación cuando se activó. Riesgo inherente 16, residual estimado 8 | En curso | Ficha en el inventario; dueña: Patricia; comité; auditoría externa; cláusulas con el proveedor |

*Diagrama: **Cómo se decide: seguir, cambiar o no hacerlo.** Un árbol que se lee de arriba hacia abajo. Primera pregunta: ¿hay algún hallazgo que bloquea, como un uso prohibido, un sesgo medido que no se puede corregir o un sistema que nadie puede explicar? Si lo hay, la rama roja termina en «no hacerlo así». Si no, segunda pregunta: ¿quedan hallazgos que se corrigen con condiciones? Si quedan, la rama ámbar termina en «cambiar: seguir con condiciones», cada una con dueño, fecha y una prueba que la verifica. Si no quedan, la rama verde termina en «seguir» con el plan de vigilancia. Las tres ramas vuelven al tablero mensual.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html#08-diagrama-2))

Dos cosas saltan a la vista. La primera: casi todos los problemas del filtro tienen arreglo, pero ninguno se arregla solo; cada medida tiene un dueño y una fecha. La segunda: hay una medida que no depende de la empresa. Si el proveedor no cambia la etiqueta ni entrega la información para explicar el puntaje, la empresa no puede corregir el sesgo ni cumplir con la explicación. Esa dependencia es la que decide entre cambiar y no hacerlo.

## Decidir: seguir, cambiar o no hacerlo

Una evaluación que no termina en una decisión es un informe. La recomendación tiene tres salidas posibles, y las tres son legítimas:

- **Seguir**: el sistema se usa como está, con su plan de vigilancia. Es raro en un sistema de alto riesgo que se evalúa por primera vez.
- **Cambiar**: el sistema se usa con condiciones que se cumplen antes de lanzarlo y se verifican después. Es lo más frecuente.
- **No hacerlo**: el daño posible es mayor que el beneficio, o no hay forma de reducirlo a un nivel aceptable. Volver al proceso anterior también es una decisión responsable.

> **Imagínalo así.** **Se parece al semáforo de un médico antes de una cirugía.** Si los exámenes salen bien, se opera. Si la presión está alta, se opera después de controlarla, y alguien verifica que bajó. Si el corazón no aguanta la anestesia, no se opera, y se busca otro tratamiento. Ningún médico serio opera «a ver qué pasa».

Para el filtro, el equipo propuso **cambiar**, con siete condiciones. Ninguna es opcional y cada una tiene su prueba:

1. **Sin meses sin empleo**: el proveedor entrega una versión sin esa variable y con una etiqueta revisada. Prueba: la ficha de cambios del proveedor.
2. **Razón de impacto de 0,80 o más y brecha de igualdad de oportunidades de 5 puntos o menos**, medidas por un auditor externo con los datos del piloto. Prueba: el informe del auditor. Si no se cumple, el filtro no se usa en enero.
3. **Sin rechazo automático**: una persona de Gestión Humana lee todas las hojas de vida con puntaje entre 50 y 59 y una muestra de las de menos de 50. Prueba: el registro de revisiones del ATS.
4. **Aviso y explicación**: el formulario dice que se usa IA y para qué; quien no pasa recibe los factores que más pesaron y cómo pedir revisión humana. Prueba: el texto del aviso y del correo, aprobado por Inés.
5. **Solo cinco variables al proveedor**, con un código en lugar del nombre, y un acuerdo de tratamiento de datos firmado. Prueba: la configuración de la integración y el contrato.
6. **Contrato con las cláusulas del capítulo 7**: documentación, aviso de cambios, registros, auditoría e incidentes. Prueba: el contrato firmado.
7. **Plan de vigilancia mensual** con umbrales y una regla de pausa. Prueba: el tablero funcionando antes del primer día de la convocatoria.

Si el proveedor no acepta las condiciones 1 y 6, la recomendación cambia a **no hacerlo**: la convocatoria de enero se hace leyendo a mano, con una guía de evaluación común para los reclutadores.

> **Laboratorio interactivo: Completa la evaluación de impacto del caso paso a paso**
>
> Seis pasos, con una a tres preguntas cada uno. Junto a cada pregunta está la evidencia que dejó el capítulo correspondiente. Elige la respuesta que corresponde al estado del filtro, o prueba otras, y mira cómo cambia la recomendación final: seguir, cambiar con condiciones o no hacerlo. El botón «Estado del caso en diciembre» llena las respuestas del equipo.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html#08-lab-1

En el comité de diciembre, la directora aprobó la recomendación con una línea en el acta: «Se usa en enero solo si llegan el informe del auditor y el contrato firmado antes del 10 de enero; si no, se lee a mano». Patricia quedó a cargo de las condiciones 3, 4 y 7; Rodrigo, de la 1, la 2 y la 5; Inés, de la 6.

> **Un caso real.** **Evaluaciones que se publican.** La directiva canadiense no solo obliga a hacer la evaluación: exige publicar sus resultados. En el portal de datos abiertos del gobierno de Canadá hay decenas de evaluaciones de sistemas reales, con su nivel de impacto y sus medidas, desde la clasificación de solicitudes de inmigración hasta herramientas de apoyo a funcionarios. Publicar cambia la calidad de lo que se escribe: una evaluación que cualquiera puede leer no puede decir «riesgo bajo» sin explicar por qué.

## Vigilar después del lanzamiento

Aprobar no es terminar. Un modelo que pasa la prueba en diciembre puede fallarla en junio: cambian los candidatos, cambia el mercado laboral o el proveedor reentrena el modelo. A ese desgaste se le llama **deriva** (*drift*), y la única forma de verla es medir siempre lo mismo, cada mes, y tener escrito qué se hace cuando el número cruza una línea. Cómo se monitorea un modelo en producción desde el punto de vista técnico está en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

El plan de vigilancia del filtro tiene cinco indicadores, cada uno con su umbral y su acción:

| Indicador | Umbral | Acción si se cruza |
|---|---|---|
| Razón de impacto por sexo, cada mes | Menor que 0,80 | Pausa del rechazo por debajo de 50 y revisión del caso en el comité |
| Brecha de igualdad de oportunidades, cada trimestre | Mayor que 5 puntos | Revisión con el proveedor |
| Proporción de puntajes que la revisión humana cambia | Mayor que 20 % | Revisar si el modelo sigue siendo útil |
| Reclamos y pedidos de revisión | Más de 10 por convocatoria | Leerlos todos y buscar el patrón |
| Cambios de modelo del proveedor | Cualquiera | Medir antes de aceptar la versión nueva |

> **Laboratorio interactivo: El tablero de vigilancia del filtro en 2027**
>
> Doce convocatorias mensuales simuladas con el filtro ya corregido. Mueve el umbral de alarma y mira en qué mes se enciende. Fíjate primero en agosto: sin que nada cambie, la razón baja por puro azar. Después activa «El proveedor cambia el modelo en junio», luego «Cláusula de aviso de cambios», y apaga el tablero: compara cuántas candidatas quedan afectadas antes de que alguien lo note.
>
> Datos simulados con semilla 2027: unas 290 hojas de vida por mes, con el filtro ya corregido (pasa cerca del 37 % de las mujeres y del 39 % de los hombres).
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html#08-lab-2

### Práctica (en la terminal): Calcula la alarma mensual con Python

Vas a hacer, con un script corto y datos ficticios, el cálculo que haría el tablero cada mes. Necesitas Python 3; no usa bibliotecas externas. Guarda el código en un archivo llamado `vigilar.py` con cualquier editor de texto.

```
# Convocatorias mensuales ficticias: (mes, mujeres, pasan, hombres, pasan)
meses = [
    ("ene", 140, 52, 150, 60), ("feb", 120, 45, 130, 51),
    ("mar", 160, 58, 150, 59), ("abr", 130, 47, 140, 54),
    ("may", 150, 55, 145, 57), ("jun", 145, 38, 150, 60),
    ("jul", 155, 39, 160, 64),
]
UMBRAL = 0.80
for mes, m, pm, h, ph in meses:
    tm, th = pm / m, ph / h
    razon = min(tm, th) / max(tm, th)
    estado = "ALARMA: pausar y revisar" if razon < UMBRAL else "ok"
    print(f"{mes}: mujeres {tm:.1%}  hombres {th:.1%}  razon {razon:.2f}  {estado}")
```

```
python vigilar.py
```

1. Ejecuta el script y busca el primer mes con alarma.
2. Cambia `UMBRAL` a `0.70` y vuelve a ejecutarlo. Luego a `0.90`.

**Qué observar:** de enero a mayo la razón queda entre 0,92 y 0,96; en junio cae a 0,66 y salta la alarma, igual que en julio. Con un umbral de 0,70 la alarma también salta, porque la caída es grande; con 0,90 saltaría ante caídas más chicas, y también con más falsas alarmas. Elegir el umbral es una decisión del comité, no de quien programa. En una empresa real estos números salen del ATS cada mes y llegan a un tablero; la cuenta es la misma.

## Llevarlo a otros casos de la organización

La evaluación del filtro costó dos meses porque se hizo por primera vez y con el sistema ya funcionando. La segunda cuesta mucho menos, porque queda una plantilla: las mismas seis partes, las mismas preguntas y la misma forma de decidir. Inés la convirtió en el documento estándar para todo uso de nivel alto del inventario.

El siguiente en la fila es la **predicción de atrasos en el pago**, que el inventario del capítulo 7 marcó como alto: decide a qué clientes se les suspende antes el servicio. Las preguntas son las mismas con otras palabras. ¿Qué grupos podrían quedar perjudicados, por ejemplo por barrio o por edad? ¿Puede el cliente saber por qué y pedir que lo revise una persona? ¿Qué datos usa y quién los ve? ¿Qué pasa si se equivoca, y cuál es la alternativa? La diferencia es que esta vez se pregunta antes de encenderlo.

*Diagrama: **La ruta del curso, completa.** Es la misma figura del capítulo 1, ahora llena. Cada fila es un capítulo, con el color de su tema; la columna del centro dice lo que se encontró en el filtro y la de la derecha, la pieza que aportó a la evaluación con su estado. Todas las líneas llegan al capítulo 8, que termina en la recomendación: cambiar, con siete condiciones. Abajo, Camila: una persona leyó su hoja de vida, porque su 55 está en la franja de 50 a 59, y la invitó a entrevista con una explicación de cinco líneas; con las condiciones, eso le pasa a cualquier candidato de la franja.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html#08-diagrama-3))

## La idea clave

Una evaluación de impacto junta, antes de lanzar un sistema, todo lo que puede salir mal para las personas y lo que se va a hacer al respecto, y termina en una decisión: seguir, cambiar o no hacerlo. Para el filtro, la respuesta fue cambiar, con siete condiciones verificables y una salida escrita si el proveedor no las acepta. Después del lanzamiento, el tablero mensual vigila que lo prometido se cumpla. Camila preguntó si alguien había leído su hoja de vida; con este proceso, la respuesta es sí, para ella y para quienes vengan después. **Evaluar antes de lanzar, y vigilar después.**

## Pruébate

### Pruébate

- **¿En qué se diferencia una evaluación de impacto algorítmico de una auditoría de sesgo?**
  Respuesta: La auditoría mide una sola cosa (el trato por grupo) en un momento; la evaluación de impacto se hace antes de usar el sistema, revisa todos los riesgos para las personas (sesgo, transparencia, derechos, privacidad, ley y gobierno) y termina en una decisión con medidas y un plan de vigilancia.
- **¿Por qué la evaluación debe describir la alternativa al sistema?**
  Respuesta: Porque la decisión compara el sistema con lo que se haría sin él, no con un mundo perfecto. Leer a mano también tiene sesgos y errores, pero distintos, y cuesta más tiempo.
- **¿Qué recomendó el equipo para el filtro y qué haría cambiar esa recomendación a «no hacerlo»?**
  Respuesta: Cambiar: usarlo con siete condiciones verificables. Pasaría a no hacerlo si el proveedor no acepta quitar los meses sin empleo y cambiar la etiqueta, o no firma las cláusulas del contrato, o si el auditor no confirma una razón de impacto de 0,80 o más.
- **¿Qué es la deriva y por qué obliga a vigilar después del lanzamiento?**
  Respuesta: Es el cambio del comportamiento de un modelo con el tiempo, porque cambian los datos de entrada o el proveedor lo reentrena. Un sistema que pasó la evaluación puede fallarla meses después; solo se ve midiendo lo mismo cada mes con umbrales y acciones escritas.
- **¿Qué cambia para los candidatos como Camila con las condiciones aprobadas?**
  Respuesta: No hay rechazo automático: quien saca entre 50 y 59, como el 55 de Camila, pasa por una persona que lee su hoja de vida; todos reciben aviso de que hay IA, pueden pedir explicación y revisión humana, y la variable que la perjudicaba ya no se usa. A Camila esa revisión la llevó a entrevista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una prueba de hipótesis y cómo se sabe si una caída de la razón de impacto en un mes es real o fruto del azar con pocos candidatos?
   Pista: busca «prueba exacta de Fisher» y «significancia estadística tamaño de muestra».
2. ¿Qué es la evaluación de impacto en los derechos humanos y los algoritmos (IAMA) que usa el gobierno de los Países Bajos?
   Pista: busca «IAMA impact assessment mensenrechten algoritmes».
3. ¿Qué dicen los Principios Rectores de las Naciones Unidas sobre las empresas y los derechos humanos acerca de la debida diligencia?
   Pista: busca «Principios Rectores ONU empresas derechos humanos debida diligencia».
4. ¿Qué es la validez predictiva de una prueba de selección de personal y cómo se mide?
   Pista: busca «validez predictiva selección de personal».
5. ¿Qué es un comité de ética de investigación y en qué se parece y se diferencia de un comité de IA?

## Para saber más

### Para saber más

- [Directiva sobre la toma de decisiones automatizada de Canadá](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592) · texto oficial, en inglés
- [Herramienta de evaluación de impacto algorítmico de Canadá](https://canada-ca.github.io/aia-eia-js/) · cuestionario abierto, en inglés y francés
- [Marco de gestión de riesgos de la IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · funciones mapear, medir y gestionar, en inglés
- [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) · la evaluación de impacto de datos personales a fondo, curso del sitio
