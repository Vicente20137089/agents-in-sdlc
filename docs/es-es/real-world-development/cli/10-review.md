---
title: "Lección 10 - Recapitulación y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo de trabajo en Tailspin Toys:

- preparaste un codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada.
- añadiste valoraciones con estrellas, revisaste el resultado en un navegador reenviado y fusionaste manualmente tu primera solicitud de incorporación de cambios (PR).
- partiste de la incidencia de filtrado, definiste el enfoque en el modo Plan, lo implementaste en el modo Autónomo y lo revisaste en el modo Interactivo.
- orientaste al agente con instrucciones personalizadas y personalizaste la habilidad `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadiste el servidor de Model Context Protocol (MCP) de Playwright y lo usaste para explorar el filtrado en un navegador real.
- creaste y seleccionaste un agente personalizado de control de calidad para evaluar requisitos, cobertura, resultados de la habilidad y evidencias del navegador.
- revisaste el cambio completo de filtrado y autorizaste Agent Merge para fusionar la PR.
- exploraste comandos de barra para contexto, modelos, uso compartido y delegación opcional al agente en la nube.

## Qué has publicado

El taller tiene dos hitos de PR, cada uno en su propia rama basada en `main` actualizado:

1. **Valoraciones con estrellas:** muestra el `starRating` existente y un estado explícito de sin valorar en las tarjetas de juego.
2. **Filtrado y flujo de calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de control de calidad e incluye las pruebas correspondientes.

Desde la planificación del filtrado hasta la apertura de la PR, has utilizado la misma conversación y rama. Hemos combinado ese trabajo en una PR para simplificar el taller.

## Distintos tipos de comprobación

Has comprobado el código de varias formas: pruebas automatizadas, revisión propia en el navegador y exploración del navegador por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos e informó de los resultados en el nuevo formato. El control de calidad reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de control de calidad que no necesita nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar la fusión y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza estas personalizaciones en las conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especialistas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para pensar el enfoque antes de crear, **Interactive** para mantenerte informado sobre cambios acotados y **Autopilot** para tareas con alcance definido. Elige un modelo más rápido para ediciones rutinarias y uno más capaz para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente qué quieres construir, por qué y cómo cambia de manera significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Estas funciones adicionales de la CLI también merecen la pena:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para hablar de un problema y obtener otra perspectiva.
- `/fleet` para coordinar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Próximos pasos

La mejor manera de mejorar con cualquier herramienta es seguir utilizándola. Úsala con código de producción, con proyectos personales o con esa pequeña aplicación que llevas años considerando. Comparte lo aprendido con tu equipo y aprende de sus experiencias. Como siempre, consulta la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
