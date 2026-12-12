---
titulo: "Privacidad en los sistemas de IA"
curso: "IA responsable"
posicion: "Capítulo 05 de 8"
url: https://aaramirez.github.io/ia-responsable/05-privacidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Privacidad en los sistemas de IA

*Una hoja de vida trae nombre, documento, teléfono, dirección y, a veces, la historia de una licencia de maternidad. Este capítulo sigue esos datos por el filtro de hojas de vida: dónde entran, dónde se quedan, cómo un modelo puede devolverlos y qué se hace para enviar menos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/05-privacidad.html.

El capítulo 4 terminó con una pregunta de Inés al proveedor del filtro: ¿de dónde salieron las «decisiones de contratación de otras empresas» con que entrenó su modelo? Esas decisiones son hojas de vida de personas reales. Y la de Camila, con sus 19 meses sin empleo y la razón escrita en un párrafo («me dediqué al cuidado de mi hijo recién nacido»), ya viajó al proveedor cuando se postuló.

Este capítulo sigue los **datos personales** (*personal data*), la información que identifica a una persona o permite identificarla, por un sistema de IA. No repite lo que es un dato personal ni las leyes en detalle: eso está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). Aquí va lo que la IA tiene de distinto. Y como en todo el curso, **no es asesoría legal**: cada país tiene su ley y su autoridad, y una decisión concreta se consulta con quien la conoce.

## Dónde aparecen datos personales: entrenamiento, instrucciones, contexto y registros

> **Imagínalo así.** Piensa en un consultor muy capaz que contratas por horas. Para prepararse leyó miles de expedientes de otras empresas, y algunos los recuerda casi de memoria. En la reunión le entregas una carpeta con el caso. Mientras hablan, tú le cuentas detalles que no estaban en la carpeta. Y su asistente toma notas de todo y las archiva. Los datos de una persona pueden quedar en cualquiera de esos cuatro lugares: lo que el consultor estudió, lo que le dijiste, la carpeta y las notas.

En un sistema de IA, esos cuatro lugares tienen nombre:

- **Entrenamiento** (*training data*): los datos con que se construyó el modelo. En un modelo de lenguaje general, millones de páginas web con nombres, correos y opiniones de personas. En el filtro, las hojas de vida y decisiones de otras empresas que usó el proveedor.
- **Instrucciones** (*prompts*): lo que una persona escribe o pega al pedirle algo a un modelo. Si Patricia pega la hoja de vida de Camila en un asistente para preguntarle «¿por qué la habrán rechazado?», los datos de Camila salieron de la empresa en ese momento.
- **Contexto** (*context*): los documentos y datos que un sistema le agrega automáticamente al modelo para que responda o decida: el PDF que el ATS envía al analizador, los campos de la base de candidatos, los archivos adjuntos. En las aplicaciones con **generación aumentada por recuperación** (*retrieval-augmented generation*, RAG), son los fragmentos de documentos que se buscan y se pegan antes de cada respuesta.
- **Registros** (*logs*): las copias que quedan de cada entrada y cada salida, en el ATS, en la plataforma del proveedor, en los correos automáticos y en las copias de seguridad. Son la parte más olvidada, y la que más dura.

*Diagrama: **Los cuatro lugares donde viven los datos de Camila.** La franja de la izquierda es la empresa (el ATS, Gestión Humana y el asistente que usa Patricia); la de la derecha, el proveedor del filtro (su analizador, su modelo y su plataforma). Los círculos verdes numerados marcan dónde aparecen datos personales: ① en el entrenamiento del modelo, con hojas de vida de otras empresas; ② en las instrucciones, cuando alguien pega datos en un asistente; ③ en el contexto, cuando el ATS envía el PDF completo al analizador; ④ en los registros de los dos lados. Los recuadros de abajo dicen cuánto tiempo suele quedarse el dato en cada lugar.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-diagrama-1))

Cuando Inés hizo este mapa para el filtro, la sorpresa no fue el modelo sino el contexto y los registros. El modelo solo usa cinco variables, pero el ATS le envía al proveedor el PDF completo: nombre, documento, fecha de nacimiento, dirección, teléfono, foto y el párrafo sobre el cuidado del hijo. Y el contrato no decía cuánto tiempo guarda el proveedor esos archivos.

## Memorización y extracción de datos de entrenamiento

Durante años se pensó que un modelo entrenado era una especie de resumen estadístico: aprende patrones, no guarda registros. Es verdad en promedio, pero no para cada dato. Un modelo grande puede **memorizar** (*memorize*) fragmentos de su entrenamiento y repetirlos palabra por palabra, sobre todo los que vio muchas veces o los que son raros y llamativos, como una dirección de correo con un nombre poco común.

> **Imagínalo así.** Un estudiante que prepara un examen leyendo mucho no recuerda cada página, pero sí recuerda tal cual el poema que leyó veinte veces y el número de teléfono que estaba escrito en la portada de su cuaderno. No eligió guardarlos: se le quedaron por repetición o por lo raros que eran. Y si le preguntas con las primeras palabras, completa el resto.

Dos estudios públicos lo mostraron con modelos reales:

- En 2021, un grupo de investigadores de Google, OpenAI, universidades y otras organizaciones logró **extraer** (*extract*) de GPT-2 cientos de fragmentos memorizados de su entrenamiento, entre ellos nombres, números de teléfono, correos y direcciones de personas reales. El método era sencillo: generar mucho texto y buscar las frases que el modelo producía con una seguridad sospechosa.
- En 2023, otro grupo mostró que, pidiéndole a ChatGPT que repitiera una palabra «para siempre», el modelo terminaba por desviarse y soltar texto de su entrenamiento. Con unos 200 dólares de consultas obtuvieron más de 10.000 fragmentos memorizados, algunos con datos personales. La empresa corrigió ese camino, pero la lección quedó: las protecciones de la salida no borran lo que está dentro.

*Diagrama: **Un ataque de extracción, paso a paso.** Participantes arriba: quien ataca, el modelo y una copia pública de la web que sirve para comprobar. ① Quien ataca envía miles de instrucciones raras o con el comienzo de un texto; ② el modelo responde, y a veces se desvía hacia texto memorizado; ③ quien ataca busca los fragmentos en la copia de la web; ④ una coincidencia exacta y larga confirma que el modelo los memorizó; ⑤ se filtran los que tienen correos, teléfonos o nombres. A la derecha, las fases: provocar, recolectar, confirmar y explotar.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-diagrama-2))

Hay un ataque más sutil que no necesita que el modelo repita nada: la **inferencia de pertenencia** (*membership inference*), que busca saber si el registro de una persona estuvo en los datos de entrenamiento. Para un modelo entrenado con historias clínicas, saber que alguien estuvo dentro ya revela algo. En el filtro sería saber si la hoja de vida de una persona estaba entre las «decisiones de otras empresas».

Las defensas se aplican antes, durante y después del entrenamiento: **quitar duplicados** (lo que se repite se memoriza más), **filtrar datos personales** del corpus, entrenar con **privacidad diferencial** (*differential privacy*), una técnica matemática que limita cuánto puede influir un solo registro en el modelo, y poner **filtros en la salida** que detectan y bloquean datos personales. Ninguna es completa. Por eso el Comité Europeo de Protección de Datos dijo en su opinión 28/2024, de diciembre de 2024, que un modelo entrenado con datos personales no es anónimo por defecto: quien lo use tiene que poder demostrar que los datos no se pueden extraer con medios razonables.

> **Un caso real.** **Un modelo que inventa datos sobre una persona.** La privacidad no solo se rompe cuando el modelo repite un dato verdadero. En 2024 y 2025, la organización europea noyb presentó quejas ante autoridades de protección de datos porque ChatGPT inventaba información falsa sobre personas reales: una fecha de nacimiento equivocada que la empresa decía no poder corregir y, en el caso de un ciudadano noruego, la historia falsa de que había asesinado a sus hijos, mezclada con datos verdaderos de su familia. El argumento de las quejas es que la ley exige que los datos personales sean exactos y que la persona pueda pedir corregirlos, también cuando los produce un modelo. Es la misma alucinación del capítulo 1, vista desde los derechos de la persona.

## Minimizar, anonimizar y redactar

La mejor protección de un dato es no tenerlo. Ese es el principio de **minimización de datos** (*data minimization*): usar solo los datos necesarios para el fin declarado, y nada más. Está en el reglamento europeo de protección de datos y en las leyes de la región, y en un sistema de IA se aplica en cada uno de los cuatro lugares.

Minimizar no es borrar todo. El capítulo 2 necesitó el sexo de los candidatos para medir el sesgo, un dato que el filtro no usa. La salida correcta no es dejar de medir, sino guardar ese dato aparte, autodeclarado, con acceso restringido y solo para la auditoría. El Reglamento europeo de IA permite, con garantías estrictas, tratar datos de categorías especiales cuando es necesario para detectar y corregir sesgos en sistemas de alto riesgo.

Cuando un dato hace falta, hay tres técnicas para que exponga menos, y no son lo mismo:

- **Redactar o enmascarar** (*redaction* o *masking*): quitar o reemplazar los identificadores de un texto antes de enviarlo, por ejemplo `[NOMBRE]` o `[CORREO]`. Se hace con patrones (los correos y los documentos tienen forma fija), con listas de nombres y con modelos que reconocen entidades como personas, lugares y fechas. Una herramienta abierta conocida es Microsoft Presidio.
- **Seudonimizar** (*pseudonymize*): reemplazar el identificador por un código, como C-0735 en lugar de «Camila Ríos», y guardar aparte la tabla que permite volver atrás. Para la ley **sigue siendo un dato personal**, porque alguien puede revertirlo.
- **Anonimizar** (*anonymize*): transformar los datos de modo que nadie pueda volver a identificar a la persona con medios razonables, por ejemplo con datos agregados o generalizados. Si se logra de verdad, ya no es un dato personal. Pero lograrlo es difícil: la fecha de nacimiento, el barrio y la profesión juntos bastan muchas veces para encontrar a alguien.

*Diagrama: **Cuatro técnicas, de más a menos protección.** Cada fila es una técnica: minimizar, anonimizar, seudonimizar y redactar. Las columnas dicen qué hace, si se puede revertir, si para la ley sigue siendo un dato personal y un ejemplo con la hoja de vida de Camila. La barra de la izquierda va de «el dato no existe» a «el dato existe, pero tapado». La última columna recuerda el riesgo típico de cada una: en la redacción, lo que se escapa; en la seudonimización, la tabla o el código que se puede revertir.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-diagrama-3))

> **Laboratorio interactivo: Redacta antes de enviar**
>
> Tres textos del caso con datos de Camila: el mensaje que Patricia quiere pegar en un asistente, el reclamo de Camila y una línea del registro del ATS. Activa una o varias técnicas de redacción y mira el texto que saldría hacia el modelo: en verde lo que se tapó y en rojo lo que se escapó. Los contadores separan los identificadores directos (nombre, documento, correo) de los indirectos (fechas, barrio, la razón de los meses sin empleo). Prueba al final «Enviar solo lo necesario».
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-lab-1

La seudonimización tiene una trampa técnica que conviene ver con los propios ojos. Muchos equipos reemplazan el número de documento por su **hash** (*hash*), una huella que se calcula con una función de un solo sentido, y creen que así es anónimo. Pero si los documentos posibles son pocos, basta calcular la huella de todos y compararlas.

### Práctica (en la terminal): Revertir un seudónimo en segundos

Vas a seudonimizar un número de documento de siete cifras con su huella SHA-256 y después a recuperarlo probando todos los números posibles. Necesitas Python 3; los datos son inventados y nada sale de tu computadora. Guarda este código en un archivo `seudonimo.py` con cualquier editor de texto:

```
import hashlib, hmac, time

documento = "4827316"          # el dato que queremos proteger (inventado)
seudonimo = hashlib.sha256(documento.encode()).hexdigest()
print("Seudónimo publicado:", seudonimo[:20], "...")

inicio = time.time()
for n in range(10_000_000):    # todos los documentos de 7 cifras
    candidato = f"{n:07d}"
    if hashlib.sha256(candidato.encode()).hexdigest() == seudonimo:
        print("Documento recuperado:", candidato, f"en {time.time() - inicio:.1f} s")
        break

clave = b"una-clave-secreta-que-guarda-solo-la-empresa"
con_clave = hmac.new(clave, documento.encode(), hashlib.sha256).hexdigest()
print("Seudónimo con clave (HMAC):", con_clave[:20], "...")
```

Después ejecútalo:

```
# Windows
python seudonimo.py

# macOS y Linux
python3 seudonimo.py
```

1. Anota cuántos segundos tardó en recuperar el documento.
2. Cambia el documento por otro número de siete cifras y vuelve a correrlo.
3. Piensa: ¿qué haría falta para revertir el seudónimo con clave (HMAC) de la última línea?

**Qué observar:** la huella parece un código ilegible, pero la computadora recupera el documento en segundos, porque solo hay diez millones de posibilidades y probar cada una es barato. La versión con clave (un **HMAC**, una huella calculada con una clave secreta) no se puede revertir así sin conocer la clave. Por eso la seudonimización protege tanto como se proteja la clave o la tabla, y por eso para la ley sigue siendo un dato personal. El tiempo exacto depende de tu computadora.

## Lo que se envía a un proveedor externo

Casi ninguna organización entrena sus propios modelos: los usa a través de un proveedor. Cada vez que el ATS llama al analizador o que alguien usa un asistente, los datos cruzan la frontera de la empresa, y desde ese momento su destino depende del contrato.

Las preguntas que importan son cinco:

1. **¿Entrena con mis datos?** Muchos asistentes para personas, en sus versiones gratuitas o individuales, pueden usar las conversaciones para entrenar sus modelos salvo que el usuario lo desactive. Las versiones empresariales y las APIs, en general, no entrenan con los datos de sus clientes por defecto. La diferencia está en el contrato, no en la tecnología.
2. **¿Cuánto tiempo guarda los registros?** Hay proveedores que guardan las entradas y salidas 30 días para detectar abusos, otros más, y algunos ofrecen **retención cero** (*zero data retention*) para clientes que lo negocian.
3. **¿Dónde se procesan?** La **residencia de datos** (*data residency*) dice en qué país o región quedan. Las leyes de la región suelen poner condiciones a la **transferencia internacional** de datos personales.
4. **¿Quién más los ve?** Los **subencargados** (*subprocessors*): la nube donde corre el modelo, el servicio de soporte, el de monitoreo. Deben estar listados.
5. **¿Qué pasa si hay un problema?** Un **acuerdo de tratamiento de datos** (*data processing agreement*, DPA), el anexo del contrato que dice qué puede hacer el proveedor con los datos, cómo avisa de una filtración y cómo los devuelve o borra al terminar.

Los registros merecen una advertencia propia. En 2025, en el juicio del New York Times contra OpenAI (capítulo 4), un juez ordenó a la empresa conservar registros de conversaciones que normalmente habría borrado, incluidos los que los usuarios habían eliminado; la orden se levantó meses después para los registros nuevos. Ese mismo año, conversaciones que algunos usuarios habían compartido con un enlace público aparecieron en los resultados de un buscador, y la empresa retiró la opción que lo permitía. Lo que queda registrado puede terminar donde nadie pensaba.

> **Laboratorio interactivo: Qué viaja del ATS al proveedor**
>
> Elige qué envía el ATS al proveedor del filtro (el PDF completo, todos los campos extraídos o solo las cinco variables con un código), cuántos días guarda el proveedor sus registros y si puede entrenar con ellos. Mira qué campos de Camila salen, cuántos datos personales de los 1.000 candidatos quedan guardados afuera y qué le pasa a su puntaje. Fíjate en cuál de las tres opciones el puntaje cambia.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-lab-2

### Práctica (en el navegador): Lee qué hace un asistente con tus conversaciones

Vas a comparar lo que dicen dos proveedores sobre el uso de las conversaciones para entrenar. Solo necesitas el navegador; las páginas son públicas y pueden estar en inglés.

1. Abre la página de ayuda de OpenAI [sobre cómo se usan tus datos para mejorar los modelos](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance). Anota qué planes entrenan por defecto, cuáles no y cómo se desactiva.
2. Busca la excepción: ¿qué pasa con una conversación cuando le das «me gusta» o «no me gusta» a una respuesta?
3. Abre el [centro de privacidad de las aplicaciones de Gemini](https://support.google.com/gemini/answer/13594961) y busca las mismas tres cosas.
4. Si usas otro asistente en el trabajo o en casa, busca su página equivalente y agrégalo a tu comparación.

**Qué observar:** en los dos casos, los planes para personas y los planes para empresas tienen reglas distintas, y la opción de no entrenar suele estar activada o desactivada por defecto según el plan. Aparecen también excepciones que pocos leen, como la retroalimentación que comparte la conversación completa, o revisores humanos que leen una muestra. Las páginas y los nombres de los ajustes cambian con frecuencia: lo que veas puede no coincidir con esta descripción.

## Los derechos de las personas frente a un modelo: acceso, corrección y olvido

Las leyes de protección de datos dan a cada persona derechos sobre sus datos. En América Latina se conocen como **derechos ARCO**: **acceso** (saber qué datos tienen de ti), **rectificación** (corregirlos), **cancelación** (que se borren) y **oposición** (que dejen de usarlos para un fin). El reglamento europeo los llama acceso, rectificación, supresión (el «derecho al olvido») y oposición, y agrega uno muy importante aquí: no ser objeto de una decisión basada **únicamente** en un tratamiento automatizado que te afecte de forma significativa. La ley brasileña (LGPD) y la nueva ley chilena (Ley 21.719) tienen derechos parecidos frente a decisiones automatizadas.

Con un sistema de IA, cada derecho tiene una dificultad nueva:

- **Acceso**: es fácil entregar la hoja de vida y el puntaje; es más difícil decir cómo se calculó, y por eso el capítulo 3 insiste en la explicación.
- **Rectificación**: si el analizador leyó mal la hoja de vida (contó 2 años donde había 4,5), se corrige el campo y se recalcula. Si un modelo de lenguaje inventa algo sobre una persona, corregirlo dentro del modelo no es posible hoy de forma directa; se recurre a filtros de salida.
- **Supresión**: borrar la hoja de vida del ATS y de los registros es un trámite. Borrar su influencia de un modelo ya entrenado es un problema abierto de investigación, el **desaprendizaje automático** (*machine unlearning*); en la práctica, se saca el dato de los conjuntos y se espera a la siguiente versión del modelo.
- **Oposición**: algunas plataformas ofrecen formularios para oponerse a que sus publicaciones se usen para entrenar. Solo sirven hacia adelante.

*Diagrama: **Camila pide sus datos.** Participantes arriba: Camila, la empresa (Inés, como oficial de protección de datos), el ATS y el proveedor. ① Camila pide acceso a sus datos y a la razón del rechazo; ② Inés registra la solicitud y el plazo legal; ③ consulta el ATS: hoja de vida, campos extraídos, puntaje 55 y correo enviado; ④ pide al proveedor lo que guarda de ella y cuánto tiempo; ⑤ el proveedor responde con los registros y su retención; ⑥ Inés responde a Camila con sus datos, la explicación del puntaje y la posibilidad de pedir revisión humana; ⑦ Camila pide corregir un dato o borrar su hoja de vida al cerrar la convocatoria. A la derecha, las fases: pedir, buscar, responder y corregir.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/05-privacidad.html#05-diagrama-4))

En el reclamo de Camila se ve por qué estos derechos importan: ella preguntó «¿alguien leyó mi hoja de vida?». La respuesta honesta era que no, y que su hoja de vida completa, con la razón de sus meses sin empleo, estaba en los servidores de un proveedor sin plazo de borrado. La ley de cada país dice cuánto tiempo tiene la empresa para responder. Lo que la ley no puede hacer es devolver un dato que ya salió.

> **En la práctica.** **Las autoridades ya miran la IA, y los tribunales revisan a las autoridades.** En diciembre de 2024, la autoridad italiana de protección de datos multó a OpenAI con 15 millones de euros por cómo había tratado datos personales para entrenar ChatGPT y por no verificar la edad de los usuarios. En marzo de 2026, un tribunal de Roma anuló la multa, pero no porque las prácticas fueran correctas: decidió que le correspondía a la autoridad de Irlanda, donde la empresa tiene su sede europea. Para una organización de la región, la lección es doble: las autoridades de datos personales ya actúan sobre sistemas de IA, y la pregunta de qué ley y qué autoridad aplican a un proveedor extranjero se resuelve en el contrato y en el inventario, antes del problema.

## La protección de datos a fondo está en Protección de datos

Este capítulo tomó de la protección de datos solo lo que la IA cambia: el modelo que memoriza, el contexto que viaja completo, los registros que duran y los derechos difíciles de cumplir dentro de un modelo. Qué es un dato personal y un dato sensible, el cifrado, las bases legales para tratar datos, la anonimización con k-anonimato y la evaluación de impacto de protección de datos están en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La evaluación de impacto algorítmico del capítulo 8 usa esa evaluación como una de sus piezas.

Para el filtro, la pieza de este capítulo para la evaluación de impacto es el **mapa de datos personales**: la figura 1 completada con cada dato, el lugar donde vive, quién lo ve y cuánto tiempo se queda. Con el mapa en la mano, Inés dejó tres decisiones escritas: el ATS enviará al proveedor solo las cinco variables con el código del candidato; el contrato tendrá un acuerdo de tratamiento de datos con retención máxima y sin entrenamiento con los datos de la empresa; y Gestión Humana no pegará datos de candidatos en asistentes fuera de un caso del inventario.

## La idea clave

Los datos personales entran a un sistema de IA por cuatro puertas: el entrenamiento, las instrucciones, el contexto y los registros. Un modelo puede memorizarlos y devolverlos, un proveedor puede guardarlos y un registro puede durar años. Redactar y seudonimizar ayudan, pero se les escapan cosas. La protección más fuerte es la más simple: minimizar, porque el dato que no se envía no se puede filtrar.

## Pruébate

### Pruébate

- **¿Cuáles son los cuatro lugares donde aparecen datos personales en un sistema de IA?**
  Respuesta: El entrenamiento, las instrucciones que escribe una persona, el contexto que el sistema agrega automáticamente y los registros de entradas y salidas.
- **¿Por qué quitar duplicados del corpus de entrenamiento reduce la memorización?**
  Respuesta: Porque un modelo memoriza sobre todo lo que vio muchas veces; un dato repetido en muchas páginas tiene más probabilidad de quedar guardado tal cual.
- **¿En qué se diferencian la seudonimización y la anonimización ante la ley?**
  Respuesta: La seudonimización reemplaza el identificador por un código que se puede revertir con una tabla o una clave, y sigue siendo dato personal; la anonimización impide identificar a la persona con medios razonables, y si se logra, deja de serlo.
- **¿Por qué el hash de un número de documento no es una buena forma de anonimizarlo?**
  Respuesta: Porque los documentos posibles son pocos y basta calcular la huella de todos para encontrar el original; sin una clave secreta, el seudónimo se revierte en segundos.
- **Nombra tres preguntas que hay que hacerle a un proveedor de IA sobre los datos que se le envían.**
  Respuesta: Si entrena con ellos, cuánto tiempo guarda los registros y dónde se procesan; también quién más los ve (subencargados) y qué dice el acuerdo de tratamiento de datos sobre filtraciones y borrado.
- **¿Por qué es difícil cumplir el derecho de supresión dentro de un modelo ya entrenado?**
  Respuesta: Porque el dato no está guardado como un registro que se pueda borrar, sino repartido en la influencia sobre los parámetros; quitar esa influencia es un problema abierto (desaprendizaje automático), y en la práctica se saca el dato para la siguiente versión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la privacidad diferencial y qué significa el parámetro épsilon (ε)?
   Pista: busca «differential privacy epsilon explained».
2. ¿Qué es el «interés legítimo» como base legal para tratar datos personales y por qué las empresas de IA lo invocan para entrenar con datos publicados en la web?
   Pista: busca «interés legítimo entrenamiento IA EDPB».
3. ¿Qué es el aprendizaje federado (*federated learning*) y cómo permite entrenar un modelo sin juntar los datos en un servidor?
4. ¿Qué son las cláusulas contractuales tipo para transferencias internacionales de datos y qué países de la región tienen las suyas?
   Pista: busca «cláusulas contractuales modelo transferencia internacional» junto con el nombre de tu país.
5. ¿Qué es el reconocimiento de entidades nombradas (*named entity recognition*, NER) y por qué se equivoca con nombres poco comunes o escritos en minúscula?

## Para saber más

### Para saber más

- [Opinión 28/2024 del Comité Europeo de Protección de Datos sobre modelos de IA](https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en) · cuándo un modelo es anónimo, en inglés
- [Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805) · el estudio de 2021 sobre GPT-2, en inglés
- [Scalable Extraction of Training Data from (Production) Language Models](https://arxiv.org/abs/2311.17035) · el estudio de 2023, en inglés
- [Microsoft Presidio](https://microsoft.github.io/presidio/) · herramienta abierta para detectar y redactar datos personales, en inglés
