---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: agente en la nube de Copilot →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma determinada o existe información de fondo que Copilot debería conocer, debes asegurarte de que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot comprenda no solo qué quieres hacer, sino cómo quieres hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos limitados a determinadas rutas;
- añadirás un nuevo estándar de repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los itinerarios de VS Code y CLI, aquí no ejecutarás una comprobación de antes y después: el agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que el efecto es más difícil de observar en tiempo real. Verás la influencia del archivo de instrucciones al revisar las solicitudes de incorporación de cambios que produzca el agente.

## Archivos de instrucciones

### Escenario

Como cualquier buena organización de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener una apariencia moderna.
- La documentación del código debe incluir comentarios TSDoc.
- Cada archivo debe comenzar con comentarios que describan su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas según estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones, bibliotecas e incluso tipos de comentarios. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos.

Hay dos tipos de archivo:

- `.github/copilot-instructions.md`, enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que se puede crear para tareas o tipos de archivo concretos.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén las instrucciones claras y breves.
- Limita las instrucciones específicas a las rutas que deban afectarlas.
- Utiliza ejemplos cuando sea necesario.
- Revisa periódicamente las instrucciones y elimina las obsoletas.

## Explora los archivos de instrucciones personalizadas del proyecto

En el repositorio, abre `.github/copilot-instructions.md` y `.github/instructions/unit-tests.instructions.md`. Revisa el campo `applyTo`, las convenciones de TypeScript y las expectativas de documentación.

## Añade un nuevo estándar de repositorio

Actualiza `.github/copilot-instructions.md` para incluir un estándar nuevo. Por ejemplo, exige comentarios TSDoc en las funciones exportadas y conserva los comentarios de encabezado solicitados por el equipo.

## Confirma, envía y fusiona la actualización de instrucciones

Confirma el archivo actualizado, envía la rama y abre una solicitud de incorporación de cambios. Revisa la solicitud y fusiona el cambio antes de asignar trabajo al agente en la nube.

## Resumen y próximos pasos

Has explorado cómo las instrucciones personalizadas proporcionan contexto al agente en la nube y has añadido un estándar nuevo al repositorio. Estas instrucciones seguirán el trabajo realizado por el agente y podrás comprobar su efecto al revisar las solicitudes de incorporación de cambios.

## Recursos

- [Archivos de instrucciones para Copilot][instruction-files]
- [Buenas prácticas para instrucciones personalizadas][instructions-best-practices]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
