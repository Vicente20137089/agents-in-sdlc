---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muy pocas organizaciones, si es que hay alguna, pueden dedicar tiempo a toda su deuda técnica. Los problemas de seguridad pendientes, el código heredado que necesita actualizaciones y las solicitudes de función que llevan mucho tiempo en el backlog compiten por los recursos. El agente en la nube de GitHub Copilot puede realizar tareas como actualizar código y añadir funciones de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador para que un desarrollador humano la revise.

En este ejercicio explorarás:

- cómo personalizar el entorno de generación de código;
- cómo definir operaciones seguras;
- la importancia de acotar bien las tareas;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir parte de su deuda técnica. La documentación inicial se quedó incompleta y el equipo quiere añadir comentarios TSDoc a todas las funciones exportadas. Además, el equipo de diseño quiere que la página de detalles de cada juego muestre otros títulos de la misma categoría. La implementación inicial no necesita estar pulida; solo debe permitir probar la experiencia.

Estas tareas pueden delegarse al agente en la nube de Copilot para que trabajen de forma asincrónica mientras el desarrollador se ocupa de otras cuestiones.

## Presentación del agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, igual que un desarrollador. Al asignarle una [incidencia de GitHub][start-cloud-agent], crea una solicitud de incorporación de cambios en borrador, prepara el entorno y comienza a trabajar. Puedes consultar su sesión mientras está en curso o cuando haya terminado.

## La importancia de unas instrucciones bien acotadas

No hay magia en GitHub Copilot: sigue siendo necesario pensar. Incluso las operaciones sencillas tienen complejidad. [Define bien el alcance de las tareas][cloud-agent-best-practices] y trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque.

## Instrucciones personalizadas de este repositorio

Antes de asignar trabajo al agente en la nube, examina los archivos de instrucciones del repositorio:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation`, revisa la solicitud de incorporación de cambios para comprobar los comentarios TSDoc, las convenciones de TypeScript y los comentarios de encabezado generados a partir de estas instrucciones.

## Configura el entorno de desarrollo del agente en la nube

Crear código suele requerir un entorno concreto y scripts de configuración. El agente en la nube usa [GitHub Actions][github-actions] para preparar su entorno. Puedes personalizarlo mediante el flujo de trabajo especial [copilot-setup-steps][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`.

El laboratorio ya ha configurado Node.js, las dependencias del proyecto, los navegadores de pruebas y la base de datos SQLite.

## Añade documentación

Asigna al agente la incidencia que solicita documentación para las funciones exportadas. Describe claramente los archivos afectados, las convenciones requeridas y las comprobaciones que debe ejecutar.

## Añade una sección de juegos relacionados a la página de detalles

Asigna otra incidencia para mostrar juegos relacionados en la página de detalles. El agente debe limitar los cambios al alcance aceptado y añadir pruebas si corresponden.

## Resumen y próximos pasos

Has conocido el agente en la nube de Copilot y has visto cómo asignarle tareas mediante incidencias y solicitudes de incorporación de cambios. Revisa siempre su trabajo y las herramientas utilizadas antes de aprobarlo.

## Recursos

- [Acerca del agente en la nube de Copilot][about-cloud-agent]
- [Asignar tareas al agente en la nube][start-cloud-agent]
- [Buenas prácticas para agentes en la nube][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[start-cloud-agent]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/concepts/agents/cloud-agent/best-practices
[github-actions]: https://docs.github.com/actions
[setup-workflow]: https://docs.github.com/copilot/customizing-copilot/customizing-the-development-environment-for-copilot-coding-agent
