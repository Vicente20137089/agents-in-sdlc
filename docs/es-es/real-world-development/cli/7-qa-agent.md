---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás estas funciones en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- crearás y examinarás un perfil reutilizable de control de calidad;
- seleccionarás el agente de control de calidad y revisarás sus resultados frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. En este taller definirás una función de control de calidad en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones distintas: las instrucciones del repositorio describen los estándares del equipo; la habilidad `quality-checks` empaqueta comprobaciones repetibles; Playwright MCP aporta herramientas de navegador; y el perfil de control de calidad indica a Copilot cómo usar esas funciones para evaluar requisitos e informar de los resultados. No sustituye a las demás ni requiere otra conversación.

## Crea el perfil de control de calidad

Antes de abrir la PR de la función, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá las comprobaciones que realiza y sus límites.

1. Vuelve al codespace y confirma que la conversación de filtrado está en el modo Interactivo.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de usar el nuevo agente, revisa su perfil para confirmar que Copilot ha capturado el flujo de trabajo y los límites previstos. Así evitarás que un agente incompleto o demasiado amplio cambie la función cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. `description` es obligatorio; `name` es opcional, pero incluirlo proporciona un nombre claro de visualización.
3. Lee las instrucciones del perfil y confirma que el control de calidad empieza desde los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de las evidencias, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si falta alguna responsabilidad o límite, pide al agente predeterminado que revise el perfil antes de continuar.

## Ejecuta el control de calidad frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y selecciona el agente de control de calidad para que pueda usar la incidencia y las decisiones de planificación ya presentes en el contexto.

1. Activa el agente con esta solicitud:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que aún no aparezca en la lista de agentes disponibles. Está creado y el comando anterior lo activará.

2. Usa esta solicitud para pedir al agente que revise la función:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente de control de calidad se pone a trabajar!
4. Cuando termine, lee el informe que proporciona.

## Resumen y próximos pasos

Has añadido una función especializada reutilizable al flujo de trabajo y revisado su trabajo:

- exploraste cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- creaste y examinaste un perfil reutilizable de control de calidad;
- seleccionaste el agente y revisaste sus resultados frente a la incidencia de filtrado.

Ya tienes la implementación, la actualización de la habilidad, el perfil de control de calidad, las pruebas y el informe de verificación listos para revisar. A continuación, [los reunirás en una PR de la función y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
