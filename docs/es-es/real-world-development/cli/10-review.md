---
title: "Lección 10 - Conclusión y siguientes pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo de Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada;
- añadiste valoraciones con estrellas, revisaste el resultado en un navegador reenviado y combinaste manualmente tu primera solicitud de incorporación de cambios;
- comenzaste con la incidencia de filtrado, definiste el enfoque en el modo Plan, lo creaste en el modo Autopilot y lo revisaste en el modo interactivo;
- orientaste al agente con instrucciones del repositorio y personalizaste la habilidad `quality-checks`;
- añadiste el servidor Playwright Model Context Protocol (MCP) y lo utilizaste en un navegador real;
- creaste y seleccionaste un agente personalizado de aseguramiento de calidad;
- revisaste el cambio completo y autorizaste Agent Merge;
- exploraste comandos rápidos para contexto, modelos, compartir y delegación opcional en la nube.

## Qué has creado

El taller tiene dos solicitudes de incorporación de cambios como hitos:

1. **Valoraciones con estrellas:** muestra la `starRating` existente y un estado explícito sin valorar en las tarjetas de juego.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones, personaliza el informe de `quality-checks`, crea un perfil de QA y añade las pruebas correspondientes.

## Diferentes formas de verificar

Comprobaste el código mediante pruebas automatizadas, inspección propia en el navegador y exploración del navegador realizada por Copilot a través de MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos. QA reunió esos resultados con una revisión de los requisitos y la cobertura antes de la solicitud.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot condicionan su trabajo. Actualiza las instrucciones, personaliza habilidades, crea perfiles de QA y configura servidores MCP según las necesidades del equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especialistas y MCP conecta herramientas externas.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para pensar el enfoque antes de construir, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas bien acotadas.

## Más por explorar

Has cubierto el flujo principal. Algunas funciones adicionales de CLI que merecen atención:

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para hablar sobre un problema y obtener otra perspectiva;
- `/fleet` para orquestar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea independiente;
- `/delegate` para enviar una tarea al agente de GitHub Copilot en la nube.

## Siguientes pasos

La mejor manera de mejorar con una herramienta es seguir utilizándola. Úsala en código de producción, proyectos personales o en la pequeña aplicación que tienes en mente desde hace años. Comparte lo aprendido con tu equipo y aprende de ellos.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de GitHub Copilot en la nube][cloud].

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
