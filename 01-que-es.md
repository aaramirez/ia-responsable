---
titulo: "Qué es la IA responsable"
curso: "IA responsable"
posicion: "Capítulo 01 de 8"
url: https://aaramirez.github.io/ia-responsable/01-que-es.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
