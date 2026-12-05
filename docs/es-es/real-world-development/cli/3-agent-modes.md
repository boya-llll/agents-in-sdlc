---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Hemos comenzado a añadir una función pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse con el flujo existente de una organización y garantizar que construyamos las cosas adecuadas de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico dirigido por agentes: comenzarás con una incidencia para generar una función nueva, definirás los requisitos, comprobarás que el código sea válido, validarás el comportamiento de la función y finalmente la combinarás con el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama a medida que avances por el flujo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivos, pero usaremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación con Copilot a partir de una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la función nueva con el modo Autopilot;
- revisarás el código;
- validarás manualmente la función en un navegador reenviado.

Conforme avances, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación MCP, crearás un agente QA y abrirás la solicitud de incorporación de cambios de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas visitantes necesitan limitar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero detalles como la combinación de categorías requieren un acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y después autorizarás una implementación acotada con Autopilot.

## Antecedentes

Incorporar agentes de programación con IA al flujo de desarrollo no cambia los fundamentos; de hecho, los hace aún más importantes. La mayoría de las personas desarrolladoras siguen un flujo parecido a este:

1. Iniciar a partir de una incidencia registrada que describa el trabajo necesario.
2. Crear un plan de lo que hay que construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Cuando la revisión termine y el proceso de integración continua tenga éxito, combinar el código.
