---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: modo agente →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma determinada o existe información de fondo que Copilot debería conocer, debes asegurarte de que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar orientación sobre la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas;
- generarás el primer conjunto de datos de filtrado con las instrucciones actuales;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma solicitud y observarás cómo el código adopta el nuevo estándar;
- confirmarás la actualización y la porción de filtrado en `main`.

> [!CAUTION]
> El código generado puede divergir de los estándares establecidos. Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no conseguir una salida idéntica.

## Archivos de instrucciones

### Escenario

Como cualquier buena organización de desarrollo, Tailspin Toys tiene directrices y requisitos:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener una apariencia moderna.
- La documentación debe incluir comentarios TSDoc.
- Cada archivo debe comenzar con comentarios que describan su propósito.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivo.

Hay dos tipos:

- `.github/copilot-instructions.md`, aplicado a todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, aplicables a lenguajes, tipos de archivo o tareas concretas.

### Buenas prácticas para gestionar archivos de instrucciones

- Usa instrucciones claras y específicas.
- Mantén separadas las reglas globales y las reglas limitadas a rutas.
- Incluye ejemplos cuando el resultado esperado no sea obvio.
- Revisa las instrucciones cuando cambien las prácticas del proyecto.

## Explora los archivos de instrucciones personalizadas del proyecto

Abre `.github/copilot-instructions.md`, `.github/instructions/unit-tests.instructions.md` y `.github/instructions/drizzle.instructions.md`. Comprueba cómo el campo `applyTo` limita las instrucciones a determinadas rutas.

## Crea una rama para los cambios

Abre el terminal integrado y crea una rama nueva para el ejercicio:

```bash
git checkout main
git pull --ff-only
git checkout -b game-filters-vscode
```

## Usa Copilot Chat antes de actualizar las instrucciones

Abre Copilot Chat en modo agente y pide al asistente que genere el primer conjunto de datos de filtrado, por ejemplo una función auxiliar de editores. Usa las instrucciones existentes y observa el resultado.

## Añade un nuevo estándar de repositorio

Actualiza `.github/copilot-instructions.md` para exigir comentarios TSDoc en el TypeScript nuevo y conservar los estándares de formato y lint.

## Vuelve a ejecutar la solicitud y observa el cambio

Reinicia la conversación o inicia una nueva sesión y repite la solicitud en el mismo estado del proyecto. Compara el código generado y verifica que se hayan aplicado las nuevas instrucciones.

## Confirma las instrucciones y envía la rama

Revisa las diferencias, confirma las actualizaciones y envía la rama a GitHub.

## Crea y fusiona una solicitud de incorporación de cambios

Abre una solicitud de incorporación de cambios, espera a que terminen las comprobaciones y revisa los cambios antes de fusionarla en `main`.

## Resumen y próximos pasos

Has explorado las instrucciones personalizadas, observado su efecto en el código generado y aplicado un nuevo estándar al proyecto.

## Recursos

- [Instrucciones personalizadas de GitHub Copilot][instruction-files]
- [Buenas prácticas para instrucciones personalizadas][instructions-best-practices]

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
