---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Revisar el trabajo

La incorporación de IA generativa no elimina la necesidad de revisar todo el trabajo producido. En este ejercicio revisarás las solicitudes de incorporación de cambios del agente en la nube, comprobarás la documentación, solicitarás cambios y decidirás los próximos pasos.

### Escenario

Tailspin Toys quiere revisar el trabajo generado por el agente antes de fusionarlo. Tú comprobarás el código, las pruebas y los cambios de accesibilidad con el mismo nivel de rigor que aplicarías a cualquier colaboración del equipo.

## Seguridad y agente en la nube de GitHub Copilot

Antes de aprobar el trabajo, revisa:

- cambios en dependencias o configuraciones;
- operaciones relacionadas con secretos;
- modificaciones de permisos;
- riesgos de seguridad introducidos por el código generado.

No publiques secretos ni credenciales en instrucciones, perfiles o solicitudes de incorporación de cambios.

## Revisar la documentación generada

Comprueba que los comentarios TSDoc sean precisos, que describan parámetros y valores devueltos y que no repitan simplemente el código.

## Solicitar cambios a GitHub Copilot

Si encuentras un problema, deja comentarios concretos en la solicitud de incorporación de cambios o continúa la sesión del agente. Pide al agente que explique los cambios necesarios, implemente las correcciones y actualice las evidencias.

## Revisar la función de juegos relacionados

Comprueba que la página de detalles muestra otros juegos de la misma categoría y que las pruebas cubren el comportamiento esperado. Confirma que no se han introducido cambios fuera del alcance.

## Revisar las funciones de accesibilidad

Revisa el contraste, la navegación por teclado, las etiquetas ARIA y el comportamiento en los modos claro y oscuro. Usa las herramientas disponibles y los criterios del proyecto para comprobar que los cambios son accesibles.

## Ejercicio opcional: sigue delegando

Puedes seguir asignando tareas pequeñas y bien acotadas al agente en la nube. Mantén una revisión humana y verifica las comprobaciones antes de fusionar.

## Resumen

Has revisado el trabajo de GitHub Copilot, solicitado correcciones cuando hizo falta y decidido cuáles son los próximos pasos. Revisa siempre el código real y las evidencias, no solo el resumen del agente.

## Revisión y próximos pasos

Puedes terminar el taller aquí o ampliar el recorrido comparándolo con los itinerarios de VS Code y CLI.

## Recursos

- [Revisar solicitudes de incorporación de cambios][review-pr]
- [Buenas prácticas del agente en la nube][cloud-agent]

[previous-lesson]: ../4-managing-agents/
[review-pr]: https://docs.github.com/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests
[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
