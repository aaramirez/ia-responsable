# IA responsable

> Sesgo, transparencia, derechos de autor, privacidad, regulación y gobierno de la IA: lo que toda organización que usa o construye IA necesita saber.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/ia-responsable/

---

# Tabla de contenido

*Los 8 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/temario.html.

## Parte 1 · Principios y riesgos

Qué significa una IA responsable y los dos riesgos más estudiados: el sesgo y la opacidad.

### 01. Qué es la IA responsable

Los principios que se repiten en el mundo, los daños reales y quién responde por ellos.

- Daños reales: casos públicos de sistemas que fallaron a las personas
- Los principios comunes: la OCDE, la UNESCO y los marcos de la industria
- Del principio a la práctica: quién hace qué
- Riesgos del uso diario: alucinaciones, dependencia y suplantación
- El caso que recorre el curso: un filtro de hojas de vida

**Laboratorios**

- Clasifica diez casos públicos según el principio que violaron

**La idea clave:** Los principios solo sirven si alguien responde por ellos.

### 02. Sesgo y equidad: de dónde viene y cómo se mide

Datos históricos, variables sustitutas y métricas de equidad que no se pueden cumplir todas a la vez.

- De dónde viene el sesgo: datos históricos, muestras, etiquetas y variables sustitutas
- Métricas de equidad: paridad demográfica, igualdad de oportunidades y calibración por grupo
- Por qué no se pueden cumplir todas a la vez
- Mitigar antes, durante y después del entrenamiento
- Sesgo en los modelos de lenguaje y de imagen
- Auditar un sistema

**Laboratorios**

- Un clasificador con métricas de equidad por grupo: mueve el umbral de cada grupo y mira qué métrica mejora y cuál empeora
- Quita la variable sensible y mira cómo el sesgo vuelve por una variable sustituta

**La idea clave:** Elegir y declarar qué equidad se busca.

### 03. Transparencia y explicabilidad

Decir cuándo hay IA, explicar una decisión y documentar el modelo.

- Transparencia: avisar que hay IA y etiquetar el contenido generado
- Explicabilidad global y de una decisión (SHAP a fondo está en Aprendizaje automático)
- Explicaciones que sirven a la persona afectada
- Tarjetas de modelo y hojas de datos
- Marcas de agua y procedencia del contenido (C2PA)
- El derecho a pedir revisión humana

**Laboratorios**

- Explica una decisión del filtro a la persona rechazada: compara la explicación técnica con una que se entiende
- Completa la tarjeta de modelo del caso y mira qué falta

**La idea clave:** Lo que no se puede explicar no debería decidir sobre personas.

## Parte 2 · Datos y derechos

De dónde salen los datos de un modelo y qué derechos tienen sus dueños.

### 04. Derechos de autor y datos de entrenamiento

Con qué se entrenan los modelos, los litigios abiertos y de quién es lo que la IA genera.

- Con qué se entrenan los modelos: rastreo de la web, licencias y conjuntos públicos
- Uso justo, excepciones de minería de textos y exclusión voluntaria
- Los litigios abiertos entre autores, medios y empresas de IA
- ¿De quién es lo que genera la IA?
- Riesgos al usar IA en una organización: licencias, código y marcas
- Buenas prácticas: fuentes con licencia, registro y revisión

**Laboratorios**

- Caso por caso: decide si cada uso de contenido generado es de riesgo bajo, medio o alto y compara con el criterio explicado

**La idea clave:** Saber de dónde viene cada dato y cada obra.

### 05. Privacidad en los sistemas de IA

Datos personales en el entrenamiento, en el contexto y en los registros.

- Dónde aparecen datos personales: entrenamiento, instrucciones, contexto y registros
- Memorización y extracción de datos de entrenamiento
- Minimizar, anonimizar y redactar
- Lo que se envía a un proveedor externo
- Los derechos de las personas frente a un modelo: acceso, corrección y olvido
- La protección de datos a fondo está en Protección de datos

**Laboratorios**

- Redacta los datos personales de un texto antes de enviarlo al modelo y mira qué se escapa con cada técnica

**La idea clave:** Minimizar: el dato que no se envía no se puede filtrar.

## Parte 3 · Reglas y gobierno

Lo que piden las leyes y cómo una organización lo convierte en práctica diaria.

### 06. Regulación: la Ley de IA europea y el panorama de la región

Clasificación por riesgo, obligaciones y plazos en Europa, y lo que avanza en América Latina.

- Por qué regular la IA y los enfoques: por riesgo, por sector o voluntario
- La Ley de IA europea: usos prohibidos, alto riesgo, transparencia y modelos de propósito general
- Plazos y sanciones
- Estados Unidos y China en pocas palabras
- América Latina: leyes y proyectos en Brasil, Perú, Chile, Colombia y México
- Qué pide la ley a quien usa IA y a quien la construye

**Laboratorios**

- Clasificador de riesgo: describe un uso y mira en qué nivel lo pone la Ley de IA europea y qué obligaciones trae

**La idea clave:** Regulación por niveles de riesgo.

### 07. Gobierno de la IA en una organización

Políticas, inventario de usos, evaluación de riesgos y responsables.

- Por qué una organización necesita gobierno de la IA
- La política de uso aceptable
- El inventario de usos y de modelos
- Evaluar el riesgo de cada uso
- Roles: comité, dueños de cada caso y revisión independiente
- Normas y marcos: ISO/IEC 42001 y el marco de gestión de riesgos del NIST
- Riesgos en los contratos con proveedores de IA (cómo elegir proveedor está en IA en la empresa)
- La ruta de adopción y el modelo operativo (centro de excelencia, campeones por área) están en IA en la empresa

**Laboratorios**

- Arma el inventario: registra cinco usos de IA de una empresa ficticia y mira cuáles necesitan revisión
- Una matriz de riesgo: mueve probabilidad e impacto y mira qué controles se exigen

**La idea clave:** Inventario, riesgo y dueño para cada uso.

### 08. Evaluación de impacto: el caso completo

Aplicar todo el curso al filtro de hojas de vida antes de ponerlo en marcha.

- Qué es una evaluación de impacto algorítmico
- Describir el sistema, las personas afectadas y los datos
- Revisar sesgo, transparencia, derechos y privacidad
- Decidir: seguir, cambiar o no hacerlo
- Vigilar después del lanzamiento
- Llevarlo a otros casos de la organización

**Laboratorios**

- Completa la evaluación de impacto del caso paso a paso y mira la recomendación final según tus respuestas

**La idea clave:** Evaluar antes de lanzar, y vigilar después.

---

# Qué es la IA responsable

*Un sistema de IA puede rechazar a una candidata, negar un subsidio o inventar una ley sin que nadie lo haya querido. Este capítulo recorre daños reales, los principios que el mundo acordó para evitarlos y la pregunta que los vuelve útiles: quién responde. Al final conoces el filtro de hojas de vida que el curso entero va a evaluar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/01-que-es.html.

## Daños reales: casos públicos de sistemas que fallaron a las personas

En 2018, la agencia Reuters contó que Amazon había desarmado una herramienta interna que puntuaba hojas de vida. El sistema había aprendido de diez años de contrataciones, en su mayoría de hombres, y bajaba el puntaje a las hojas de vida que decían «capitana del club de ajedrez *femenino*» o que venían de universidades para mujeres. Nadie escribió una regla contra las mujeres. El sistema la encontró solo, en los datos.

Ese es el tipo de daño del que trata este curso. La **inteligencia artificial** (*artificial intelligence*, IA) es el conjunto de técnicas con las que una computadora aprende patrones de los datos y los usa para predecir, clasificar, recomendar o generar contenido. Cuando una de esas predicciones decide algo sobre una persona (un empleo, un crédito, una fianza, un diagnóstico), un error deja de ser un número en un informe y pasa a ser una vida.

> **Imagínalo así.** **Un sistema de IA es como un aprendiz que nunca hace preguntas.** Lo pones a mirar cómo trabajó la oficina durante diez años y copia todo: lo bueno, los atajos y los prejuicios. Si la oficina casi nunca contrató mujeres, el aprendiz concluye que eso es lo correcto, y lo aplica mil veces al día, rápido y sin dudar. La **IA responsable** (*responsible AI*) es el conjunto de prácticas para revisar qué aprendió ese aprendiz, explicar lo que hace y decidir quién lo corrige.

Los casos públicos se repiten con pocas variaciones. Estos son algunos de los más estudiados:

| Año | Caso | Qué pasó |
|---|---|---|
| 2016 | COMPAS, Estados Unidos | Un análisis de ProPublica encontró que el puntaje de riesgo de reincidencia marcaba como «alto riesgo» a personas negras que no reincidían casi el doble de veces que a personas blancas. |
| 2019 | Algoritmo de salud, Estados Unidos | Un estudio en la revista *Science* mostró que un sistema usaba el gasto médico pasado como señal de necesidad; como se gastaba menos en pacientes negros, los daba por más sanos de lo que estaban. |
| 2020 | Reconocimiento facial, Detroit | La policía arrestó a Robert Williams por una coincidencia equivocada de un sistema de reconocimiento facial. Nadie revisó la foto con atención antes de actuar. |
| 2021 | Subsidios para el cuidado infantil, Países Bajos | Un modelo de riesgo y reglas automáticas marcaron como sospechosas de fraude a miles de familias, muchas con doble nacionalidad. El gobierno renunció en enero de 2021. |
| 2023 | Robodebt, Australia | Un cálculo automático de deudas por promedios de ingresos cobró de más a cientos de miles de personas entre 2016 y 2019. En 2023, una comisión real lo llamó «torpe y cruel», ni justo ni legal. |

Fíjate en lo que tienen en común. En casi ningún caso la tecnología «se rompió»: hizo exactamente lo que le pidieron con los datos que le dieron. Falló todo lo de alrededor: qué datos se usaron, quién revisó los resultados, quién podía reclamar y quién tenía que responder.

### Práctica (en el navegador): Busca incidentes reales en la AI Incident Database

La **AI Incident Database** (base de datos de incidentes de IA) es un registro público y gratuito de casos en los que un sistema de IA causó o casi causó un daño. No necesitas cuenta.

1. Abre [incidentdatabase.ai/apps/discover](https://incidentdatabase.ai/apps/discover/) y escribe en el buscador `resume screening` (filtrado de hojas de vida). Luego prueba con `hiring` (contratación).
2. Abre dos incidentes. En cada uno anota la fecha, quién usaba el sistema (*deployer*), quién lo hizo (*developer*) y quién salió perjudicado (*harmed parties*).
3. Busca después un incidente de tu sector (por ejemplo `bank`, `telecom` o `insurance`) y anota lo mismo.

**Qué observar:** cada incidente separa a quien construyó el sistema de quien lo usó y de quien sufrió el daño. Casi nunca son la misma organización. Esa separación es la que hace difícil saber quién responde, y es el tema de la sección «Del principio a la práctica».

## Los principios comunes: la OCDE, la UNESCO y los marcos de la industria

Después de casos como esos, gobiernos, organismos internacionales y empresas escribieron listas de principios. Hay cientos de documentos, pero dicen casi lo mismo con palabras distintas. Dos son la referencia mundial.

Los **Principios de IA de la OCDE** (Organización para la Cooperación y el Desarrollo Económicos, *OECD*) se aprobaron en 2019 y se actualizaron en mayo de 2024. Son cinco principios basados en valores: crecimiento inclusivo y bienestar; respeto de los derechos humanos, incluidas la equidad y la privacidad; transparencia y explicabilidad; robustez, seguridad y protección; y **rendición de cuentas** (*accountability*), es decir, que alguien responda por el funcionamiento del sistema. Los adoptaron los países miembros, entre ellos Chile, Colombia, Costa Rica y México, y también se adhirieron países que no son miembros, como Argentina, Brasil y Perú.

La **Recomendación sobre la Ética de la IA de la UNESCO** (Organización de las Naciones Unidas para la Educación, la Ciencia y la Cultura) la adoptaron sus 193 Estados miembros en noviembre de 2021. Tiene cuatro valores y diez principios, entre ellos proporcionalidad, privacidad, supervisión y decisión humanas, transparencia, equidad y sostenibilidad. Su aporte propio es bajar los principios a áreas de política pública: educación, trabajo, salud, medio ambiente y género.

Las empresas que construyen IA publicaron los suyos. Microsoft resume su estándar de IA responsable en seis principios (equidad, confiabilidad y seguridad, privacidad y seguridad, inclusión, transparencia y rendición de cuentas). Google publicó sus principios en 2018 y los reescribió en febrero de 2025. Y el **Marco de gestión de riesgos de la IA del NIST** (*AI Risk Management Framework*, del Instituto Nacional de Estándares y Tecnología de Estados Unidos) describe siete características de un sistema digno de confianza que encajan con las mismas ideas.

*Diagrama: **Cuatro marcos, seis principios comunes.** Cada fila es un principio que este curso usa como lista de revisión y cada columna, un marco. Un círculo lleno indica que el marco lo nombra como principio propio; uno vacío, que aparece dentro de otro principio más amplio. A la derecha, el capítulo del curso que trabaja cada principio con el filtro de hojas de vida. La seguridad técnica de las aplicaciones se trata en otro curso del sitio.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/01-que-es.html#01-diagrama-1))

Para no perderse en las listas, el curso usa seis principios que aparecen, con un nombre u otro, en todos los marcos:

1. **Equidad** (*fairness*): el sistema no trata peor a un grupo de personas sin una razón legítima.
2. **Transparencia y explicabilidad** (*transparency and explainability*): las personas saben que hay IA y pueden entender por qué decidió lo que decidió.
3. **Privacidad y datos**: se usan solo los datos necesarios, con permiso, y respetando los derechos de sus dueños, incluidos los de autor.
4. **Seguridad y robustez** (*safety, security and robustness*): el sistema funciona como se espera, también cuando alguien intenta engañarlo.
5. **Supervisión humana** (*human oversight*): una persona puede revisar, corregir o detener la decisión.
6. **Rendición de cuentas**: hay alguien con nombre y cargo que responde por el sistema y por sus daños.

### Práctica (en el navegador): Compara los principios de la OCDE y de la UNESCO

Lee las dos fuentes originales, que son públicas y gratuitas (la de la OCDE está en inglés y la de la UNESCO, en español), y arma una tabla corta.

1. Abre la página de los [Principios de IA de la OCDE](https://oecd.ai/en/ai-principles) y anota los cinco principios basados en valores.
2. Abre la [Recomendación de la UNESCO](https://www.unesco.org/es/artificial-intelligence/recommendation-ethics) y anota sus diez principios.
3. En una tabla, pon en filas los seis principios del curso y marca en qué principio de cada fuente aparece. Señala lo que una fuente tiene y la otra no.

**Qué observar:** las dos coinciden en casi todo, pero la UNESCO separa temas que la OCDE agrupa (por ejemplo, la supervisión humana y la sostenibilidad), y la OCDE pone la rendición de cuentas como principio propio desde el inicio. Ninguna de las dos dice cómo cumplirlos: son el qué, no el cómo.

## Del principio a la práctica: quién hace qué

Un principio sin dueño es un adorno. «El sistema debe ser equitativo» no le dice a nadie qué hacer el lunes. Para que sirva hay que convertirlo en tareas concretas y asignar cada una a una persona: medir las tasas de selección por grupo antes de comprar, avisar a los candidatos que hay IA, revisar los casos cerca del umbral, responder un reclamo en diez días.

> **Imagínalo así.** **Piensa en la seguridad de un edificio.** Todos están de acuerdo en que «el edificio debe ser seguro». Pero el principio solo funciona porque alguien diseñó las salidas de emergencia, alguien revisa los extintores cada mes, alguien firma el permiso de ocupación y alguien responde si un día no abren las puertas. Con la IA pasa igual: el principio es la idea compartida y la práctica es la lista de revisiones, cada una con su responsable.

En un sistema de IA participan al menos cuatro actores. El **proveedor** (*provider*) construye el sistema o el modelo y lo vende. El **responsable del despliegue** (*deployer*) es la organización que lo compra y lo usa en su trabajo; en el caso de este curso, la empresa que contrata personal. Las **personas afectadas** (*affected persons*) reciben la decisión sin haber elegido el sistema. Y los **supervisores externos** (reguladores, auditores, tribunales) revisan desde fuera. La Ley de IA europea usa justamente las palabras proveedor y responsable del despliegue, y le da obligaciones distintas a cada uno; el capítulo 6 las detalla. Nada de esto es asesoría legal: es el mapa para saber a quién preguntarle qué.

*Diagrama: **La vida de un sistema de IA y quién responde en cada etapa.** Las etapas van de izquierda a derecha: diseñar, reunir datos, entrenar, probar, desplegar, usar y vigilar. Debajo de cada una, las franjas marcan qué actor es el responsable principal: el proveedor en las primeras etapas, la organización que lo usa en las últimas, y la prueba como punto de encuentro de los dos. La persona afectada aparece en el uso y vuelve a entrar con su reclamo, que es la flecha de regreso hacia la vigilancia y el diseño.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/01-que-es.html#01-diagrama-2))

El error más común es suponer que la responsabilidad se compra junto con el sistema. Una empresa que usa un filtro de hojas de vida de un proveedor sigue siendo la que rechaza a los candidatos. Si el filtro discrimina, el reclamo llega a ella, no al proveedor. Por eso la organización necesita saber qué preguntarle al proveedor antes de comprar y qué revisar ella misma después.

> **En la práctica.** **Tres preguntas antes de usar un sistema que decide sobre personas.** ¿Quién es el dueño del caso en la organización, con nombre y cargo? ¿Qué pasa cuando alguien reclama: a quién le llega, en cuántos días se responde y quién puede cambiar la decisión? ¿Qué se mide cada mes para saber que el sistema sigue funcionando bien? Si alguna de las tres no tiene respuesta, el sistema no está listo, aunque la tecnología funcione.

En el laboratorio, cada tarea del ciclo de vida del filtro de hojas de vida espera a su responsable. Asígnalas y mira cuáles quedan sin dueño.

> **Laboratorio interactivo: ¿Quién responde por cada tarea?**
>
> Ocho tareas del filtro de hojas de vida y cinco posibles responsables. Elige el responsable principal de cada tarea. La tabla de abajo cuenta cuántas tareas carga cada uno y cuáles quedan «sin dueño». Pulsa «Revisar» para comparar con una asignación razonable y leer por qué.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/01-que-es.html#01-lab-2

## Riesgos del uso diario: alucinaciones, dependencia y suplantación

Los daños de la sección anterior vienen de sistemas que deciden sobre personas. Hay otra familia de riesgos que está en el escritorio de cualquier empleado desde que existen los asistentes de IA generativa: los **modelos de lenguaje grandes** (*large language models*, LLM), programas entrenados con enormes cantidades de texto para continuar una conversación. No hace falta construir nada para correr estos riesgos; basta con usarlos.

La **alucinación** (*hallucination*) es una respuesta que suena segura y está inventada. Un modelo de lenguaje predice qué palabras siguen, no consulta una base de hechos, así que puede citar una ley que no existe con número y fecha. En 2023, en el caso *Mata contra Avianca*, un juez de Nueva York sancionó a dos abogados que presentaron un escrito con seis sentencias inventadas por ChatGPT. En 2024, un tribunal de Canadá obligó a Air Canada a pagarle a un pasajero el descuento que su asistente virtual le prometió con una política equivocada; la aerolínea alegó que el asistente era «responsable de sus propias acciones», y el tribunal le respondió que la empresa responde por todo lo que dice su sitio web.

> **Imagínalo así.** **La dependencia es como el piloto automático del carro.** Funciona tan bien en la autopista que dejas de mirar la vía. El día que falla, tardas en reaccionar porque ya no estabas atento. Con la IA pasa lo mismo: mientras más acierta, menos revisamos, y los errores pasan justo cuando dejamos de buscarlos.

Ese fenómeno tiene nombre: **sesgo de automatización** (*automation bias*), la tendencia a aceptar la sugerencia de una máquina aunque haya señales de que está mal. Es lo que pasó con la foto de Robert Williams y es lo que puede pasar con un filtro de hojas de vida: si el sistema dice 55, nadie abre la hoja de vida para ver por qué. Por eso la supervisión humana no es poner a alguien a firmar, sino darle tiempo, información y autoridad para decir que no.

El tercer riesgo es la **suplantación** (*impersonation*): usar IA para hacerse pasar por otra persona. Los **ultrafalsos** (*deepfakes*) son videos, audios o imágenes generados para parecer reales. En 2024, un empleado de finanzas de la oficina de Hong Kong de la firma de ingeniería Arup transfirió unos 25 millones de dólares después de una videollamada en la que el director financiero y varios colegas eran ultrafalsos. Ninguna computadora fue hackeada: se engañó a una persona.

Los tres riesgos se controlan con hábitos y reglas, no con un producto: verificar en la fuente original cualquier dato que llegue a un cliente, un juez o un contrato; no pegar datos confidenciales en herramientas no aprobadas; y confirmar por un segundo canal (una llamada al número de siempre) cualquier pedido urgente de dinero. Cómo una organización escribe esas reglas en una política de uso, como herramienta de adopción, está en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); la seguridad técnica de una aplicación con IA, en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

Ya tienes los principios y los casos. El laboratorio te pide unirlos: diez casos públicos, cada uno con el principio que más claramente se rompió.

> **Laboratorio interactivo: Clasifica diez casos públicos según el principio que violaron**
>
> Lee cada caso y elige el principio que más claramente se rompió. Muchos casos tocan varios principios; se acepta también el segundo más claro. El gráfico de abajo cuenta tus respuestas por principio. Pulsa «Revisar» para ver cuáles acertaste y por qué.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/01-que-es.html#01-lab-1

## El caso que recorre el curso: un filtro de hojas de vida

Para que cada idea tenga un ejemplo concreto, el curso entero evalúa un solo sistema. La empresa es la misma **empresa de servicios ficticia** de [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html): vende un servicio por suscripción a hogares y pequeños negocios, tiene 800 empleados y 90 agentes de atención al cliente. Todos los datos, nombres y cifras del caso son inventados.

En septiembre de 2026, la empresa abrió una convocatoria para **30 puestos de agente de atención**, para cubrir la rotación y un nuevo canal de chat. Llegaron 1.000 hojas de vida en tres semanas. Para no leerlas una por una, Gestión Humana activó un módulo de su **sistema de seguimiento de candidatos** (*applicant tracking system*, ATS), el programa donde llegan y se ordenan las postulaciones. El módulo lo vende un proveedor de software de recursos humanos y en la empresa todos le dicen «el filtro».

*Diagrama: **Cómo funciona el filtro de hojas de vida.** De izquierda a derecha: la hoja de vida llega al ATS; un **analizador** (*parser*) la convierte en cinco variables; el modelo del proveedor calcula un puntaje de 0 a 100; el umbral de 60 divide en dos caminos: entrevista o correo de rechazo automático. Las etiquetas de color marcan dónde mira cada capítulo: los datos y su privacidad, el modelo y su sesgo, la explicación del puntaje, la regla del umbral y la persona que recibe el correo.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/01-que-es.html#01-diagrama-3))

El filtro hace tres cosas. Primero, el analizador lee el PDF y extrae cinco variables: años de experiencia en atención al cliente, resultado de una prueba escrita de redacción y atención (de 0 a 100), nivel de estudios (bachiller, técnico o universitario), coincidencia de la hoja de vida con las palabras del aviso (de 0 a 100) y meses sin empleo en los últimos cinco años. Segundo, un **modelo** (*model*) que el proveedor entrenó con decisiones de contratación de otras empresas combina esas variables en un **puntaje** (*score*) de 0 a 100. Tercero, una regla de **umbral** (*threshold*): con 60 o más, la persona pasa a entrevista; con menos, recibe un correo automático de rechazo. El filtro no recibe el sexo ni la edad. El proveedor lo repite en su folleto como garantía de que no discrimina.

Los números de la convocatoria piloto se usan en todo el curso:

| Dato del caso | Valor |
|---|---|
| Convocatoria | 30 puestos de agente de atención, septiembre de 2026 |
| Hojas de vida | 1.000, generadas con la semilla 2026: 488 de mujeres y 512 de hombres |
| Variables | experiencia, prueba escrita, estudios, coincidencia con el aviso y meses sin empleo |
| Regla | puntaje de 0 a 100; pasa a entrevista con 60 o más |
| Resultado | 380 pasan a entrevista y 620 reciben el rechazo automático |
| Candidata | Camila Ríos (C-0735): 4,5 años de experiencia, 85 en la prueba, técnica, 19 meses sin empleo; puntaje 55 |

Camila es la persona afectada que el curso no pierde de vista. Tiene más experiencia que muchos de los que pasaron y uno de los mejores resultados en la prueba escrita. Estuvo 19 meses sin empleo porque cuidó a su hijo recién nacido. Recibió el correo de rechazo un domingo a las tres de la mañana y le escribió a la empresa: «¿Por qué me rechazaron? ¿Alguien leyó mi hoja de vida?».

Su pregunta cayó en el escritorio de **Patricia**, la jefa de selección de Gestión Humana, que había activado el filtro. Patricia no supo qué contestar: el proveedor no explica cómo pesa cada variable. Le pidió ayuda a **Rodrigo**, el analista de datos del área de sistemas que integró el filtro con el ATS, y a **Inés**, la oficial de cumplimiento y protección de datos. La **directora de operaciones**, que necesitaba a los 30 agentes antes de diciembre, tomó la decisión del caso: el filtro queda pausado hasta evaluarlo, y la convocatoria de enero de 2027 se hace con él solo si pasa esa evaluación.

Esa evaluación es el curso. Cada capítulo le agrega una pieza, y el capítulo 8 junta todas en una evaluación de impacto con su recomendación final.

*Diagrama: **La ruta del curso.** Cada fila es un capítulo, con el color de su tema: sesgo en ámbar, transparencia en azul, datos y derechos en verde, regulación en violeta y gobierno en magenta. La columna del centro dice qué le pasa al filtro de hojas de vida en ese capítulo y la de la derecha, la pieza que aporta a la evaluación de impacto; las líneas de la derecha muestran cómo todas llegan al capítulo 8. Abajo, en rojo, la persona afectada, que acompaña a todos los capítulos. Usa esta figura para ubicarte en cualquier momento del curso.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/01-que-es.html#01-diagrama-4))

> **Un caso real.** **Un filtro que se audita por ley.** Desde julio de 2023, la Ley Local 144 de la ciudad de Nueva York exige que cualquier herramienta automatizada que ayude a decidir contrataciones pase cada año por una auditoría de sesgo independiente, que el resumen se publique en el sitio web del empleador y que los candidatos sean avisados de que se usa. La auditoría calcula la tasa de selección de cada grupo y la compara con la del grupo más favorecido. Es exactamente la medición que el capítulo 2 hace con el filtro, y muestra que la idea de este curso ya es una obligación en algunos lugares.

## La idea clave

Los principios de la IA responsable son casi los mismos en todo el mundo: equidad, transparencia, privacidad, seguridad, supervisión humana y rendición de cuentas. Los daños reales no vinieron de que faltaran principios, sino de que nadie respondía por ellos. Un principio sirve cuando se convierte en una tarea con dueño, una medición y un camino para reclamar. **Los principios solo sirven si alguien responde por ellos.**

## Pruébate

### Pruébate

- **¿Por qué el filtro de Amazon discriminaba a las mujeres si nadie le dio una regla contra ellas?**
  Respuesta: Porque aprendió de diez años de contrataciones en su mayoría de hombres y encontró en las hojas de vida señales asociadas a las mujeres, como la palabra «femenino», que en esos datos se relacionaban con no ser contratada.
- **Una empresa compra un filtro a un proveedor y el filtro discrimina. ¿Quién responde ante la candidata rechazada?**
  Respuesta: La empresa que lo usa, porque es la que toma la decisión de contratar o no. Puede reclamarle al proveedor, pero la responsabilidad frente a la candidata no se compra junto con el sistema.
- **¿Qué es el sesgo de automatización y en qué caso del capítulo aparece?**
  Respuesta: Es la tendencia a aceptar lo que sugiere la máquina sin revisarlo. Aparece en el arresto de Robert Williams, donde una coincidencia de reconocimiento facial se tomó como prueba sin revisarla bien.
- **¿Qué tienen en común los principios de la OCDE, la UNESCO y los marcos de la industria?**
  Respuesta: Coinciden en seis ideas: equidad, transparencia y explicabilidad, privacidad, seguridad y robustez, supervisión humana y rendición de cuentas. Cambian los nombres y cómo las agrupan, y ninguno dice por sí solo cómo cumplirlas.
- **¿Qué decidió la directora de operaciones después del reclamo de Camila, y por qué es un ejemplo del patrón del capítulo?**
  Respuesta: Pausó el filtro y condicionó su uso en enero de 2027 a una evaluación. Es asumir la responsabilidad: alguien con autoridad decide qué pasa con el sistema y exige que se revise antes de seguir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la Alianza Global sobre la Inteligencia Artificial (GPAI) y qué relación tiene hoy con la OCDE?
   Pista: busca «GPAI OECD integrated partnership».
2. ¿Qué es el Proceso de Hiroshima del G7 sobre IA y qué le pide a quienes desarrollan los modelos más avanzados?
3. ¿Cómo convierte un analizador de hojas de vida un PDF en campos estructurados, y por qué falla con tablas, columnas o fotos?
   Pista: busca «resume parsing» y «ATS friendly resume».
4. ¿Cómo miden las pruebas públicas del NIST los errores de los sistemas de reconocimiento facial según el grupo demográfico?
   Pista: busca «NIST FRTE demographic effects».
5. ¿Qué es la Metodología de Evaluación del Estadio de Preparación (RAM) de la UNESCO y qué países de la región la aplicaron?

## Para saber más

### Para saber más

- [Principios de IA de la OCDE](https://oecd.ai/en/ai-principles) · texto oficial, en inglés
- [Recomendación sobre la Ética de la Inteligencia Artificial, UNESCO](https://www.unesco.org/es/artificial-intelligence/recommendation-ethics) · texto oficial, en español
- [AI Incident Database](https://incidentdatabase.ai/) · registro público de incidentes, en inglés
- [Marco de gestión de riesgos de la IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · marco voluntario, en inglés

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

---

# Regulación: la Ley de IA europea y el panorama de la región

*El filtro de hojas de vida no es un uso cualquiera: para la Ley de IA europea y para el reglamento peruano, decidir quién llega a una entrevista es un uso de alto riesgo. Este capítulo explica cómo las leyes clasifican la IA por niveles, qué obligaciones trae cada nivel, desde cuándo aplican y en qué va la región, con la fecha y la fuente de cada dato.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/06-regulacion.html.

Patricia, la jefa de selección, hizo la pregunta que cualquiera haría después del reclamo de Camila: «¿Esto que hicimos es legal?». Inés, la oficial de cumplimiento, no le dio un sí ni un no. Le dio un método: primero, qué tipo de uso es el filtro según las leyes que podrían aplicar; después, qué obligaciones trae ese tipo de uso y desde cuándo; y al final, quién en la empresa debe cumplir cada una.

Este capítulo sigue ese método. Antes de empezar, una advertencia que vale para todo el capítulo: **esto no es asesoría legal**. Es un mapa para entender cómo piensan las leyes de IA y para saber qué preguntarle a un abogado. Las leyes de IA cambian rápido, así que cada dato lleva su fecha («a noviembre de 2026») y un enlace a la fuente oficial, para que puedas comprobar si sigue vigente cuando lo leas.

## Por qué regular la IA y los enfoques: por riesgo, por sector o voluntario

La IA no llegó a un vacío legal: las leyes contra la discriminación laboral, de protección de datos y del consumidor ya se aplicaban a un filtro de hojas de vida. Lo que no resolvían bien era lo nuevo: sistemas que deciden a escala, que nadie explica del todo y que cambian al reentrenarse.

> **Imagínalo así.** **Piensa en cómo se regulan los vehículos.** Una bicicleta no necesita licencia; un carro particular, sí; un camión de carga, una licencia especial; y un camión con materiales peligrosos, además, permisos, rutas autorizadas e inspecciones. Nadie regula «las ruedas»: se regula según el daño que puede causar cada vehículo. Las leyes de IA más recientes hacen lo mismo: no regulan la tecnología, regulan el uso, y le piden más a lo que puede hacer más daño.

En el mundo hay tres enfoques, y muchos países mezclan los tres:

- **Por niveles de riesgo** (*risk-based approach*): una ley general, para todos los sectores, que clasifica los usos de IA según el daño que pueden causar y le pone más obligaciones a los niveles más altos. Es el enfoque de la Unión Europea, del reglamento peruano y de los proyectos de Brasil y Chile.
- **Por sector** (*sectoral approach*): sin ley general; cada regulador aplica sus propias reglas a la IA de su sector (el de salud a los dispositivos médicos, el financiero al crédito, el laboral a la contratación). Es, en gran parte, el camino de Estados Unidos.
- **Voluntario o por principios** (*soft law*): guías, principios y normas técnicas que las organizaciones adoptan por decisión propia, como los principios de la OCDE del capítulo 1 o el marco del NIST que verás en el capítulo 7. No traen multas, pero suelen ser el primer paso y el lenguaje que después usan las leyes.

*Diagrama: **Tres maneras de regular la IA.** Cada columna es un enfoque: por niveles de riesgo, por sector y voluntario. Las filas responden lo mismo para los tres: quién pone las reglas, a qué se aplican, qué pasa si no se cumplen y un ejemplo real. Abajo, el filtro de hojas de vida en cada enfoque: una ley general lo clasifica como alto riesgo; un regulador laboral le aplica la ley contra la discriminación; un marco voluntario le pide a la empresa que lo evalúe por su cuenta.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-diagrama-1))

## La Ley de IA europea: usos prohibidos, alto riesgo, transparencia y modelos de propósito general

La **Ley de IA europea** es el nombre corto del [Reglamento (UE) 2024/1689](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689), conocido en inglés como *AI Act*. Es la primera ley general de IA de un bloque grande de países, entró en vigor el 1 de agosto de 2024 y se aplica por etapas. Como es un reglamento europeo, vale igual en los 27 países de la Unión sin que cada uno tenga que copiarlo en una ley propia.

Le importa a una empresa latinoamericana por dos razones. La primera, legal: se aplica también a proveedores y usuarios de fuera de la Unión cuando lo que produce el sistema se usa dentro de ella (artículo 2). La segunda, práctica: sus categorías y su vocabulario se están copiando en las leyes y proyectos de la región, como verás más abajo.

La ley distingue dos papeles que el capítulo 1 ya presentó. El **proveedor** (*provider*) es quien desarrolla el sistema y lo pone en el mercado con su nombre; en el caso del curso, la empresa de software que vende el módulo del ATS. El **responsable del despliegue** (*deployer*) es quien lo usa bajo su autoridad en su trabajo: la empresa ficticia, que filtra a sus candidatos con él.

### Cuatro niveles

La ley ordena los sistemas de IA en una pirámide. Arriba, lo prohibido; abajo, la gran mayoría de los usos, que no tienen obligaciones nuevas.

*Diagrama: **La pirámide de riesgo de la Ley de IA europea.** De arriba hacia abajo: riesgo inaceptable (prohibido), alto riesgo (permitido con requisitos), riesgo de transparencia (permitido avisando) y riesgo mínimo (sin obligaciones nuevas). A la derecha de cada nivel, ejemplos y el artículo que lo regula. Al costado, aparte de la pirámide, los modelos de propósito general, que tienen sus propias reglas porque sirven para muchos usos a la vez. La marca violeta señala dónde cae el filtro de hojas de vida: alto riesgo, en el Anexo III.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-diagrama-2))

1. **Riesgo inaceptable: prohibido** (artículo 5). Usos contrarios a los derechos fundamentales, sin excepción por buena intención. Entre ellos: manipular con técnicas engañosas o aprovechar la vulnerabilidad de las personas; la **puntuación social** (*social scoring*), calificar a las personas por su conducta para tratarlas peor en otro ámbito; predecir delitos solo por el perfil; armar bases de rostros recogidos en masa de Internet; **reconocer emociones en el trabajo y en la escuela**, salvo por razones médicas o de seguridad; deducir de la biometría la raza, la religión o la orientación sexual; y la identificación biométrica «en tiempo real» en espacios públicos por la policía, salvo excepciones acotadas.
2. **Alto riesgo: permitido con requisitos** (artículo 6 y anexos I y III). Hay dos familias. La primera, la IA que es componente de seguridad de productos que ya tienen reglas europeas (máquinas, juguetes, ascensores, dispositivos médicos), listados en el Anexo I. La segunda, los usos en ocho ámbitos sensibles del Anexo III: biometría, infraestructura crítica, educación, **empleo**, acceso a servicios esenciales (como el crédito o los seguros de salud y de vida), aplicación de la ley, migración y justicia.
3. **Riesgo de transparencia: permitido avisando** (artículo 50). Un asistente que conversa con personas debe decir que es una IA; el contenido sintético (texto, audio, imagen o video generados) debe llevar una marca legible por máquina; y quien publique un ultrafalso (*deepfake*) debe decir que lo es.
4. **Riesgo mínimo**: el resto, como un filtro de correo no deseado o la IA de un videojuego. Sin obligaciones nuevas, aunque la ley anima a adoptar códigos de conducta voluntarios.

El filtro de la empresa ficticia cae en el nivel dos sin discusión. El punto 4 del Anexo III nombra textualmente los sistemas destinados a la contratación o selección de personas, «en particular para publicar anuncios de empleo específicos, analizar y filtrar las solicitudes de empleo y evaluar a los candidatos». Analizar y filtrar solicitudes es exactamente lo que hace el filtro.

La ley trae una salida estrecha: un sistema del Anexo III no se considera de alto riesgo si solo hace una tarea de procedimiento limitada o preparatoria y no influye de forma importante en la decisión (artículo 6, apartado 3). Pero esa salida no aplica nunca cuando el sistema elabora perfiles de personas, y un puntaje que ordena candidatos es un perfil. El filtro no puede usarla.

> **Imagínalo así.** **Un sistema de alto riesgo se parece a un ascensor.** Antes de instalarlo, el fabricante demuestra que cumple las normas, lo documenta y le pone una placa. El edificio que lo usa lo mantiene, lleva un registro de revisiones, no lo sobrecarga y lo detiene si algo suena raro. Y si falla, hay un procedimiento para reportarlo. Los dos responden, cada uno por su parte.

### Qué exige el alto riesgo

Al proveedor, la ley le exige (artículos 9 a 17) gestionar los riesgos, examinar los datos en busca de sesgos, documentar, guardar registros automáticos de eventos (*logs*), diseñar para la supervisión humana y pasar una **evaluación de la conformidad** (*conformity assessment*) antes de vender, con marcado CE y registro en una base de datos de la Unión. Al responsable del despliegue le pide menos, pero lo suyo no se delega (artículo 26): usar el sistema según las instrucciones, asignar la supervisión humana a personas con formación y autoridad, conservar los registros al menos seis meses e **informar a los representantes de los trabajadores** antes de usarlo en el lugar de trabajo. La última sección del capítulo pone las dos listas lado a lado. Además, la persona afectada por una decisión basada en un sistema de alto riesgo del Anexo III tiene derecho a recibir una explicación clara del papel que tuvo el sistema (artículo 86). Ese es, con nombre legal, el derecho que Camila estaba pidiendo.

### Los modelos de propósito general

Un **modelo de IA de propósito general** (*general-purpose AI model*, GPAI) es un modelo entrenado con muchos datos que sirve para tareas muy distintas, como los modelos de lenguaje detrás de los asistentes de IA. La ley no los clasifica en la pirámide, porque el mismo modelo puede terminar en un chat de recetas o en un filtro de hojas de vida. A sus proveedores les pide documentación técnica, información para quienes construyen encima, una política para respetar los derechos de autor y un resumen público de los datos de entrenamiento (capítulo 4). A los modelos más potentes, los de **riesgo sistémico** (*systemic risk*), les suma evaluaciones, pruebas adversarias, reporte de incidentes graves y ciberseguridad.

> **Laboratorio interactivo: Clasificador de riesgo de la Ley de IA europea**
>
> Elige un uso de la lista o arma el tuyo con los controles: el ámbito, si elabora perfiles de personas, si conversa con ellas o genera contenido, y tu papel. La pirámide se enciende en el nivel que corresponde y abajo aparecen las obligaciones y la fecha desde la que aplican, a noviembre de 2026. Empieza por el filtro de hojas de vida y luego prueba el detector de emociones en entrevistas.
>
> Simplificado con fines didácticos, a noviembre de 2026. No es asesoría legal: la clasificación real depende del texto completo del reglamento y de los detalles del caso.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-lab-1

### Práctica (en el navegador): Pasa el filtro por el verificador oficial de la Comisión

La Comisión Europea publica un **verificador de cumplimiento** (*Compliance Checker*) gratuito y sin registro, todavía en versión de prueba. Vas a responderlo como si fueras la empresa ficticia. Está en inglés.

1. Abre el [AI Act Compliance Checker](https://ai-act-service-desk.ec.europa.eu/en/eu-ai-act-compliance-checker) del servicio de ayuda de la Ley de IA.
2. Responde como responsable del despliegue (*deployer*) de un sistema de IA usado para filtrar solicitudes de empleo dentro de la Unión.
3. Anota el nivel que te da, la lista de obligaciones y los artículos que cita.
4. Vuelve a empezar y responde como el proveedor del módulo. Compara las dos listas.

**Qué observar:** como responsable del despliegue te salen menos obligaciones que como proveedor, pero no cero: supervisión humana, registros, información a los trabajadores y a los candidatos. Fíjate si el verificador ya muestra las fechas nuevas de diciembre de 2027 que trajo la modificación de 2026; es una herramienta en versión de prueba y puede ir atrasada respecto del texto legal. Por eso la fuente que manda es siempre el reglamento publicado.

## Plazos y sanciones

La ley no se aplicó de un día para otro. Y en 2026 cambió su calendario. En noviembre de 2025, la Comisión propuso un paquete de simplificación digital, conocido como **ómnibus digital** (*Digital Omnibus*), que incluía un reglamento para modificar la Ley de IA. El Parlamento y el Consejo lo aprobaron como **Reglamento (UE) 2026/1744**, publicado en el Diario Oficial el 24 de julio de 2026 y [en vigor desde el 27 de julio de 2026](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai). Su cambio principal: aplaza las reglas de alto riesgo, porque las normas técnicas que las empresas necesitan para demostrar que cumplen no estaban listas a tiempo.

*Diagrama: **El calendario de la Ley de IA europea, a noviembre de 2026.** Una línea de tiempo de 2024 a 2028. Cada marca es una fecha de aplicación con lo que empieza a valer ese día. Las marcas con borde violeta son las que fijó o movió la modificación de 2026; la línea punteada muestra dónde estaban antes las fechas de alto riesgo (agosto de 2026 y agosto de 2027). La flecha señala la fecha que le importa al filtro de hojas de vida: el 2 de diciembre de 2027.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-diagrama-3))

Así queda el calendario según el [cronograma oficial del servicio de ayuda de la Ley de IA](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act), consultado en noviembre de 2026:

| Fecha | Qué empieza a aplicar |
|---|---|
| 1 de agosto de 2024 | Entrada en vigor del reglamento |
| 2 de febrero de 2025 | Prácticas prohibidas y alfabetización en IA |
| 2 de agosto de 2025 | Obligaciones de los modelos de propósito general, autoridades y régimen de sanciones |
| 2 de agosto de 2026 | La mayoría de las reglas, incluida la transparencia del artículo 50, y el inicio de la supervisión y la aplicación de multas |
| 2 de diciembre de 2026 | Nueva prohibición de sistemas que generan ultrafalsos sexuales sin consentimiento o material de abuso sexual infantil, y plazo de transición para marcar el contenido sintético de sistemas que ya estaban en el mercado |
| 2 de diciembre de 2027 | Reglas de alto riesgo del Anexo III, entre ellas **empleo** (antes, 2 de agosto de 2026) |
| 2 de agosto de 2028 | Reglas de alto riesgo de los productos del Anexo I (antes, 2 de agosto de 2027) |

La modificación también reescribió la obligación de **alfabetización en IA** (*AI literacy*) del artículo 4, sin quitarla: proveedores y responsables del despliegue siguen obligados a tomar medidas para que su personal entienda la IA que usa.

Las sanciones las fija el artículo 99 como topes, y cada país las aplica:

- Hasta **35 millones de euros o el 7 %** de la facturación mundial anual, lo que sea mayor, por usar una práctica prohibida.
- Hasta **15 millones de euros o el 3 %** por incumplir otras obligaciones, como las del alto riesgo o las de transparencia.
- Hasta **7,5 millones de euros o el 1 %** por dar información incorrecta o engañosa a las autoridades.

Para las pequeñas y medianas empresas se aplica el menor de los dos montos.

> **Laboratorio interactivo: ¿Qué ya aplica en esta fecha?**
>
> Mueve la fecha entre 2024 y 2029 y mira qué obligaciones ya están vigentes para cada tipo de sistema: una práctica prohibida, el filtro de hojas de vida, un asistente que conversa con clientes y un modelo de propósito general. Activa «Calendario anterior» para ver cómo era antes de la modificación de 2026.
>
> Fechas del cronograma oficial de la Comisión Europea, consultado en noviembre de 2026. Simplificado; no es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-lab-2

> **Un caso real.** **La IA ya tenía reglas antes de la ley de IA.** En septiembre de 2024, la autoridad de protección de datos de los Países Bajos multó con 30,5 millones de euros a Clearview AI, una empresa estadounidense que armó una base de miles de millones de fotos de rostros tomadas de Internet para venderla como servicio de reconocimiento facial. No usó la Ley de IA, que todavía no aplicaba esa parte: usó el **Reglamento General de Protección de Datos** (*General Data Protection Regulation*, GDPR) de 2016. Hoy esa práctica está además prohibida por el artículo 5 de la Ley de IA. La lección para una empresa: la ley de IA se suma a las de datos, consumo y trabajo; no las reemplaza.

## Estados Unidos y China en pocas palabras

**Estados Unidos** no tiene, a noviembre de 2026, una ley federal general de IA. Su gobierno revocó en enero de 2025 la orden ejecutiva de 2023 sobre IA segura y confiable, y en diciembre de 2025 firmó la [Orden Ejecutiva 14365](https://www.whitehouse.gov/presidential-actions/2025/12/eliminating-state-law-obstruction-of-national-artificial-intelligence-policy/), que busca un marco nacional único y crea un grupo para impugnar las leyes estatales de IA que considere contrarias a esa política. Mientras tanto, se aplican las leyes de siempre: contra la discriminación laboral, de crédito justo y de protección del consumidor. Algunos estados y ciudades tienen reglas propias; la más citada en contratación es la [Ley Local 144 de Nueva York](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page), que el capítulo 1 presentó: auditoría de sesgo anual y aviso a los candidatos.

**China** regula por tipo de tecnología, con normas cortas de la autoridad del ciberespacio. Las [Medidas provisionales para los servicios de IA generativa](https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm) rigen desde el 15 de agosto de 2023, y las [Medidas para el etiquetado del contenido generado o sintetizado por IA](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm), desde el 1 de septiembre de 2025: el contenido generado debe llevar marcas visibles y ocultas. Además, ciertos algoritmos deben registrarse ante la autoridad antes de ofrecerse al público.

## América Latina: leyes y proyectos en Brasil, Perú, Chile, Colombia y México

La región avanza a ritmos distintos, pero con un patrón claro: casi todos los proyectos copian la idea europea de clasificar por riesgo. Este es el estado a noviembre de 2026, verificado en los sitios oficiales:

*Diagrama: **El estado de la regulación de la IA en cinco países, a noviembre de 2026.** Cada país es una fila con su avance en cuatro pasos: proyecto presentado, aprobado en una cámara, ley aprobada y reglamento vigente. Perú es el único con ley y reglamento; Brasil y Chile tienen un proyecto aprobado en una cámara; Colombia y México, iniciativas en discusión. La última columna dice si la norma clasifica por riesgo y si nombra el empleo como uso de alto riesgo.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-diagrama-4))

- **Perú** es el único de los cinco con ley y reglamento. La Ley 31814, de julio de 2023, promueve el uso de la IA, y su reglamento, aprobado por el [Decreto Supremo 115-2025-PCM](https://busquedas.elperuano.pe/dispositivo/NL/2436426-1) y publicado el 9 de septiembre de 2025, clasifica los usos en indebidos (prohibidos), de riesgo alto y aceptables. Entre los de riesgo alto nombra expresamente los sistemas que determinan procesos de «selección, evaluación, contratación y cese de trabajadores o postulantes» (artículo 24). A esos usos les exige informar la finalidad del sistema, etiquetar la IA y explicar en lenguaje sencillo las decisiones que afectan derechos; a las empresas privadas, además, un registro del sistema, sus datos e impactos, políticas internas y capacitación. Los usos en el sector trabajo tienen dos años para adecuarse.
- **Brasil**: el proyecto de ley 2338/2023, que crea un marco legal de la IA basado en riesgo, fue aprobado por el Senado en diciembre de 2024 y enviado a la Cámara de Diputados en marzo de 2025. Según la [ficha oficial de la Cámara](https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2487262), en noviembre de 2026 sigue esperando el informe del relator en una comisión especial. Si la Cámara lo cambia, vuelve al Senado.
- **Chile**: el proyecto que regula los sistemas de IA (boletín 16821-19), también por niveles de riesgo, fue aprobado por la Cámara de Diputados en octubre de 2025 y pasó al Senado. Según la [tramitación oficial del Senado](https://tramitacion.senado.cl/wspublico/tramitacion.php?boletin=16821), la comisión de Desafíos del Futuro entregó su primer informe el 10 de noviembre de 2026 y el proyecto está en discusión general.
- **Colombia**: no tiene, a noviembre de 2026, una ley general de IA. Tiene una política pública, el [documento CONPES 4144 de febrero de 2025](https://www.dnp.gov.co/publicaciones/Planeacion/Paginas/conpes-4144-hoja-de-ruta-colombia-inteligencia-artificial-retos-actuales-transformacion-futura.aspx), y varios proyectos de ley en el Congreso, que la Cámara de Representantes reúne en su [página sobre inteligencia artificial](https://www.camara.gov.co/inteligencia-artificial-2/).
- **México**: no tiene, a noviembre de 2026, una ley general de IA. Hay iniciativas presentadas en las dos cámaras que esperan dictamen en comisiones; su estado se consulta en el [Sistema de Información Legislativa](http://sil.gobernacion.gob.mx/portal).

Mientras no haya una ley de IA, las leyes de protección de datos de cada país siguen aplicando al filtro: tratar 1.000 hojas de vida es tratar datos personales, como mostró el capítulo 5.

### Práctica (en el navegador): Compara el filtro en dos leyes: la europea y la peruana

Vas a leer los dos textos oficiales, en español, y comparar cómo clasifican el mismo uso.

1. Abre el [Reglamento (UE) 2024/1689 en EUR-Lex](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689), busca con Ctrl+F «Anexo III» hasta llegar al anexo y lee su punto 4, sobre empleo.
2. Abre el [Decreto Supremo 115-2025-PCM en El Peruano](https://busquedas.elperuano.pe/dispositivo/NL/2436426-1) y busca «riesgo alto» hasta llegar al artículo 24.
3. En una tabla de dos columnas, anota para cada texto: cómo describe el uso en el empleo, qué otros usos laborales incluye y qué le exige a quien usa el sistema.

**Qué observar:** los dos ponen la selección de personal en el nivel alto, con palabras casi iguales. El europeo detalla más obligaciones técnicas para el proveedor; el peruano pone el acento en informar, etiquetar y explicar a la persona. Los dos dejan fuera de la categoría a la empresa que solo usa IA para tareas que no deciden sobre personas. Recuerda que el texto europeo de EUR-Lex puede mostrarse sin las modificaciones de 2026 si abres la versión original y no la consolidada.

## Qué pide la ley a quien usa IA y a quien la construye

Con la clasificación en la mano, Inés armó para el comité la lista de lo que el filtro tendría que cumplir si se usara en la Unión Europea desde diciembre de 2027, o en Perú al vencer la adecuación. Sirve aunque la empresa no esté obligada todavía: las dos leyes describen lo que hoy se considera un uso cuidadoso.

*Diagrama: **Quién hace qué en la vida de un sistema de alto riesgo.** Los participantes están arriba: el proveedor, la autoridad, el responsable del despliegue y la persona afectada. El tiempo corre hacia abajo. ① El proveedor gestiona riesgos, documenta y prueba sesgos; ② pasa la evaluación de la conformidad y ③ registra el sistema en la base de datos de la Unión; ④ entrega instrucciones de uso al responsable del despliegue; ⑤ este informa a los trabajadores y a los candidatos y asigna la supervisión humana; ⑥ usa el sistema y guarda los registros; ⑦ la persona afectada pide una explicación y ⑧ la recibe; ⑨ si aparece un riesgo, el responsable avisa al proveedor y a la autoridad. A la derecha, las fases: antes de vender, antes de usar, durante el uso y cuando algo falla.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/06-regulacion.html#06-diagrama-5))

La lista de Inés, en lenguaje de todos los días:

| Si construyes (proveedor) | Si usas (responsable del despliegue) |
|---|---|
| Gestionar los riesgos durante toda la vida del sistema | Usarlo según las instrucciones del proveedor |
| Revisar los datos de entrenamiento en busca de sesgos | Cuidar que los datos de entrada sean pertinentes |
| Documentar el sistema y entregar instrucciones de uso | Asignar supervisión humana con formación y autoridad |
| Diseñar para la supervisión humana y guardar registros | Conservar los registros al menos seis meses |
| Evaluar la conformidad, marcar y registrar antes de vender | Informar a los trabajadores y a las personas afectadas |
| Vigilar después de vender y reportar incidentes graves | Vigilar, avisar riesgos y explicar decisiones a quien lo pida |

Un detalle que sorprende: si el responsable del despliegue cambia de forma sustancial un sistema de alto riesgo, o lo usa para una finalidad de alto riesgo no prevista, pasa a ser proveedor, con todas sus obligaciones (artículo 25). Si Rodrigo reentrenara el filtro con las contrataciones de la empresa, la empresa podría quedar en ese papel.

Algunos responsables del despliegue deben hacer, además, una **evaluación de impacto en los derechos fundamentales** (*fundamental rights impact assessment*, FRIA) antes de usar un sistema de alto riesgo (artículo 27): los organismos públicos, las empresas privadas que prestan servicios públicos y quienes usan IA para calificar el crédito o fijar precios de seguros de vida y de salud. Una empresa privada que contrata personal no está en esa lista, pero la ley de protección de datos puede exigirle una evaluación parecida por tratar datos de muchas personas para decidir sobre ellas. El capítulo 8 hace esa evaluación completa con el filtro, y el capítulo 7 arma el gobierno que la sostiene.

> **En la práctica.** **Las cuatro preguntas que Inés le hizo al proveedor.** ¿Su módulo está pensado para el mercado europeo y piensa pasar la evaluación de la conformidad antes de diciembre de 2027? ¿Puede entregar las instrucciones de uso y la documentación de las pruebas de sesgo por grupo? ¿Qué registros guarda el sistema y por cuánto tiempo? ¿Qué cambios en el modelo nos avisa antes de hacerlos? Las respuestas, o su ausencia, entran a la ficha del filtro en el inventario del capítulo 7 y a las cláusulas del contrato.

## La idea clave

Las leyes de IA no regulan la tecnología: regulan el uso, y le piden más a lo que puede hacer más daño. La Ley de IA europea prohíbe unos pocos usos, exige requisitos a los de alto riesgo, pide avisar en los de transparencia y deja libre el resto; Perú ya aplica la misma lógica, y Brasil y Chile la discuten. Filtrar candidatos es alto riesgo en las dos leyes vigentes, y eso convierte la evaluación de este curso en lo que pronto será una obligación. **Regulación por niveles de riesgo.**

## Pruébate

### Pruébate

- **¿En qué nivel de la Ley de IA europea cae el filtro de hojas de vida y por qué no puede usar la excepción del artículo 6, apartado 3?**
  Respuesta: En alto riesgo, porque el punto 4 del Anexo III nombra los sistemas que analizan y filtran solicitudes de empleo. No puede usar la excepción porque elabora perfiles de personas (un puntaje que las ordena), y la excepción nunca aplica a los perfiles.
- **Una empresa usa un sistema que analiza la cara de los candidatos durante la entrevista en video para estimar su entusiasmo. ¿Qué dice la Ley de IA europea?**
  Respuesta: Es reconocimiento de emociones en el lugar de trabajo, una práctica prohibida por el artículo 5 desde el 2 de febrero de 2025, salvo razones médicas o de seguridad.
- **¿Qué cambió la modificación de 2026 en la fecha de las reglas de alto riesgo para el empleo?**
  Respuesta: Las aplazó del 2 de agosto de 2026 al 2 de diciembre de 2027 (Reglamento (UE) 2026/1744, en vigor desde el 27 de julio de 2026).
- **¿Qué tres obligaciones tiene la empresa que usa el filtro, aunque no lo haya construido?**
  Respuesta: Entre otras: asignar supervisión humana con formación y autoridad, conservar los registros al menos seis meses, informar a los trabajadores y a los candidatos, vigilar el funcionamiento y explicar la decisión a quien lo pida.
- **¿Cuál de los cinco países de la región tenía, a noviembre de 2026, una ley y un reglamento de IA vigentes, y cómo trata la selección de personal?**
  Respuesta: Perú, con la Ley 31814 y el reglamento del Decreto Supremo 115-2025-PCM, que pone la selección, evaluación, contratación y cese de trabajadores o postulantes entre los usos de riesgo alto.
- **¿Por qué una empresa sin operaciones en Europa podría tener que mirar la Ley de IA europea?**
  Respuesta: Porque se aplica también a proveedores y usuarios de fuera de la Unión cuando el resultado del sistema se usa dentro de ella, y porque las leyes de la región copian sus categorías.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el marcado CE y qué diferencia hay entre una evaluación de la conformidad interna y una hecha por un organismo notificado?
   Pista: busca «marcado CE organismo notificado».
2. ¿Qué son las normas armonizadas europeas y qué organismos (CEN y CENELEC) las están escribiendo para la Ley de IA?
   Pista: busca «CEN-CENELEC JTC 21».
3. ¿Cómo se calcula el umbral de potencia de cálculo (en FLOP) a partir del cual un modelo de propósito general se presume de riesgo sistémico?
   Pista: busca «10^25 FLOP AI Act».
4. ¿Qué es un espacio controlado de pruebas para la IA (*regulatory sandbox*) y qué país de la región ya tiene uno?
5. ¿Qué es la Oficina Europea de IA (*AI Office*) y qué papel tiene frente a las autoridades de cada país?
   Pista: busca «European AI Office tasks».

## Para saber más

### Para saber más

- [Marco regulatorio de la IA de la Comisión Europea](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) · página oficial con el estado vigente, en inglés
- [Cronograma de aplicación de la Ley de IA](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act) · servicio de ayuda de la Comisión, en inglés
- [Reglamento (UE) 2024/1689 en EUR-Lex](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689) · texto oficial, en español
- [Reglamento de la Ley 31814 del Perú](https://busquedas.elperuano.pe/dispositivo/NL/2436426-1) · texto oficial en El Peruano

---

# Gobierno de la IA en una organización

*El filtro de hojas de vida llegó a la empresa como una casilla que alguien activó en el ATS, sin ficha, sin evaluación y sin dueña. Este capítulo arma lo que faltaba: un inventario de usos y modelos, una forma de medir el riesgo de cada uno, los roles que deciden y revisan, las normas que ordenan todo (ISO/IEC 42001 y el marco del NIST) y las cláusulas que hay que pedirle al proveedor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-responsable/07-gobierno.html.

Cuando la directora de operaciones pausó el filtro, hizo una pregunta que nadie pudo contestar en la reunión: «¿Cuántos otros sistemas así tenemos?». Patricia sabía del filtro porque lo había activado ella. Rodrigo sabía de dos modelos que había construido sistemas. Atención usaba un asistente para redactar respuestas. Nadie tenía la lista completa, y sin lista no se puede saber qué otro sistema estaba rechazando personas a las tres de la mañana.

El capítulo anterior dijo qué piden las leyes. Este capítulo dice cómo una organización lo vuelve rutina: quién se entera de cada uso de IA, quién decide si sigue y quién revisa que lo prometido se cumpla.

## Por qué una organización necesita gobierno de la IA

El **gobierno de la IA** (*AI governance*) es el conjunto de reglas, roles y procesos con que una organización sabe qué IA usa, decide qué riesgo acepta y responde por sus efectos. No es un comité que dice que no: es el sistema que permite decir que sí con conocimiento de causa.

> **Imagínalo así.** **Piensa en la cocina de un restaurante.** La comida puede ser excelente y aun así enfermar a alguien si nadie sabe qué hay en la nevera, desde cuándo, ni quién la revisó. Por eso las cocinas serias llevan un inventario con fechas, identifican los puntos donde algo puede salir mal (la temperatura del pollo, el cuchillo de los alérgenos), asignan un responsable a cada punto y dejan que un inspector externo pase cuando quiera. El gobierno de la IA es eso mismo para los modelos: saber qué hay, dónde puede fallar, quién lo cuida y quién lo verifica.

Una organización lo necesita por tres razones que el curso ya mostró:

- **La IA llega por muchas puertas.** No solo con los proyectos de sistemas: llega dentro del software que se compra (como el filtro, un módulo del ATS), en las herramientas que cada persona usa y en las funciones nuevas que un proveedor activa en una actualización.
- **La responsabilidad no se compra con el sistema.** El capítulo 1 lo dijo y el capítulo 6 lo puso en artículos: quien usa un sistema de alto riesgo tiene obligaciones propias.
- **El riesgo cambia con el tiempo.** Un modelo que hoy pasa la prueba de sesgo puede fallarla mañana si cambian los candidatos o si el proveedor lo reentrena. Sin alguien que vuelva a mirar, nadie se entera.

*Diagrama: **El ciclo de gobierno de un uso de IA.** Seis pasos en círculo: registrar el uso en el inventario, clasificar su riesgo, evaluarlo a fondo si el riesgo lo pide, decidir con controles (seguir, cambiar o no hacerlo), vigilar en producción y auditar de forma independiente. En el centro, el dueño del caso, que responde en todos los pasos. La flecha de la auditoría vuelve a la clasificación: lo que se encuentra puede subir o bajar el nivel. Al costado, en magenta, lo que deja cada paso por escrito: la ficha, el nivel, la evaluación, el acta, el tablero y el informe.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-diagrama-1))

Dos aclaraciones antes de seguir. Primero, este capítulo trata el gobierno como **gestión del riesgo**. La ruta para adoptar la IA en toda la empresa, la política de uso como herramienta de adopción y el modelo operativo con centro de excelencia y campeones por área están en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html), en sus capítulos [7](https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html) y [9](https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html). La empresa ficticia es la misma: aquí se reutiliza su comité de IA. Segundo, nada de esto es asesoría legal; es la forma de organizar el trabajo para que la asesoría legal tenga sobre qué opinar.

## La política de uso aceptable

La **política de uso aceptable de IA** (*AI acceptable use policy*) es el documento corto que dice qué se puede, qué se revisa y qué está prohibido. En IA en la empresa se escribe para que la gente use la IA con confianza. Aquí se mira su otra cara: es la regla que conecta cada uso con su nivel de riesgo y con los controles que le corresponden.

Desde el punto de vista del riesgo, una buena política agrega cuatro piezas:

1. **Los niveles de riesgo y qué exige cada uno**, con los mismos nombres que usa el inventario: bajo, medio, alto y prohibido.
2. **Las prohibiciones alineadas con la ley**: lo que la Ley de IA europea prohíbe (por ejemplo, reconocer emociones de los trabajadores) se prohíbe también en la empresa, aunque no opere en Europa.
3. **La regla de entrada**: ningún uso que toque datos personales o decida sobre personas llega a producción sin su fila en el inventario y su nivel aprobado.
4. **Las excepciones con nombre y fecha**: si algo se aprueba fuera de la regla, se anota quién lo aprobó, por qué y hasta cuándo.

En la empresa ficticia, la política existía, pero el filtro la esquivó sin que nadie quisiera: no era un «proyecto de IA», era una casilla del ATS. Por eso Inés agregó una línea: «Las funciones de IA de un software ya contratado también entran al inventario antes de activarse».

## El inventario de usos y de modelos

El **inventario de IA** (*AI inventory*) es la lista de todos los usos de IA de la organización, con una ficha por uso. Es la base de todo lo demás: lo que no está en el inventario no se clasifica, no se evalúa ni se vigila.

> **Imagínalo así.** **El inventario es la historia clínica de cada sistema.** Un médico no receta sin abrir la historia: quién es el paciente, qué toma, qué alergias tiene, qué le hicieron antes. Una ficha del inventario cumple la misma función: cuando algo falla, o cuando llega un reclamo como el de Camila, la primera pregunta se responde abriendo la ficha y no reuniendo a cinco personas.

Para gobernar el riesgo, cada ficha responde, como mínimo, estas preguntas:

| Campo | La ficha del filtro de hojas de vida |
|---|---|
| Uso y propósito | Ordenar las hojas de vida de una convocatoria y rechazar las de puntaje menor a 60 |
| Dueña del caso | Patricia, jefa de selección de Gestión Humana |
| Personas afectadas | Candidatos externos: 1.000 en la convocatoria piloto |
| ¿Decide o influye sobre personas? | Sí: el rechazo era automático |
| Datos | Hojas de vida completas (datos personales); cinco variables extraídas |
| Proveedor y modelo | Módulo de IA del ATS, versión del modelo desconocida |
| Nivel según la ley | Alto riesgo (Ley de IA europea, Anexo III, punto 4; reglamento peruano, art. 24) |
| Nivel interno | Alto |
| Controles | Pendientes; en pausa |
| Última revisión | Al pausarlo, tras el reclamo de una candidata |

Fíjate en dos detalles. El primero: el inventario guarda **usos**, no solo modelos. El mismo modelo de lenguaje puede estar detrás de un asistente de redacción (bajo riesgo) y de un clasificador de reclamos que decide prioridades (más riesgo). El segundo: también guarda los **modelos** que la empresa construye, con su versión, sus datos de entrenamiento y sus resultados de prueba. A esa segunda lista los equipos técnicos la llaman **registro de modelos** (*model registry*), y suele vivir en la plataforma donde se entrenan y despliegan; cómo se opera está en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

La tecnología del inventario puede empezar siendo modesta: una hoja de cálculo compartida con un dueño. Cuando crece, se pasa a una herramienta de gestión de riesgos o de gobierno de IA del mercado, o a la sección de IA del inventario de aplicaciones que sistemas ya mantiene. Lo que no cambia es la regla: un solo inventario, un solo responsable de mantenerlo y una revisión periódica.

> **Laboratorio interactivo: Arma el inventario de la empresa ficticia**
>
> Cinco usos de IA que aparecieron cuando la directora pidió la lista. Para cada uno, responde las preguntas de la ficha y elige un dueño. La columna de la derecha calcula el nivel y dice si el uso necesita revisión del comité. Pulsa «Comparar» para ver la ficha que armó Inés y por qué. Prueba dejar un uso sin dueño.
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-lab-1

### Práctica (en la terminal): Encuentra en el inventario los usos que necesitan atención

Vas a crear un inventario mínimo en un archivo CSV y a pedirle a la terminal los usos sin dueño o que deciden sobre personas sin revisión humana. Todo queda en tu computadora.

```
# Windows (PowerShell)
[IO.File]::WriteAllText("$PWD\inventario.csv", "uso,dueno,datos_personales,decide_sobre_personas,revision_humana`nFiltro de hojas de vida,Patricia,si,si,ninguna`nBot de la web,,no,no,ninguna`nPrediccion de atrasos,Finanzas,si,si,ninguna`nBorradores de respuesta,Atencion,si,no,cada borrador`nTranscripcion de llamadas,Atencion,si,no,muestreo")
Import-Csv inventario.csv | Where-Object { $_.dueno -eq "" -or ($_.decide_sobre_personas -eq "si" -and $_.revision_humana -eq "ninguna") } | Format-Table

# macOS y Linux
printf 'uso,dueno,datos_personales,decide_sobre_personas,revision_humana\nFiltro de hojas de vida,Patricia,si,si,ninguna\nBot de la web,,no,no,ninguna\nPrediccion de atrasos,Finanzas,si,si,ninguna\nBorradores de respuesta,Atencion,si,no,cada borrador\nTranscripcion de llamadas,Atencion,si,no,muestreo\n' > inventario.csv
awk -F, 'NR>1 && ($2=="" || ($4=="si" && $5=="ninguna"))' inventario.csv
```

1. Ejecuta las dos líneas de tu sistema. La primera crea el archivo y la segunda filtra.
2. Abre `inventario.csv` con una hoja de cálculo y cambia la revisión humana del filtro a `franja 50-59`. Guarda como CSV y vuelve a ejecutar solo la segunda línea.

**Qué observar:** salen tres usos: el bot, porque no tiene dueño, y el filtro y la predicción de atrasos, porque deciden sobre personas sin que nadie revise. Al agregar la revisión de la franja, el filtro deja de salir. Es la consulta que un comité debería poder hacer en un minuto. En una empresa real el filtro sería parte de una herramienta, pero la pregunta es la misma: ¿qué está decidiendo sobre personas sin dueño o sin control?

## Evaluar el riesgo de cada uso

El inventario dice qué hay; la **evaluación de riesgo** (*risk assessment*) dice cuánto cuidado necesita cada cosa. La herramienta más usada es una **matriz de riesgo** (*risk matrix*): se estima la **probabilidad** (*likelihood*) de que el daño ocurra y su **impacto** (*impact*) si ocurre, cada uno de 1 a 5, y el producto da el nivel.

> **Imagínalo así.** **Es la misma cuenta que haces antes de salir de viaje.** Que se pinche una llanta es probable pero de impacto bajo: llevas repuesto y listo. Que falle el freno es poco probable pero gravísimo: por eso lo revisas antes de cada viaje largo. No tratas igual los dos riesgos, y no le pones el mismo control a cada uno.

En IA hay tres diferencias con una matriz de riesgo común:

- **El impacto se mide en las personas, no solo en la empresa.** Un rechazo injusto le cuesta poco a la empresa y mucho a Camila. La matriz debe preguntar las dos cosas, y manda la peor.
- **Hay agravantes propios**: decidir sin revisión humana, afectar a un grupo que ya sufre desventaja, que el daño sea difícil de revertir, que lo afecte a miles a la vez.
- **Se separa el riesgo inherente del residual.** El **riesgo inherente** (*inherent risk*) es el del uso sin controles; el **riesgo residual** (*residual risk*), el que queda después de aplicarlos. El nivel inherente dice qué controles son obligatorios; el residual, si la organización puede aceptar lo que queda.

Para el filtro, Inés y Patricia estimaron la probabilidad en 4 (el capítulo 2 ya midió una razón de impacto de 0,63) y el impacto en 4 (perder la oportunidad de un empleo, para cientos de personas). Riesgo inherente: 16, alto. Con las dos decisiones del capítulo 2 (quitar los meses sin empleo y revisar a mano la franja de 50 a 59), la probabilidad bajaría a 2. Riesgo residual: 8, medio. Ese es el número que el comité tiene que aceptar o rechazar.

> **Laboratorio interactivo: Una matriz de riesgo: mueve probabilidad e impacto**
>
> Ajusta la probabilidad y el impacto de un uso, marca los agravantes y mira en qué celda cae el riesgo inherente y qué controles exige ese nivel. Luego activa los controles y mira cómo baja el riesgo residual. Empieza con el filtro de hojas de vida y prueba si el residual queda dentro de lo que el comité acepta.
>
> Escala de ejemplo: cada organización fija sus propios criterios y su apetito de riesgo. Aquí el comité acepta un riesgo residual de hasta 9 (medio).
>
> Se usa en la página: https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-lab-2

*Diagrama: **Qué exige cada nivel de riesgo.** Cuatro columnas, de bajo a prohibido. Las filas dicen, para cada nivel, quién aprueba, qué evaluación se hace, qué revisión humana se exige, cada cuánto se revisa y qué se vigila. Los requisitos se acumulan de izquierda a derecha: lo del nivel medio incluye lo del bajo. La columna de alto riesgo, en magenta, es la del filtro de hojas de vida.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-diagrama-2))

## Roles: comité, dueños de cada caso y revisión independiente

Un control sin responsable no se ejecuta. Para repartir los roles, muchas organizaciones usan el **modelo de las tres líneas** (*three lines model*), que publicó el Instituto de Auditores Internos (*Institute of Internal Auditors*, IIA) y que bancos y aseguradoras usan desde hace años para todo tipo de riesgos.

*Diagrama: **Las tres líneas del gobierno de la IA en la empresa ficticia.** Arriba, el comité de IA, presidido por la directora de operaciones, que fija el apetito de riesgo y aprueba los casos de alto riesgo. Abajo, tres columnas. Primera línea, quienes operan el riesgo: Patricia como dueña del filtro y Rodrigo, que lo integró y lo mide. Segunda línea, quienes ponen las reglas y vigilan: Inés, de cumplimiento y protección de datos, y seguridad de la información. Tercera línea, quien revisa de forma independiente: auditoría interna o un auditor externo. A la derecha, fuera de la empresa, el proveedor y la autoridad. Las flechas dicen quién le informa a quién.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-diagrama-3))

- **Primera línea: los dueños.** El **dueño del caso** (*use case owner*) es la persona de negocio que responde por un uso de IA: decide para qué se usa, acepta su riesgo residual y responde ante el comité. En el filtro es Patricia. A su lado, el equipo técnico que lo integra y lo mide, como Rodrigo.
- **Segunda línea: quienes ponen las reglas y vigilan.** Escriben la política, mantienen el inventario, revisan las clasificaciones y retan a los dueños cuando algo no cuadra. En la empresa ficticia es Inés, junto con seguridad de la información.
- **Tercera línea: la revisión independiente.** Alguien que no construyó ni aprobó el sistema verifica que los controles existan y funcionen: auditoría interna o un auditor externo. La auditoría de sesgo que exige la Ley Local 144 de Nueva York es un ejemplo de esta línea.
- **El comité de IA**, por encima, fija el **apetito de riesgo** (*risk appetite*), es decir, cuánto riesgo residual está dispuesta a aceptar la empresa, y aprueba o rechaza los casos de alto riesgo. Es el mismo comité que en IA en la empresa decide sobre el portafolio; aquí se le agrega una puerta de riesgo.

La separación importa: si quien construyó el filtro también lo audita, nadie ve lo que el equipo no quiso ver. Por eso la prueba de sesgo del capítulo 2 la calculó Rodrigo (primera línea), la revisó Inés (segunda) y la repetirá un auditor externo antes de la convocatoria de enero (tercera).

*Diagrama: **Cómo entra un uso nuevo al inventario.** Los participantes están arriba: el dueño del caso, cumplimiento, el comité y el proveedor. El tiempo corre hacia abajo. ① El dueño registra el uso con su ficha; ② cumplimiento lo clasifica; ③ si el nivel es alto, pide la documentación al proveedor; ④ el proveedor la entrega; ⑤ cumplimiento evalúa y propone controles; ⑥ el comité decide; ⑦ el dueño aplica los controles y ⑧ cumplimiento los verifica antes de activar. A la derecha, las fases: registrar, clasificar, evaluar, decidir y activar. Los usos de nivel bajo saltan del paso ② al ⑦.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-diagrama-4))

## Normas y marcos: ISO/IEC 42001 y el marco de gestión de riesgos del NIST

Nadie necesita inventar desde cero cómo gobernar la IA. Hay dos referencias que casi todas las organizaciones combinan.

La **norma ISO/IEC 42001**, publicada en diciembre de 2023 por la Organización Internacional de Normalización (*International Organization for Standardization*, ISO) y la Comisión Electrotécnica Internacional (IEC), define los requisitos de un **sistema de gestión de la IA** (*AI management system*, AIMS). Tiene la misma estructura que otras normas de gestión conocidas, como la ISO/IEC 27001 de seguridad de la información: contexto, liderazgo, planificación, apoyo, operación, evaluación del desempeño y mejora, en el ciclo de **planificar, hacer, verificar y actuar** (*plan-do-check-act*, PDCA). Pide, entre otras cosas, una política de IA, evaluaciones de riesgo y de impacto de los sistemas, y trae en su Anexo A una lista de controles de referencia. Se puede **certificar**: un organismo externo audita y emite un certificado. En la región ya tiene efecto legal: el reglamento peruano de IA pide a las entidades públicas desarrollar sus sistemas de alto riesgo según la versión peruana de la norma, la NTP-ISO/IEC 42001:2025.

El **marco de gestión de riesgos de la IA del NIST** (*AI Risk Management Framework*, AI RMF 1.0), publicado en enero de 2023 por el Instituto Nacional de Estándares y Tecnología de Estados Unidos, es voluntario y gratuito. Ordena el trabajo en cuatro funciones: **gobernar** (*govern*), que atraviesa todo; **mapear** (*map*), entender el contexto y los riesgos de cada uso; **medir** (*measure*), analizar y vigilar esos riesgos con métricas; y **gestionar** (*manage*), decidir y actuar sobre ellos. Lo acompaña un *Playbook* con acciones sugeridas para cada parte, y en julio de 2024 el NIST publicó un perfil para la IA generativa.

*Diagrama: **Dos referencias, un mismo trabajo.** A la izquierda, las cuatro funciones del marco del NIST: gobernar en el centro y mapear, medir y gestionar alrededor. A la derecha, el ciclo planificar, hacer, verificar y actuar de la ISO/IEC 42001. En el medio, las líneas unen cada función con la parte de la norma que le corresponde y con el capítulo del curso donde el filtro de hojas de vida la recorrió: mapear con los capítulos 1, 5 y 6; medir con el 2 y el 3; gestionar con el 8; gobernar con este capítulo.* ([ver el diagrama](https://aaramirez.github.io/ia-responsable/07-gobierno.html#07-diagrama-5))

La diferencia práctica es simple. La ISO/IEC 42001 dice **qué debe tener** un sistema de gestión y permite demostrarlo con un certificado; el marco del NIST dice **cómo pensar** los riesgos de cada uso y trae ejemplos concretos. Muchas organizaciones usan el NIST para hacer el trabajo y la ISO para ordenarlo y certificarlo. Una tercera pieza, la norma ISO/IEC 23894, da guías de gestión de riesgos de IA para quien ya usa la ISO 31000 de riesgos en general.

### Práctica (en el navegador): Encuentra el inventario dentro del marco del NIST

El *Playbook* del marco del NIST es público, gratuito y sin registro. Está en inglés.

1. Abre el [Playbook del AI RMF](https://airc.nist.gov/airmf-resources/playbook/) y entra en la función *Govern*.
2. Busca la subcategoría *GOVERN 1.6*, que habla del inventario de sistemas de IA. Lee su descripción y las acciones sugeridas.
3. Compara las acciones sugeridas con los campos de la ficha del filtro de este capítulo. Anota dos campos que el NIST sugiere y la ficha no tiene.
4. Busca después en *Govern* la subcategoría que trata los roles y responsabilidades, y compárala con las tres líneas.

**Qué observar:** el NIST pide que el inventario exista y que tenga recursos según el riesgo, y sugiere campos como la documentación, los datos, el dueño y la fecha de la última revisión. No dice cómo construirlo: eso lo decide cada organización. Fíjate también en que el marco usa verbos como «se sugiere» y no «se exige»: es voluntario. La numeración y el texto pueden cambiar entre versiones.

## Riesgos en los contratos con proveedores de IA

Casi toda la IA de una empresa la hace otro. El filtro es de un proveedor de software de recursos humanos, el asistente de atención es de otro y el modelo de lenguaje detrás de ambos, quizás de un tercero. Cada uno es un eslabón de la **cadena de suministro de IA** (*AI supply chain*), y el contrato es el único lugar donde la empresa puede exigir lo que necesita para cumplir. Cómo comparar y elegir proveedores está en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); aquí, qué cláusulas protegen del riesgo.

Inés armó una lista de cláusulas para renegociar el contrato del filtro antes de enero:

1. **Documentación y explicación.** Instrucciones de uso, descripción de las variables y de cómo pesan, y resultados de las pruebas de sesgo por grupo, con la suficiente información para explicar una decisión a un candidato (capítulo 3).
2. **Datos.** Qué datos recibe, que no entrene con los de la empresa, cuánto tiempo guarda los registros y dónde los procesa, con un acuerdo de tratamiento de datos (capítulo 5).
3. **Cambios del modelo.** Aviso previo antes de reentrenar o cambiar el modelo, con los resultados de las pruebas de la versión nueva.
4. **Registros para la empresa.** Acceso a los registros de cada decisión durante el tiempo que la ley pida, para auditar y para responder reclamos.
5. **Derecho de auditoría.** Que la empresa o un auditor independiente pueda verificar las pruebas de sesgo.
6. **Incidentes.** Aviso en un plazo corto si el proveedor detecta un error, un sesgo o una filtración.
7. **Cumplimiento legal y responsabilidad.** Que el proveedor se comprometa con las obligaciones que le tocan según la ley aplicable y diga qué cubre si un tercero demanda, como la indemnización por derechos de autor del capítulo 4.
8. **Salida.** Cómo se devuelven y se borran los datos al terminar el contrato.

> **Un caso real.** **El proveedor también puede responder.** En 2023, un candidato demandó en California a un proveedor de software de recursos humanos, Workday, por discriminación: dijo que sus herramientas de filtrado lo habían rechazado en decenas de postulaciones por su edad, su raza y su discapacidad. En julio de 2024, una jueza federal dejó seguir el caso con el argumento de que el proveedor podía responder como **agente** de las empresas que usaban su herramienta, y en mayo de 2025 lo admitió de forma preliminar como acción colectiva por edad. El caso sigue abierto y no hay una decisión final sobre el fondo. La lección para quien compra: el riesgo se comparte, pero solo si el contrato dice quién mide, quién avisa y quién responde.

> **En la práctica.** **La pregunta que destapa la IA escondida.** En la renovación de cualquier software, Inés agregó una línea al cuestionario de compras: «¿El producto usa IA para decidir, puntuar, clasificar o generar contenido? ¿Puede activarse con una actualización sin que nosotros lo pidamos?». La respuesta de dos proveedores fue sí, y sus funciones entraron al inventario antes de activarse.

## La ruta de adopción y el modelo operativo

Cómo se organiza el trabajo de IA en toda la empresa (el centro de excelencia, los campeones por área y la ruta para pasar de pilotos a producción) está en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html). Este capítulo le agrega a ese modelo la capa de riesgo: inventario, clasificación, roles de control y contratos.

Para el filtro, el gobierno quedó así: Patricia es la dueña, Inés lo clasificó como alto riesgo, el comité aprobará o no su vuelta en enero con base en la evaluación de impacto, y un auditor externo repetirá la prueba de sesgo antes. Esa evaluación es el capítulo 8.

## La idea clave

El gobierno de la IA no es un comité que dice que no: es saber qué IA hay, cuánto riesgo trae cada uso y quién responde. El inventario lo hace visible, la matriz de riesgo dice cuánto cuidado necesita, las tres líneas reparten quién opera, quién vigila y quién verifica, y los contratos llevan las exigencias hasta el proveedor. La ISO/IEC 42001 y el marco del NIST ordenan ese trabajo para no inventarlo. **Inventario, riesgo y dueño para cada uso.**

## Pruébate

### Pruébate

- **¿Por qué el filtro de hojas de vida esquivó la política de IA de la empresa?**
  Respuesta: Porque no llegó como un proyecto de IA sino como una función de un software ya contratado (el ATS) que alguien activó. La política no decía que esas funciones también entraban al inventario antes de activarse.
- **¿Qué diferencia hay entre el riesgo inherente y el residual, y cuál usa el comité para aceptar un uso?**
  Respuesta: El inherente es el del uso sin controles y dice qué controles son obligatorios; el residual es el que queda después de aplicarlos, y es el que el comité compara con su apetito de riesgo para aceptar o no.
- **En el modelo de las tres líneas, ¿en qué línea están Patricia, Inés y un auditor externo?**
  Respuesta: Patricia, como dueña del caso, en la primera; Inés, que pone las reglas y vigila, en la segunda; el auditor externo, que revisa de forma independiente, en la tercera.
- **¿Qué diferencia práctica hay entre la ISO/IEC 42001 y el marco del NIST?**
  Respuesta: La ISO/IEC 42001 define los requisitos de un sistema de gestión de la IA y se puede certificar; el marco del NIST es voluntario y explica cómo mapear, medir y gestionar los riesgos de cada uso, con acciones sugeridas en su Playbook.
- **Nombra tres cláusulas que conviene pedirle al proveedor de un sistema que decide sobre personas.**
  Respuesta: Entre otras: documentación y resultados de pruebas de sesgo por grupo, aviso previo de cambios del modelo, acceso a los registros de cada decisión, derecho de auditoría, aviso de incidentes y no entrenar con los datos de la empresa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un organismo de certificación acreditado y quién acredita a quien certifica la ISO/IEC 42001?
   Pista: busca «acreditación ISO/IEC 17021» y «IAF».
2. ¿Qué dice la norma ISO 31000 sobre el apetito de riesgo y la tolerancia al riesgo, y en qué se diferencian?
3. ¿Qué es una lista de materiales de IA (*AI bill of materials*, AIBOM) y qué relación tiene con la lista de materiales de software (SBOM)?
   Pista: busca «AIBOM SPDX 3.0».
4. ¿Qué es un equipo rojo de IA (*AI red teaming*) y en qué se diferencia de una auditoría de sesgo?
5. ¿Cómo se usa la escala de colores de una matriz de riesgo en otras áreas, como la seguridad industrial, y por qué algunos expertos critican las matrices de riesgo?
   Pista: busca «risk matrix criticism Cox».

## Para saber más

### Para saber más

- [Marco de gestión de riesgos de la IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · página oficial, en inglés
- [Playbook del AI RMF](https://airc.nist.gov/airmf-resources/playbook/) · acciones sugeridas por función, en inglés
- [Perfil de IA generativa del NIST (NIST AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) · riesgos propios de la IA generativa, en inglés
- [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html) · política de uso y modelo operativo, curso del sitio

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
