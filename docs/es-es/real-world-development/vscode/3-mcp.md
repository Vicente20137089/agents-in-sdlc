---
title: "Ejercicio 3 - Probar la función con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Los servidores MCP ofrecen un puente con navegadores, APIs y otros recursos.

## Revisa la configuración MCP

Abre la configuración de Copilot en VS Code y comprueba si ya existe un servidor MCP de Playwright. Si no está configurado, añade el servidor indicado por el taller.

## Añade el servidor MCP de Playwright

Configura el servidor con el paquete `@playwright/mcp` y permite que Copilot controle un navegador. Revisa el origen del paquete y los permisos antes de ejecutarlo.

## Inicia y confía en el servidor

Inicia el servidor MCP desde VS Code y confirma el mensaje de confianza. Si el sitio ya está ejecutándose, úsalo desde el navegador controlado por Playwright.

## Prueba la función de filtrado

Pide a Copilot que compruebe con Playwright el filtrado por categoría y editor, así como las combinaciones que decidiste. Debe informar de qué funciona y qué no, sin realizar cambios.

## Publica la rama y crea una solicitud de incorporación de cambios

Cuando la función haya sido revisada y las pruebas hayan finalizado correctamente, confirma los cambios y publica la rama.

## Crea la solicitud de incorporación de cambios

Abre una PR desde GitHub y añade una descripción clara de los cambios y las verificaciones realizadas.

## Resumen y próximos pasos

Has utilizado Playwright MCP para validar el filtrado en un navegador real desde VS Code y has preparado la solicitud de incorporación de cambios.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Playwright][playwright-mcp]
- [Servidor MCP de GitHub][github-mcp]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
