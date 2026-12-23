---
title: "Lección 2 - Añadir valoraciones con estrellas: una mejora rápida"
description: "Usa Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y fusionarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Lo mantendremos pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero las tarjetas de juego de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada con Copilot en una rama de característica;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y fusionarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas y esta ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de juego de la página principal solo muestran el título, la categoría, el editor y la descripción. Como preparación, pedirás al agente que muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git que tengas activados en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas permiten volver a la misma discusión más tarde, mientras que los archivos y la rama siguen siendo el estado ordinario de Git en el disco.

Dentro de una conversación verás tres elementos: tus solicitudes y las respuestas del agente, la actividad de las herramientas del agente mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

Empecemos una nueva conversación para implementar la función.

1. Vuelve al codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si aún no está abierto, inicia Copilot con este comando:

   ```bash
   copilot --yolo
   ```

4. Inicia una nueva sesión con el comando de barra `/new` y pulsa <kbd>Enter</kbd>.
5. Usa esta solicitud para pedir el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, encuentra los archivos que muestran los detalles del juego y crea el código necesario. ¡Ya has añadido una nueva función con Copilot CLI!

## Revisa las diferencias

Todos los cambios generados por IA deben revisarse antes de fusionarse, incluso los pequeños. Exploremos los cambios desde Copilot CLI.

1. Introduce `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones ejecutadas por Copilot y pídele que corrija los errores.
5. Cuando hayas terminado la revisión, pulsa <kbd>Esc</kbd> para salir de la pantalla de diferencias.

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilístico, no determinista. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

Por supuesto, no debemos limitararnos a leer el código y suponer que funciona. Pediremos a Copilot que inicie el sitio web para examinar la interfaz de usuario actualizada en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las valoraciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor que ha iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y fusiona tu primera solicitud de incorporación de cambios

¡Ya has creado la función! Ahora crea una solicitud de incorporación de cambios (PR) para incorporar el nuevo código al proyecto.

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía el commit existente al crear la PR y muestra su URL.
3. Abre la PR manteniendo pulsadas las teclas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la URL que muestra Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté lista, selecciona **Merge pull request** y confirma la fusión.
6. Vuelve al codespace y sale de Copilot CLI con `/exit`.
7. Actualiza tu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

¡Enhorabuena! Has publicado tu primer cambio con GitHub Copilot CLI. Concretamente:

- has iniciado una conversación centrada con Copilot en una rama de característica;
- has indicado al agente que realizara un cambio pequeño en las tarjetas de juego;
- has revisado el cambio con `/diff`;
- has ejecutado la aplicación para confirmar la valoración con estrellas en un navegador reenviado;
- has abierto y fusionado tu primera solicitud de incorporación de cambios.

A continuación, [comenzarás desde la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para crear una función mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
