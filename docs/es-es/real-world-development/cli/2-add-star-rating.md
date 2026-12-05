---
title: "Lección 2 - Añade valoraciones con estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar el primer cambio en el proyecto. Lo mantendremos pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada con Copilot en una rama de función;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, y esta ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como práctica inicial, harás que el agente muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, ideal para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git activados actualmente en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas permiten volver a la misma discusión más adelante, mientras que los archivos y la rama siguen siendo el estado ordinario de Git en el disco.

Dentro de una conversación verás tres elementos: tus solicitudes y las respuestas del agente, la actividad de sus herramientas mientras explora y modifica archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

Inicia una nueva conversación para comenzar a implementar la función.

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si aún no está abierto, inicia Copilot con el siguiente comando:

   ```bash
   copilot --yolo
   ```
