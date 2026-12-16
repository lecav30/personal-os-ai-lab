Vamos a estructurarlo como un **roadmap práctico de formación en AI Engineering**, en el que cada sesión tenga un resultado tangible que posteriormente podamos incorporar a Personal OS.

Considerando que ya tienes experiencia desarrollando software y conocimientos básicos de Python por la maestría, evitaremos dedicar tiempo a aprender programación desde cero.

# Roadmap 01 — LLM Engineering Fundamentals

**Objetivo:** desarrollar por tu cuenta un prototipo capaz de interpretar transacciones financieras mediante un LLM, validar sus respuestas y medir su desempeño.

| Sesión | Tema                    | Entregable                                 |  Duración |
| ------ | ----------------------- | ------------------------------------------ | --------: |
| 1      | LLM Fundamentals        | Primera llamada a un LLM desde Python      | 45–60 min |
| 2      | Prompt Engineering      | Extractor de transacciones                 | 45–60 min |
| 3      | Structured Outputs      | Respuestas estructuradas y tipadas         |    60 min |
| 4      | Validation & Guardrails | Validador de propuestas                    |    60 min |
| 5      | LLM Evaluation          | Comparación con el parser determinista     | 60–90 min |
| 6      | Production Integration  | Integración con Personal OS mediante Codex |    60 min |

## Preparación del entorno

No trabajaremos inicialmente dentro del monorepo. Crearemos un pequeño laboratorio independiente llamado `personal-os-ai-lab`.

Puedes hacerlo en tu Mac o en WSL.

```
mkdir personal-os-ai-lab
cd personal-os-ai-lab

python3 -m venv .venv
source .venv/bin/activate

python -m pip install openai pydantic python-dotenv pytest
```

La estructura final del laboratorio podría ser:

```
personal-os-ai-lab/
├── .env
├── .gitignore
├── main.py
├── schemas.py
├── extractor.py
├── validator.py
├── evaluate.py
├── datasets/
│   └── quick_capture.json
└── tests/
```

No necesitas generar todos estos archivos todavía. Los iremos creando conforme avancemos.

---

## Sesión 1 — LLM Fundamentals

**Objetivo:** entender cómo una aplicación se comunica con un modelo de lenguaje.

### Conceptos que estudiarás

| Concepto       | Pregunta que deberías poder responder                                     |
| -------------- | ------------------------------------------------------------------------- |
| Inference      | ¿Qué sucede cuando envío un prompt?                                       |
| Tokenization   | ¿Cómo representa el modelo el texto?                                      |
| Context window | ¿Cuánta información puede procesar?                                       |
| Model          | ¿Cómo selecciono un modelo para una tarea?                                |
| Instructions   | ¿Cómo condiciono el comportamiento del modelo?                            |
| Temperature    | ¿Cómo afecta la variabilidad de las respuestas en modelos que la admiten? |
| Token usage    | ¿Cómo se relaciona el consumo con los costos?                             |

### Ejercicio práctico

Construirás un programa en Python que reciba el siguiente texto:

> Ayer gasté 50 soles en un restaurante.

Y lo envíe a un LLM mediante una API.

Después deberás:

1. Mostrar la respuesta en la terminal.
2. Identificar el modelo utilizado.
3. Medir cuánto demoró la solicitud.
4. Consultar los tokens consumidos.
5. Cambiar el mensaje y observar cómo varía la respuesta.

**Recurso de estudio:** [OpenAI — Developer Quickstart](https://developers.openai.com/api/docs/quickstart).

Para utilizar la API de OpenAI necesitarás configurar una clave y verificar la facturación de la plataforma, que es independiente de tu suscripción a ChatGPT Plus.

**Criterio de éxito:** ser capaz de consumir un LLM sin utilizar LangChain, LangGraph ni otros frameworks de alto nivel.

---

## Sesión 2 — Prompt Engineering

**Objetivo:** pasar de un modelo conversacional a un modelo que resuelve una tarea específica.

### Conceptos

- Instrucciones del sistema y mensajes del usuario.
- Zero-shot prompting.
- Few-shot prompting.
- Restricciones de comportamiento.
- Manejo de información ambigua.
- Prompt injection.

### Ejercicio práctico

Probarás tres instrucciones diferentes para interpretar el mismo mensaje:

> Gasté 35 soles en comida con BBVA.

1. Una instrucción genérica.
2. Una instrucción que especifique los campos que debe extraer.
3. Una instrucción acompañada de ejemplos de resultados esperados.

Compararás la precisión y consistencia de las respuestas.

También evaluarás entradas como:

```
Gasté 20 soles en comida y 10 en taxi.
Transferí 100 soles de BBVA a Interbank.
Compré una camisa por $50.
```

**Criterio de éxito:** comprender por qué un buen prompt debe indicar qué hacer cuando falta información, en lugar de incentivar al modelo a inventarla.

---

## Sesión 3 — Structured Outputs

**Objetivo:** conseguir que el LLM produzca datos que puedan ser procesados por una aplicación.

En lugar de obtener texto libre, buscaremos una estructura como esta:

```
{
  "intent": "EXPENSE",
  "amount": "35.00",
  "currency": "PEN",
  "description": "Comida",
  "accountMention": "BBVA",
  "ambiguities": []
}
```

### Conceptos

- JSON Schema.
- Structured Outputs frente a JSON generado mediante prompts.
- Tipos, enums y campos opcionales.
- Pydantic.
- Respuestas incompletas y errores del modelo.

### Ejercicio práctico

Crearás un modelo de Pydantic que represente la estructura de una propuesta financiera y lo utilizarás para solicitar una respuesta estructurada al LLM.

Es algo conceptualmente parecido a trabajar con Zod y TypeScript, tecnologías con las que ya estás familiarizado.

**Recurso de estudio:** [OpenAI — Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs).

Structured Outputs permite restringir las respuestas completas del modelo a un esquema, pero no garantiza que los datos sean semánticamente correctos ni que cumplan las reglas del negocio.

**Criterio de éxito:** transformar lenguaje natural en un objeto tipado sin depender únicamente de instrucciones para generar JSON.

---

## Sesión 4 — Validation & Guardrails

**Objetivo:** comprender por qué nunca debemos confiar directamente en la salida de un LLM.

Desarrollarás una función de validación que compruebe:

- Montos positivos y válidos.
- Monedas permitidas.
- Campos obligatorios.
- Intenciones soportadas.
- Datos ambiguos.
- Respuestas incompletas.

Por ejemplo, una respuesta puede tener una estructura JSON perfectamente válida y contener un monto negativo o una cuenta inexistente.

El proceso quedará así:

````
```mermaid
flowchart LR
    A[LLM] --> B[Schema validation]
    B --> C[Business validation]
    C --> D{Valid?}
    D -->|Yes| E[Proposal]
    D -->|No| F[Needs review]
```
````

**Criterio de éxito:** distinguir entre la validez estructural, la corrección semántica y la validez de negocio.

Esta sesión tendrá una relación directa con las correcciones que acabamos de implementar en Personal OS.

---

## Sesión 5 — LLM Evaluation

**Objetivo:** comprobar si la nueva solución mejora realmente nuestro parser determinista.

Recuperaremos los 21 casos sintéticos que Codex preparó y evaluaremos el LLM con los mismos criterios.

| Métrica                                     | Parser original | Parser mejorado |         LLM |
| ------------------------------------------- | --------------: | --------------: | ----------: |
| Exact match                                 |           10/21 |           11/21 | Por evaluar |
| Unsafe false completions                    |            8/21 |            7/21 | Por evaluar |
| Transferencias incorrectamente clasificadas |             1/1 |             0/1 | Por evaluar |
| Ambigüedades enviadas a revisión            |             1/4 |             2/4 | Por evaluar |

También mediremos:

- Latencia.
- Consumo de tokens.
- Costo por interpretación.
- Consistencia entre ejecuciones.
- Errores y alucinaciones.

Construirás el script de evaluación utilizando Python y, si resulta útil, pandas para analizar los resultados.

**Criterio de éxito:** poder justificar con evidencia si conviene utilizar el parser determinista, el LLM o una combinación de ambos.

---

## Sesión 6 — Integración con Personal OS

Una vez comprendido el funcionamiento del prototipo, volveremos a trabajar con Codex para trasladar lo aprendido al ecosistema TypeScript mediante Vercel AI SDK.

No implementaremos nuevamente toda la lógica de Finanzas. Reutilizaremos Quick Capture, sus casos de uso y sus validaciones existentes.

Esta etapa te permitirá aprender cómo llevar un prototipo de IA hacia una aplicación real.

# Roadmap posterior

Cuando completemos estas sesiones, continuaremos con las demás capacidades.

| Etapa | Competencia                   | Aplicación                              |
| ----- | ----------------------------- | --------------------------------------- |
| 01    | LLM Engineering Fundamentals  | Smart Capture                           |
| 02    | Tool Calling                  | Asistente de consultas financieras      |
| 03    | RAG y Embeddings              | Base de conocimiento financiero         |
| 04    | Agentic Workflows y LangGraph | Agente con múltiples pasos              |
| 05    | Cloud y LLMOps                | Despliegue, monitorización y evaluación |

## ¿Por dónde empezamos hoy?

Por la **sesión 1**, sin necesidad de enviarle más tareas a Codex.

Tus primeras acciones serán:

- [ ] Crear el laboratorio de Python.
- [ ] Configurar el entorno virtual.
- [ ] Elegir un proveedor de LLM.
- [ ] Configurar el acceso a su API.
- [ ] Ejecutar tu primera solicitud desde Python.
- [ ] Analizar e interpretar la respuesta.

He elegido inicialmente OpenAI por la sencillez de su SDK y documentación, pero podemos trabajar con otro proveedor o un modelo local si prefieres evitar costos de API.

A partir de aquí actuaré también como tu instructor: te explicaré los conceptos, te plantearé ejercicios y revisaré tus implementaciones, procurando que seas tú quien escriba el código y comprenda las decisiones técnicas.
