---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios del agente de GitHub Copilot en la nube, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys y iniciarás un [codespace][codespaces] para editar archivos de instrucciones y revisar el trabajo producido por el agente en la nube.

## Configura el repositorio del laboratorio

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu copia del repositorio seleccionando el botón **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si haces el taller en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas mentoras. En otro caso, crea el repositorio en una organización que tenga acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio que has creado (**organization-or-user-name/repository-name**), ya que la necesitarás durante el laboratorio.

## Crea un codespace

Selecciona el botón verde **Code**, abre la pestaña **Codespaces** y selecciona el botón **+** para crear un codespace nuevo.

![Crea un codespace](../../../_images/ex0-create-codespace.png)

La creación puede tardar varios minutos. Mientras tanto, puedes explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás a este codespace en un ejercicio posterior. De momento, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está diseñado para ejecutarse dentro de un codespace o un [dev container][dev-containers] local. Ambos proporcionan los requisitos necesarios. Si prefieres trabajar en local, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te indique.

## Resumen

Has creado una copia del repositorio del laboratorio y comenzado la configuración de tu codespace.

## Siguiente paso

Añade las instrucciones que seguirá el agente en la nube. Continúa con [Ejercicio 1 - Instrucciones personalizadas][next-lesson].

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
