---
title: "Lección 8 - Crea y combina la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas juntas; después crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de aseguramiento de calidad y las pruebas se han guardado en una rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Combinaste tú mismo la solicitud de valoración con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de QA en varias solicitudes de incorporación de cambios. Para agilizar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo irá a esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación;
- revisarás el cambio completo y las evidencias de verificación;
- crearás la solicitud de incorporación de cambios del filtrado;
- habilitarás Agent Merge solo después de la revisión y confirmarás que se combinó.

## Escenario

Durante el flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el resto del trabajo de solicitudes de incorporación de cambios, manteniendo la autorización de la combinación bajo el control de la persona desarrolladora.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una solicitud de incorporación de cambios. Al habilitarlo, Copilot resuelve los bloqueos de la solicitud —corrige las comprobaciones fallidas de integración continua, responde a comentarios de revisión y vuelve a aplicar cambios cuando sea necesario— y luego habilita la combinación automática si el repositorio lo permite.

Hasta ahora has seleccionado personalmente **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitarlo.

## Utiliza Agent Merge para gestionar la solicitud

Con todo el código creado, revisémoslo juntos, creemos la solicitud y permitamos que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud nueva con `/pr create`.
5. Activa la combinación automática con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud. Cuando todo sea correcto, realizará la combinación.
7. Comprueba que aparece un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, la protección de rama, las colas de combinación, la configuración del repositorio ni los permisos faltantes. Si se bloquea, lee el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso de solicitud de incorporación de cambios.

Siguiente: [explorar comandos rápidos más útiles de Copilot CLI][next-lesson] para contexto, modelos, compartir y delegación opcional en la nube.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
