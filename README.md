# ecopackai
Sistema inteligente de registro y cuantificación de residuos en el sector de empaquetado
## Descripción del proyecto

**EcoPack AI** es un proyecto de automatización desarrollado en **n8n** que propone mejorar la gestión y el seguimiento de los residuos generados en un sector de empaquetado industrial, mediante inteligencia artificial y procesamiento automatizado de datos.

La propuesta surge de identificar una oportunidad de mejora en el registro de residuos: aunque los materiales descartados se separan según su tipo, no todos se pesan ni se cuantifican. Actualmente, el producto orgánico cuenta con un registro de peso, mientras que otros materiales, como los paquetes descartados, el film plástico, las cintas plásticas, los sobrantes de etiquetas y la basura general, no disponen de una medición sistemática.

EcoPack AI propone incorporar una instancia de pesaje al finalizar cada turno de trabajo. Los valores obtenidos se ingresan digitalmente, se validan y se almacenan en una base de datos centralizada para facilitar su seguimiento y análisis.

El objetivo es transformar los residuos generados en información cuantificable que permita identificar patrones, comparar resultados entre turnos y detectar oportunidades de mejora ambiental.

## Objetivos

- Digitalizar el registro de los residuos generados en el sector de empaquetado.
- Incorporar el pesaje de los diferentes materiales descartados.
- Organizar los registros por fecha, turno y categoría.
- Automatizar la validación y clasificación de los datos.
- Centralizar la información en Google Sheets.
- Facilitar el análisis de la generación de residuos y la identificación de oportunidades de reducción.

## Contexto y problema de negocio

En los procesos de empaquetado se generan distintos tipos de residuos como consecuencia de la producción y las operaciones de acondicionamiento.

Para este proyecto se contemplan las siguientes categorías:

| Categoría de residuo | Unidad de medición |
|---|---|
| Paquetes descartados | kg |
| Film plástico | kg |
| Cintas plásticas | kg |
| Sobrantes de etiquetas | kg |
| Producto orgánico | kg |
| Basura general | kg |

La separación de estos materiales permite distinguir sus diferentes características, pero la falta de cuantificación de algunas categorías dificulta conocer cuánto residuo se genera y cómo varía su producción a lo largo del tiempo.

**Problema identificado:** falta de un registro cuantitativo centralizado y sistemático para todas las categorías de residuos.

**Oportunidad de mejora:** implementar un sistema digital que permita registrar y analizar los kilogramos de residuos generados al finalizar cada turno.

## Funcionamiento del sistema

EcoPack AI contempla dos fuentes de entrada:

**1. Chat Trigger**

Permite que el operario u operador ingrese los datos del pesaje al finalizar el turno mediante una interacción conversacional.

**2. Google Sheets**

Permite incorporar registros de pesaje previamente cargados en una planilla, funcionando como una segunda fuente de información.

Los datos ingresan al workflow y atraviesan las siguientes etapas:

1. Recepción de los registros.
2. Normalización de los campos.
3. Validación de fecha, turno, categoría y peso.
4. Procesamiento mediante un AI Agent.
5. Consulta de documentación de referencia mediante RAG.
6. Clasificación y decisión sobre el tratamiento del registro.
7. Almacenamiento de los datos validados en Google Sheets.
8. Confirmación del registro o derivación para revisión.

## Arquitectura tecnológica

El proyecto integra las siguientes herramientas y componentes:

| Herramienta | Función |
|---|---|
| n8n | Plataforma de automatización del workflow |
| Chat Trigger | Primera fuente de entrada |
| Google Sheets | Segunda fuente de entrada y almacenamiento |
| Edit Fields | Normalización y transformación de datos |
| IF / Switch | Validación y control de condiciones |
| AI Agent | Interpretación y toma de decisiones |
| Ollama | Ejecución local del modelo de lenguaje |
| Qwen 2.5:1.5b | Modelo de lenguaje propuesto |
| nomic-embed-text | Modelo de embeddings |
| Vector Store | Almacenamiento y recuperación documental |
| RAG | Consulta de información contextual |
| Error Trigger | Gestión de errores de ejecución |

## AI Agent + RAG

El agente de inteligencia artificial cumple la función de asistente para el registro y clasificación de residuos.

Sus responsabilidades son:

- Interpretar los datos ingresados por los operarios.
- Reconocer las categorías de residuos contempladas.
- Consultar documentación de referencia mediante RAG.
- Detectar información ambigua o incompleta.
- Determinar si un registro puede procesarse o requiere revisión humana.
- Proporcionar confirmaciones y respuestas contextualizadas.

### Documentación utilizada en RAG

El sistema utiliza una base documental de referencia creada para el prototipo, que contiene:

- Clasificación de residuos.
- Descripción de las categorías.
- Criterios de registro y pesaje.
- Instrucciones para la validación de datos.

### ¿Por qué utilizar un AI Agent con RAG?

Un modelo de lenguaje simple puede interpretar un mensaje, pero un AI Agent permite incorporar herramientas y tomar decisiones dentro de un flujo automatizado.

La integración de RAG permite que el agente consulte información específica del proyecto antes de responder o clasificar un registro, reduciendo la dependencia de conocimientos generales del modelo.

## Modelo local: Ollama + Qwen

Se propone utilizar **Qwen 2.5:1.5b** mediante Ollama como modelo principal del agente.

La elección de un modelo local responde a los siguientes criterios:

- Reducir los costos asociados al consumo de APIs externas.
- Permitir la ejecución local durante el desarrollo y las pruebas.
- Disminuir la dependencia de proveedores externos.
- Mantener los datos de prueba dentro del entorno local.

La capacidad del modelo para utilizar herramientas y seguir instrucciones estructuradas se valida durante la implementación.

Para la recuperación documental se utiliza **nomic-embed-text** como modelo de embeddings.

## Caso de negocio y ROI estimado

La automatización busca reducir el tiempo administrativo destinado a organizar, validar y consolidar los registros de residuos.

Para estimar el beneficio se plantea un escenario hipotético:

**Supuestos:**
- Dos turnos diarios.
- Veintidós días operativos por mes.
- Diez minutos por turno para organizar y consolidar manualmente los registros.
- Cuatro minutos por turno para completar y validar los datos mediante el sistema automatizado.

| Concepto | Tiempo |
|---|---:|
| Registro manual diario | 20 minutos |
| Registro automatizado diario | 8 minutos |
| Ahorro diario | 12 minutos |
| Ahorro mensual | 4,4 horas |

Se estima una implementación inicial de 12 horas de trabajo para diseñar, configurar, probar y documentar el sistema.

Tomando como referencia el mismo costo por hora de trabajo (C):

- Costo de implementación: 12 × C.
- Ahorro mensual equivalente: 4,4 × C.
- Recuperación estimada: aproximadamente 2,7 meses.

Estos valores son supuestos y deberán validarse mediante mediciones reales. No representan datos ni ahorros comprobados de ninguna empresa.

La automatización resulta especialmente conveniente cuando existe una frecuencia elevada de registros, varias categorías de residuos y necesidad de consolidar información periódicamente.

## Manejo de errores y excepciones

El workflow contempla diferentes escenarios para evitar que se almacenen datos incorrectos.

**Caso 1: Registro incompleto**

Si el usuario no proporciona la fecha, el turno, la categoría o el peso, el sistema solicita completar la información antes de registrar los datos.

**Caso 2: Categoría desconocida o ambigua**

Si se ingresa un residuo que no pertenece a las categorías establecidas, el agente lo deriva a revisión humana en lugar de asignarle una clasificación arbitraria.

**Caso 3: Error en la consulta documental o respuesta vacía**

Si el Vector Store no responde o el agente no devuelve una respuesta válida, el sistema contempla una ruta de error para evitar el almacenamiento de información sin verificar.

## Alcance y limitaciones

Esta primera versión se enfoca exclusivamente en el registro y cuantificación de residuos por turno.

No contempla:

- Identificación de máquinas de origen.
- Detección automática de desperdicios mediante sensores.
- Conexión con maquinaria industrial.
- Determinación del destino final de los residuos.
- Cálculo de tasas de reciclaje o recuperación sin información comprobada.

Los datos utilizados para desarrollar y probar el prototipo son simulados. El proyecto no utiliza información interna, confidencial ni procedimientos operativos de empresas reales.

## Posibles mejoras futuras

Como futuras etapas de desarrollo se consideran:

- Incorporación de la identificación de máquinas de origen.
- Desarrollo de dashboards con indicadores ambientales.
- Análisis de tendencias de generación de residuos.
- Comparación histórica entre turnos.
- Identificación de oportunidades de reducción, reutilización y reciclaje.
- Integración con sistemas de gestión ambiental, previa autorización.

## Contenido del repositorio

La entrega contempla los siguientes archivos:

- `README.md`: documentación y descripción del proyecto.
- `EcoPack_AI.json`: workflow exportado desde n8n.
- `system_prompt.txt`: instrucciones completas del AI Agent.
- `documentacion_rag/`: documentos de referencia utilizados para la recuperación documental.
- `capturas/`: imágenes del workflow y de las ejecuciones de prueba.

## Tecnologías utilizadas

- n8n
- Ollama
- Qwen 2.5:1.5b
- nomic-embed-text
- Google Sheets
- AI Agent
- Retrieval-Augmented Generation (RAG)

---

**EcoPack AI — Automatización e inteligencia artificial aplicadas a la gestión de residuos industriales.**

*Proyecto académico de implementación de un agente autónomo con RAG en n8n.*
