---
title: "Ejercicio 5: iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Administración de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidades: documentar el código, crear una sección de juegos relacionados e implementar funciones de accesibilidad con controles para los modos de alto contraste y claro. Revisa los cambios y, si hace falta, pide a Copilot que los mejore.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual. Revisa las propuestas de documentación, juegos relacionados y accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y agente de Copilot en la nube

El agente trabaja de forma asíncrona y sin supervisión directa. Para mantener la seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que usa para su trabajo.
- El agente se ejecuta en GitHub Actions en un entorno efímero independiente.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR), que añade documentación al código.

> [!NOTE]
> Puede que la PR muestre un aviso de que Copilot está bloqueado por un firewall. Es normal: el acceso a recursos externos y a servidores MCP está limitado de forma predeterminada. Si quieres, puedes [personalizar o deshabilitar el firewall][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** y abre la PR titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

3. Selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

4. Examina el código y los comentarios TSDoc generados. Los cambios exactos pueden variar. Comprueba las convenciones de TypeScript y los encabezados de comentarios indicados en las instrucciones personalizadas que revisaste al principio del ejercicio 2.
5. Vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Espera a que las comprobaciones del proyecto para la aplicación Astro terminen correctamente.

## Pide cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR o en comentarios en línea del código. Copilot verá el comentario e iniciará otra sesión para resolverlo. Algunas ideas:

- añadir encabezados con una breve descripción al principio de cada archivo de código.
- añadir comentarios TSDoc a archivos TypeScript y Astro.
- crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio en la documentación generada y menciona a **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot inicia una nueva sesión y realiza los cambios.
3. Selecciona **Back to pull request** para volver a la solicitud.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, revisa la nueva confirmación desde la pestaña **Files changed**.

Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista para revisión y combínala.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Vuelve a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Abre **Pull Requests** en tu repositorio.
2. Selecciona la PR titulada, por ejemplo, **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Si hay flujos de trabajo pendientes, vuelve a **Conversation** y selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. Espera a que pasen las comprobaciones.
6. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar la funcionalidad (sustituye `<branch-name>` por la rama creada):

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Puedes pedir a Copilot que ajuste el número de juegos relacionados o que añada encabezados y comentarios TSDoc. Añade un comentario en **Conversation**; Copilot lo usará para iniciar otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisa la PR del agente personalizado de accesibilidad. Debe incluir el modo de alto contraste solicitado en el ejercicio 3 y el modo claro pedido en Mission Control en el ejercicio 4.

1. Abre **Pull Requests** en github.com.
2. Selecciona la PR titulada, por ejemplo, **Add high contrast mode to website**.
3. Si Copilot sigue trabajando, espera a que termine y desaparezca la etiqueta **[WIP]**.
4. Abre **Files changed** y revisa la implementación, prestando atención a:
   - los controles para cambiar de modo.
   - el uso del almacenamiento local para guardar las preferencias.
   - los estilos de los modos de alto contraste y claro.
   - los atributos de accesibilidad, la navegación con teclado y las etiquetas ARIA.
   - el código JavaScript/TypeScript que administra los modos.
5. Vuelve a **Conversation** y selecciona **Approve and run workflows** si hay comprobaciones pendientes.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Espera a que las comprobaciones terminen correctamente.
7. **Opcional:** prueba manualmente las funciones de accesibilidad desde la rama de Copilot en tu Codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador. Comprueba que las preferencias se conservan al recargar la página.

El agente personalizado de accesibilidad ayudó a orientar la implementación según las prácticas recomendadas. Si encuentras problemas o mejoras posibles, menciona a **@copilot** en un comentario.

## Ejercicio opcional: sigue delegando

El agente en la nube resulta útil para trabajar en tareas reales del backlog mientras te ocupas de otras cosas. Crea y asigna algunas incidencias:

- crear un formulario de interés para patrocinadores en la página de detalles de un juego.
- implementar la paginación en la lista de juegos.
- añadir validación de entradas y manejo de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Examinaste las instrucciones personalizadas del repositorio** para ver cómo influyen en los resultados.
- **Asignaste incidencias al agente en la nube** y observaste cómo configura el entorno, planifica y trabaja de forma asíncrona.
- **Creaste y usaste un agente personalizado** de accesibilidad para añadir los modos de alto contraste y claro.
- **Usaste la página de agentes de Copilot como Mission Control** para supervisar y orientar una sesión.
- **Revisaste e iteraste sobre las PR del agente**, mencionando a `@copilot` para solicitar cambios y aprobando los flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los demás recorridos complementan lo que has practicado:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan, Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y delegación opcional al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente una incidencia de refactorización o cobertura de pruebas.
- crea un agente personalizado para otro ámbito.
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Administración de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
