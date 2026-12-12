---
titulo: "Gobierno de la IA en una organización"
curso: "IA responsable"
posicion: "Capítulo 07 de 8"
url: https://aaramirez.github.io/ia-responsable/07-gobierno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
