# EcoPack AI
**Sistema inteligente de registro, validación y cuantificación de residuos en el sector de empaquetado.**

## Descripción del proyecto

**EcoPack AI** es un prototipo de automatización desarrollado en **n8n** que propone mejorar el registro y seguimiento de los residuos generados en un sector de empaquetado industrial, mediante inteligencia artificial y procesamiento automatizado de datos.

La propuesta surge de identificar una oportunidad de mejora en el registro de residuos: la falta de una cuantificación sistemática y centralizada de los diferentes materiales descartados durante los turnos de trabajo.

EcoPack AI propone incorporar una instancia de pesaje por categoría al finalizar cada turno. Los valores se ingresan digitalmente, se someten a validaciones automáticas y se almacenan en Google Sheets para facilitar su consulta y seguimiento.

El objetivo es transformar los residuos generados en información cuantificable que permita, en futuras etapas, analizar patrones y detectar oportunidades de mejora ambiental.

Los datos utilizados para el desarrollo y las pruebas son simulados. El proyecto no utiliza información interna ni confidencial de empresas reales.

## Objetivos

- Digitalizar el registro de residuos generados en el sector de empaquetado.
- Organizar los registros por fecha, turno y categoría.
- Automatizar la validación de los datos ingresados.
- Incorporar un agente de IA que consulte criterios documentados mediante RAG.
- Diferenciar registros válidos, pendientes de revisión y rechazados.
- Centralizar la información en Google Sheets.
- Generar una base organizada que permita realizar análisis posteriores.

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
| Cajas de cartón | kg |

La falta de cuantificación sistemática de todas las categorías dificulta conocer cuánto residuo se genera y cómo varía su generación a lo largo del tiempo.

**Problema identificado:** falta de un registro cuantitativo centralizado y sistemático para las diferentes categorías de residuos.

**Oportunidad de mejora:** implementar un sistema digital que permita registrar, validar y organizar los kilogramos de residuos generados por turno.

## Funcionamiento del sistema

El workflow principal recibe registros de pesaje mediante **Google Sheets Trigger**, que detecta la incorporación de nuevas filas en la planilla de entrada.

Los datos atraviesan las siguientes etapas:

1. **Recepción:** ingreso de los datos del registro.
2. **Normalización:** transformación de campos y preparación de la información.
3. **Validación determinística:** comprobación de fecha, turno, categoría y peso mediante condiciones definidas en n8n.
4. **Procesamiento mediante IA:** el AI Agent analiza el registro y consulta la documentación de referencia.
5. **Consulta documental:** recuperación de criterios mediante una base vectorial (RAG).
6. **Clasificación:** determinación de la decisión correspondiente.
7. **Almacenamiento:** distribución de los registros según su resultado.

El sistema contempla tres destinos:

- **Registros validados:** datos que cumplen los criterios establecidos.
- **Registros pendientes:** datos que requieren revisión humana o presentan alguna inconsistencia detectada durante el análisis.
- **Registros rechazados:** datos que no superan las validaciones determinísticas iniciales.

## Arquitectura tecnológica

| Herramienta | Función |
|---|---|
| n8n | Plataforma de automatización de workflows |
| Google Sheets Trigger | Detección de nuevos registros |
| Google Sheets | Entrada y almacenamiento de datos |
| Edit Fields | Normalización y transformación de campos |
| IF | Validaciones determinísticas y bifurcación del flujo |
| AI Agent | Análisis y clasificación de registros |
| Ollama | Ejecución local del modelo de lenguaje |
| Qwen 2.5:3b | Modelo de lenguaje utilizado por el agente |
| nomic-embed-text | Generación de embeddings |
| Simple Vector Store | Almacenamiento y recuperación de información documental |
| RAG | Recuperación de información contextual |

## AI Agent + RAG

El agente de inteligencia artificial cumple la función de asistente para el análisis y clasificación de los registros de residuos.

Sus responsabilidades son:

- Analizar los datos recibidos.
- Consultar obligatoriamente la base de conocimiento mediante la herramienta `consultar_base_ecopack`.
- Recuperar los criterios documentados.
- Determinar si el registro cumple las condiciones establecidas o requiere revisión.
- Devolver una respuesta estructurada en formato JSON.
- Evitar completar, modificar o inventar información faltante.

### Documentación utilizada en RAG

La base de conocimiento contiene un documento de referencia creado para el prototipo, que incluye:

- Categorías de residuos admitidas.
- Unidad de medida.
- Criterios de registro y pesaje.
- Definición de los turnos.
- Criterios de revisión y tratamiento de inconsistencias.
- Alcances y limitaciones del sistema.

### ¿Por qué utilizar un AI Agent con RAG?

Un modelo de lenguaje puede interpretar información, pero un AI Agent permite incorporar herramientas y participar en un flujo automatizado de decisiones.

La integración de RAG permite que el agente recupere información específica del proyecto antes de analizar cada registro. De esta manera, sus decisiones se apoyan en criterios documentados y no exclusivamente en conocimientos generales del modelo.

## Modelo local: Ollama + Qwen

Para el desarrollo se utiliza **Qwen 2.5:3b** mediante Ollama como modelo de lenguaje del agente.

La elección de un modelo local responde a los siguientes criterios:

- Reducir los costos asociados al consumo de APIs externas.
- Permitir la ejecución local durante el desarrollo y las pruebas.
- Disminuir la dependencia de proveedores externos.
- Mantener los datos simulados dentro del entorno local.

Para la recuperación documental se utiliza **nomic-embed-text**, encargado de generar los embeddings que permiten realizar búsquedas semánticas en la base vectorial.

## Manejo de errores y excepciones

El workflow contempla diferentes escenarios para evitar el almacenamiento de registros que no cumplen los criterios establecidos.

**Caso 1: Peso inválido**

Si el peso no es numérico o es menor que cero, el registro se deriva a `Registros_Rechazados`, indicando la etapa de validación y el motivo del rechazo.

**Caso 2: Categoría no admitida**

Si la categoría ingresada no coincide con las categorías definidas, el registro se deriva a la ruta de rechazo para su identificación y tratamiento.

**Caso 3: Turno o fecha inválidos**

Si el turno no corresponde a T1 o T2, o la fecha no tiene un formato válido, el registro se deriva a la salida de rechazados.

**Caso 4: Registro que requiere revisión humana**

Si el agente detecta una inconsistencia o no puede determinar que el registro cumple los criterios, lo clasifica como `REQUIERE_REVISION` y se almacena en `Registros_Pendientes`.

**Caso 5: Error en la consulta documental**

Si no es posible recuperar información de la base de conocimiento, el agente debe devolver una respuesta de revisión en lugar de validar el registro sin consultar los criterios.

## Caso de negocio y ROI estimado

La automatización busca reducir el tiempo administrativo destinado a organizar, validar y consolidar los registros de residuos.

Para estimar un posible beneficio se plantea un escenario hipotético:

**Supuestos:**
- Dos turnos diarios.
- Veintidós días operativos por mes.
- Diez minutos por turno destinados a organizar y consolidar manualmente los registros.
- Cuatro minutos por turno para completar y validar los datos mediante el sistema automatizado.

| Concepto | Tiempo |
|---|---:|
| Registro manual diario | 20 minutos |
| Registro automatizado diario | 8 minutos |
| Ahorro diario estimado | 12 minutos |
| Ahorro mensual estimado | 4,4 horas |

Se considera una implementación inicial de 12 horas de trabajo para diseñar, configurar, probar y documentar el sistema.

Tomando como referencia el mismo costo por hora de trabajo (C):

- Costo de implementación: 12 × C.
- Ahorro mensual equivalente: 4,4 × C.
- Recuperación estimada: aproximadamente 2,7 meses.

Estos valores son supuestos de simulación y deberán validarse mediante mediciones reales. No representan ahorros comprobados de ninguna empresa.

## Alcance y limitaciones

Esta primera versión se enfoca en el registro, validación y organización de residuos por turno.

No contempla:

- Pesaje físico automático.
- Identificación de máquinas de origen.
- Detección de desperdicios mediante sensores.
- Conexión con maquinaria industrial.
- Determinación del destino final de los residuos.
- Cálculo de tasas de reciclaje o recuperación sin información comprobada.

Los pesos son ingresados manualmente y el sistema no realiza mediciones físicas ni presupone que los residuos sean reciclados o reutilizados.

## Posibles mejoras futuras

Como futuras etapas de desarrollo se consideran:

- Incorporación de una entrada conversacional mediante Chat Trigger para permitir el ingreso de registros en lenguaje natural.
- Desarrollo de dashboards con indicadores ambientales.
- Análisis de tendencias de generación de residuos.
- Comparación histórica entre turnos.
- Identificación de oportunidades de reducción, reutilización y reciclaje.
- Incorporación de la identificación de máquinas de origen.
- Integración con sistemas de gestión ambiental, previa autorización.

## Contenido del repositorio

El repositorio incluye los archivos necesarios para documentar y reproducir el prototipo:

- `README.md`: descripción y documentación general.
- `prompt.md`: instrucciones del AI Agent.
- `workflows/gestion_residuos.json`: workflow principal.
- `workflows/base_conocimiento.json`: workflow de carga de la base documental.
- `knowledge/criterios_ecopack.txt`: documento de referencia utilizado en RAG.
- `screenshots/`: capturas de la arquitectura y configuración del sistema.

## Tecnologías utilizadas

- n8n
- Ollama
- Qwen 2.5:3b
- nomic-embed-text
- Google Sheets
- AI Agent
- Simple Vector Store
- Retrieval-Augmented Generation (RAG)
---

**EcoPack AI — Automatización e inteligencia artificial aplicadas a la gestión de residuos industriales.**

*Proyecto académico de implementación de un agente autónomo con RAG en n8n.*
