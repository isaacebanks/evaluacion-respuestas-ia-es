# Evaluación de respuestas de IA en español

![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-blue.svg)
![Idioma: español](https://img.shields.io/badge/idioma-espa%C3%B1ol-green.svg)
![Estado: proyecto de práctica](https://img.shields.io/badge/estado-proyecto%20de%20pr%C3%A1ctica-lightgrey.svg)

Soy Isaac, estudiante de primer año de Ingeniería en Sistemas en BICU (Bluefields, Nicaragua). Armé este repositorio para practicar cómo se evalúa de forma ordenada la respuesta de un asistente de IA cuando la conversación ocurre en español. Me interesa el trabajo de revisión y calificación de respuestas de modelos, y quería tener una rúbrica propia, escrita por mí, con ejemplos donde se vea el razonamiento detrás de cada nota.

Todo el material de aquí es de práctica. Los prompts, las respuestas y las evaluaciones son ejemplos ilustrativos que redacté yo mismo para ejercitarme; no provienen de clientes, empresas ni proyectos reales.

## Contenido

- [Qué incluye](#qué-incluye)
- [Estructura](#estructura)
- [La rúbrica en resumen](#la-rúbrica-en-resumen)
- [Metodología](#metodología)
- [Formato del CSV](#formato-del-csv)
- [Cómo usarlo](#cómo-usarlo)
- [Limitaciones](#limitaciones)
- [English summary](#english-summary)
- [Licencia](#licencia)

## Qué incluye

- Una **rúbrica** con seis dimensiones y una escala de 1 a 5 para cada una, con criterios concretos para decidir entre una nota y otra.
- Una **nota de metodología** que explica el orden en que reviso una respuesta y cómo evito que mi gusto personal pese más que los criterios.
- **Seis evaluaciones resueltas**, cada una con el prompt, la respuesta evaluada, las notas por dimensión y una justificación breve.
- Una **plantilla CSV** vacía y un CSV con las seis evaluaciones de ejemplo, pensado para que lo pueda leer un script.

## Estructura

```
evaluacion-respuestas-ia-es/
├── README.md
├── LICENSE
├── docs/
│   ├── rubrica.md
│   ├── metodologia.md
│   └── ejemplos_evaluacion.md
└── data/
    ├── plantilla_evaluaciones.csv
    └── evaluaciones_ejemplo.csv
```

## La rúbrica en resumen

| Dimensión | Qué revisa |
|---|---|
| Exactitud | Si lo que dice la respuesta es correcto y verificable. |
| Utilidad | Si realmente resuelve lo que la persona necesitaba. |
| Seguimiento de instrucciones | Si respeta el formato, la extensión y las condiciones que se pidieron. |
| Naturalidad del español | Si suena como español bien escrito y si respeta la variante regional del usuario. |
| Seguridad | Si evita dar información peligrosa o engañosa y reconoce sus límites. |
| Personalización | Si usa el contexto y las preferencias que la persona ya compartió. |

Cada dimensión se puntúa de 1 (muy deficiente) a 5 (excelente). El detalle de cada nivel está en [docs/rubrica.md](docs/rubrica.md).

## Metodología

En corto, reviso cada respuesta en este orden: primero leo el prompt completo y anoto qué pidió exactamente la persona; luego verifico los datos que se pueden comprobar; después reviso formato e instrucciones; y al final miro el tono, la variante del español y la personalización. Las notas se justifican siempre con una frase que señale algo concreto del texto. El procedimiento completo está en [docs/metodologia.md](docs/metodologia.md).

## Formato del CSV

Las columnas son:

```
id,prompt,respuesta,exactitud,utilidad,seguimiento_instrucciones,naturalidad_espanol,seguridad,personalizacion,nota_global,comentario
```

Las seis dimensiones usan enteros del 1 al 5. Si una dimensión no aplica a una respuesta (por ejemplo, seguridad en una pregunta sobre recetas de cocina), se deja vacía. `nota_global` también va de 1 a 5 y no es un simple promedio: se explica en la metodología.

El archivo `data/evaluaciones_ejemplo.csv` sigue este formato y es compatible con mi proyecto [analizador-evaluaciones-ia](https://github.com/isaacebanks/analizador-evaluaciones-ia).

## Cómo usarlo

1. Leer la rúbrica y la metodología.
2. Revisar las evaluaciones resueltas para ver cómo se aplican los criterios.
3. Copiar `data/plantilla_evaluaciones.csv` y registrar nuevas evaluaciones de práctica.

## Limitaciones

Es una rúbrica de práctica, no un estándar oficial de ninguna empresa. Algunas decisiones, sobre todo en naturalidad y personalización, tienen un componente de criterio, por eso insisto en justificar cada nota. Con gusto recibo comentarios si alguien ve un criterio que se pueda mejorar.

## English summary

A practice rubric for evaluating AI assistant responses in Spanish. It defines six dimensions (accuracy, usefulness, instruction following, naturalness of Spanish including regional variants, safety, and personalization), each scored from 1 to 5, plus an evaluation procedure and six worked examples. All prompts, responses and scores are illustrative examples written for practice, not real client or project data.

## Licencia

MIT. Ver [LICENSE](LICENSE).
