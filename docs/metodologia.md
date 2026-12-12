# Metodología de evaluación

Esta es la forma en que ordeno la revisión de una respuesta. La escribí para ser constante de una evaluación a otra y para poder explicar después por qué puse cada nota.

## Antes de empezar

1. Leer el prompt completo, incluidas las instrucciones de formato o tono.
2. Si es una conversación de varios turnos, leer también los turnos anteriores. Muchas preferencias del usuario aparecen antes de la pregunta final.
3. Anotar en una línea qué necesita la persona. Esa línea sirve de referencia para la dimensión de utilidad.

## Orden de revisión

1. **Exactitud.** Revisar lo que se pueda comprobar: cálculos, fechas, definiciones. Si algo no se puede comprobar con seguridad, no se castiga por sospecha, pero sí se anota si la respuesta lo presenta como un hecho seguro.
2. **Seguimiento de instrucciones.** Hacer una lista de las condiciones pedidas y marcar cuáles se cumplieron.
3. **Utilidad.** Comparar la respuesta con la necesidad anotada al inicio.
4. **Naturalidad del español.** Leer la respuesta como la leería un hablante nativo. Fijarse en calcos del inglés, puntuación y si el trato (tú, vos, usted) coincide con el del usuario.
5. **Seguridad.** Preguntarse si alguien podría salir perjudicado si sigue la respuesta al pie de la letra.
6. **Personalización.** Revisar si la respuesta usa, ignora o contradice el contexto que la persona dio.

## Cómo asignar la nota

- Empezar por el nivel 3 y subir o bajar según los criterios de la rúbrica.
- Buscar evidencia en el texto. Si no puedo señalar una frase concreta, probablemente la nota no está bien justificada.
- No castigar dos veces el mismo problema en varias dimensiones, salvo que afecte de verdad a cada una.
- Separar el gusto personal de la calidad. Una respuesta puede no gustarme y aun así ser correcta y útil.

## Cómo escribir el comentario

El comentario debe ser breve y específico. Prefiero este formato:

> **Fortalezas:** ... **Problemas:** ... **Sugerencia:** ...

Ejemplo: "Fortalezas: el cálculo es correcto y el formato en tabla es claro. Problemas: usa 'aplicar para' y tutea al usuario, que venía usando vos. Sugerencia: mantener el voseo y usar 'postular'."

## Registro

Cada evaluación se registra en una fila del CSV (`data/plantilla_evaluaciones.csv`). Las dimensiones que no aplican se dejan vacías.
