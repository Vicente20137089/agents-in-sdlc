---
title: "Ejercicio 2 - Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Escenario

El catálogo de Tailspin Toys crece y los usuarios necesitan filtrar juegos por categoría y editor. Utilizarás el modo agente de Copilot Chat para explorar el backlog, revisar las instrucciones y crear la función.

## Ejecutar el sitio web de Tailspin Toys

Antes de implementar cambios, arranca el sitio y familiarízate con su comportamiento actual.

### Iniciar el sitio

Desde el terminal integrado, instala las dependencias si hacen falta y ejecuta el comando de desarrollo del proyecto. Cuando el puerto `4321` esté disponible, abre el sitio desde Codespaces.

### Explorar el sitio

Navega por el catálogo y anota cómo se muestran las categorías, los editores y los resultados vacíos.

## Explora el backlog con Copilot

Abre Copilot Chat, cambia al modo agente y pide que revise las incidencias relevantes. Selecciona la incidencia que solicita el filtrado por categoría y editor.

## Revisa los archivos de instrucciones

Antes de pedir cambios, revisa `.github/copilot-instructions.md` y los archivos de `.github/instructions/` para comprender las convenciones de Astro, datos y pruebas.

## Implementa la funcionalidad de filtrado

Pide a Copilot que implemente el filtrado según la incidencia. Haz que tenga en cuenta:

- filtros independientes y combinados;
- el estado vacío;
- el restablecimiento de filtros;
- pruebas automatizadas.

Revisa `/diff` o las diferencias en el editor, prueba la aplicación y pide correcciones cuando sean necesarias.

## Resumen y próximos pasos

Has utilizado el modo agente para coordinar cambios en la interfaz, la capa de datos y las pruebas. Continúa con Playwright MCP para validar la función en un navegador.

### Exploración opcional: implementar paginación

Como ejercicio opcional, pide a Copilot que implemente paginación para la lista de juegos y añade pruebas adecuadas.

## Recursos

- [Modo agente de GitHub Copilot][agent-mode]
- [Copilot Chat en VS Code][copilot-chat]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[copilot-chat]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
