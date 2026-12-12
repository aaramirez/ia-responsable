---
titulo: "Regulación: la Ley de IA europea y el panorama de la región"
curso: "IA responsable"
posicion: "Capítulo 06 de 8"
url: https://aaramirez.github.io/ia-responsable/06-regulacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
