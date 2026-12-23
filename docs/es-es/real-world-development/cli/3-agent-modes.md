---
title: "Lección 3 - Modos de agente: Plan y Autónomo"
description: "Usa Plan para acordar un enfoque, Autónomo para crear el filtrado desde una incidencia e Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezaste añadiendo una función pequeña al proyecto, pero los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI está diseñado para integrarse en el flujo de trabajo existente de una organización y ayudarte a crear las cosas correctas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: comenzarás a partir de una incidencia, validarás que el código sea correcto y que la función se comporte como se espera y, finalmente, la fusionarás en el proyecto.

> [!NOTE]
> Continuarás con la misma conversación y rama a lo largo del flujo de trabajo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los tipos de archivo, pero aquí utilizamos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación con Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la nueva función con el modo Autónomo;
- revisarás el código;
- validarás la función manualmente en un navegador reenviado.

A medida que continúes con esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan limitar los juegos por categoría y editor. La incidencia del backlog describe la función, pero detalles como la combinación de categorías requieren acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con el modo Autónomo.

## Contexto

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos; de hecho, los hace aún más importantes. La mayoría de los desarrolladores sigue un proceso parecido a este:

1. Partir de una incidencia registrada que describa lo que hay que hacer.
2. Crear un plan de lo que debe construirse.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva función.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua haya finalizado correctamente, fusionarlo.

> [!NOTE]
> Los detalles exactos varían según el equipo y la organización, pero la mayoría es una variante del proceso anterior.

Al ceñirte a este enfoque, te aseguras de que el código generado por IA cumpla los requisitos establecidos y pase el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre los modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autónomo para implementarlo.

## Empieza desde la incidencia

Antes de empezar el trabajo de filtrado, vuelve al codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve al codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones con estrellas esté fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la solicitud y volver a la pestaña **Session**.

Observa que la solicitud comienza con `#7` o un número parecido. El símbolo `#` permite incorporar una incidencia o solicitud de incorporación de cambios de GitHub al contexto.

## Planifica la función de filtrado

Planificar te permite definir el enfoque de implementación de una función o tarea antes de entregarla a Copilot. Para cualquier tarea compleja, conviene dedicar tiempo a planificar. Cambia al modo Plan y pide a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador bajo la solicitud muestra **Plan**.
2. Después de la referencia a la incidencia añadida antes, introduce esta solicitud:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empezará a elaborar el plan. Primero explorará el proyecto y después determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacerte preguntas sobre el funcionamiento del filtrado. Respóndelas según tus preferencias.
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Autoriza el modo Autónomo

Con el plan escrito y revisado, ya puedes implementarlo. Deja que Copilot haga su trabajo usando el modo Autónomo.

1. Selecciona **Accept plan and build on autopilot (recommended)**, o la opción con una etiqueta similar de la versión que tengas instalada.
2. Confirma que el indicador bajo la solicitud muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debes revisarlo antes de fusionarlo, como harías con cualquier otro código.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactivo. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva función

El código parece correcto, pero ¿funciona? Inicia la aplicación como hiciste antes y abre el sitio a través del puerto reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y los resultados vacíos coinciden con la incidencia y tus decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has usado distintos modos de conversación para crear y revisar una función. En esta lección:

- iniciaste una nueva conversación con Copilot desde una incidencia de GitHub;
- definiste los requisitos en el modo Plan;
- implementaste la función con el modo Autónomo;
- revisaste el código;
- validaste la función manualmente en un navegador reenviado.

A continuación, profundizaremos en la generación de código y en el cumplimiento de prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Modo Autónomo en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
