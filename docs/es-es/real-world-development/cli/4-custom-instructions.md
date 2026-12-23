---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo qué código quieres, sino cómo debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que utilizó Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones limitadas a una ruta;
- actualizarás el archivo de instrucciones para garantizar el cumplimiento de los estándares de programación;
- observarás el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena organización de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores devueltos con TSDoc/JSDoc, incluida una dependencia `db` inyectada cuando exista.
- Los componentes reutilizables de Astro deben documentar sus contratos `Props` y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las reglas existentes de formato y lint.

Los archivos de instrucciones garantizarán que Copilot tenga la información necesaria para realizar las tareas de acuerdo con estas prácticas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones, bibliotecas e incluso los tipos de comentarios que quieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos.

Hay dos tipos de archivo de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos de instrucciones personalizadas del proyecto

El proyecto inicial ya incluye una serie de archivos de instrucciones. Explorémoslos antes de realizar cambios para observar su impacto.

1. Vuelve al codespace.
2. En el editor de Codespaces, pero no en el terminal, abre `.github/copilot-instructions.md`.
3. Examina la breve descripción del proyecto y sus pautas de programación. Estas instrucciones se aplican a todas las interacciones con Copilot en el repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Verás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y otros temas.
5. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` de la parte superior, que establece un patrón que determina a qué archivos se aplica.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y archivos existentes del proyecto. Así puedes dividir conjuntos grandes en archivos reutilizables y señalar a Copilot ejemplos que seguir.

## Actualiza los archivos de instrucciones según la orientación del equipo

Los archivos existentes son un buen comienzo, pero falta algo. Modifica el archivo principal `copilot-instructions.md` para garantizar que el TypeScript recién generado incluya comentarios TSDoc.

1. En `.github/copilot-instructions.md`, busca la sección titulada **Code formatting guidance**, situada alrededor de la línea 35.
2. Añade este elemento como último punto:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Usa la orientación actualizada

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación de filtrado y reanúdala para que Copilot inicie con la nueva orientación sin perder el contexto de la función.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` esté activada.
3. Pide a Copilot que aplique la orientación actualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Comprueba que los nuevos comentarios TSDoc expliquen con precisión el código.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu función:

- exploraste cómo llegan al agente las instrucciones del repositorio y las limitadas a rutas;
- actualizaste el archivo de instrucciones para garantizar los estándares de programación;
- comprobaste el impacto de las instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para que el lint y las pruebas se ejecuten de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
