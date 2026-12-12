---
titulo: "Tabla de contenido"
curso: "IA responsable"
url: https://aaramirez.github.io/ia-responsable/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
