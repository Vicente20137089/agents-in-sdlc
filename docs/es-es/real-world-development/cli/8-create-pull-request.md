---
title: "Lección 8 - Crear y fusionar la PR de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Ya fusionaste tú la PR de las valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las instrucciones, la habilidad y el agente de control de calidad en varias PR. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incorpora a esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión;
- examinarás el cambio completo de la función y las evidencias de verificación;
- crearás la PR del filtrado;
- activarás Agent Merge solo después de la revisión y confirmarás que la PR se ha fusionado.

## Escenario

A lo largo del flujo de trabajo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo restante de la PR sin dejar de mantener la autorización de la fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para incorporar una solicitud de incorporación de cambios. Al activarlo, Copilot resuelve los bloqueos de la PR: corrige los errores de integración continua (CI), responde a los comentarios de revisión y vuelve a aplicar cambios si hace falta; después, activa la fusión automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora habías seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide que está listo antes de activarlo.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo conjuntamente, creemos la PR y dejemos que Agent Merge gestione el resto del proceso.

1. Vuelve al codespace.
2. Abre el cuadro de diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya finalizado correctamente, realizará la fusión.
7. Comprueba que aparece un mensaje de Copilot parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de fusión, configuración del repositorio ni permisos ausentes. Si queda bloqueado, lee la causa indicada y completa tú la fusión manualmente cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso de solicitud de incorporación de cambios:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión;
- examinaste el cambio completo de la función y las evidencias de verificación;
- creaste la PR de filtrado;
- activaste Agent Merge solo después de revisar y confirmaste que la PR se había fusionado.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar contexto, modelos, sesiones y delegaciones opcionales en la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
