---
title: "Ejercicio 2: añade funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos suelen afectar a varios archivos y requieren ejecutar pruebas. Como desarrollador, normalmente localizas los archivos relevantes, haces cambios, ejecutas las pruebas, depuras y repites el proceso. El modo agente de Copilot puede explorar la estructura del proyecto, realizar cambios coordinados, ejecutar tareas como pruebas y corregir los errores que encuentre. Veamos cómo usarlo para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en el IDE y permite interacciones rápidas. El agente en la nube trabaja de forma asíncrona, como un compañero de equipo, y se comunica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente explora el proyecto, identifica archivos y coordina cambios.
- Copilot implementa funcionalidades en la UI y la capa de datos.
- revisar los cambios y las pruebas antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editor. En el ejercicio anterior añadiste un ayudante de editores; ahora completarás el resto de la capa de datos, la UI y las pruebas con el modo agente de Copilot.

## Ejecuta el sitio de Tailspin Toys

Antes de hacer cambios, explora el sitio para entender su funcionalidad. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con un tema de desarrollo. Es una sola aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de UI del lado cliente. Los ayudantes de acceso a datos reutilizables están en `src/lib/` y la interactividad se implementa con scripts `<script>` de Astro pequeños y acotados que usan las API DOM estándar.

### Inicia el sitio

El comando `npm run dev` inicia el servidor de desarrollo de Astro.

1. Vuelve a tu Codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, verás un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en un navegador, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor Astro en el terminal. Codespaces reenviará la URL local a una dirección privada de `https://<your-codespace-name>-4321.app.github.dev/`.

### Explora el sitio

La página de inicio muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones. Al seleccionar un juego, se abre una página de detalles con más información, como el título, la descripción, el editor y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. La selección de modo y modelo varía entre ejercicios; los pasos correspondientes lo indican.

La implementación funciona, pero queremos añadir capacidades. El repositorio de plantilla incluye un backlog de incidencias. Pide a Copilot que lo muestre:

1. En el menú desplegable de agentes de Chat, selecciona **Agent**.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> La inclusión de este modelo no indica una preferencia de los autores. Lo usamos para que las sugerencias fueran relativamente uniformes; al ser probabilísticos, los modelos pueden producir resultados distintos.

> [!NOTE]
> Copilot puede usar un comando MCP diferente, pero debería completar la tarea.

3. Envía este mensaje:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que enumere las incidencias.
5. Revisa la lista y las prioridades sugeridas.

## Revisa los archivos de instrucciones

Antes de generar código, examina `.github/instructions/ui.instructions.md`, que proporciona contexto para añadir funcionalidades al sitio.

1. Abre `.github/instructions/ui.instructions.md` en el Codespace.
2. Examina la arquitectura, los principios de diseño de componentes, las pruebas y la accesibilidad. También contiene enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones, lo que permite reutilizar contenido y ejemplos.

## Implementa el filtrado

Para completar el filtrado hay que:

- añadir o ajustar la lógica restante en `src/lib/`.
- añadir o actualizar las pruebas del comportamiento del filtrado.
- actualizar la página de listado de juegos con la UI de filtrado.

Ejecuta y supera las pruebas antes de combinar el cambio.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirma que está seleccionado **Agent**.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que sigue seleccionado **Claude Sonnet 4.5**.
5. Envía este mensaje:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los ayudantes de datos, la UI y las pruebas, edita los archivos y ejecuta pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Cuadro de Copilot Chat que pide permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede que haya pausas o que fallen algunas pruebas mientras Copilot itera. Cuando termine, revisa el código generado.

   ![Sesión completa de Copilot Chat con los cambios propuestos por el modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

9. Vuelve al navegador con el sitio en ejecución y explora la nueva funcionalidad.
10. Cuando hayas revisado el código y confirmado que funciona, selecciona **Keep** en Copilot Chat.

## Resumen y próximos pasos

Has usado el modo agente de GitHub Copilot para añadir funcionalidad al sitio Tailspin Toys:

- implementaste cambios en la UI y en la capa de datos.
- exploraste el proyecto e identificaste archivos para coordinar los cambios.
- revisaste los cambios y las pruebas antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementa la paginación

Prueba a pedir a Copilot que añada paginación a la lista de juegos. Sigue las instrucciones existentes, decide si el tamaño de página será seleccionable o fijo y proporciona a Copilot el contexto necesario. Es normal iterar y pedir cambios.

## Recursos

- [Modos ask, edit y agent de Copilot: para qué sirven y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
