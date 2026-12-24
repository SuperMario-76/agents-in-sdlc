---
title: "Ejercicio 4: supervisar y administrar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente de Copilot en la nube que realice tres tareas para mejorar la experiencia y añadir funcionalidades. Aunque trabaja de forma asíncrona y autónoma, es importante supervisar las tareas.

Puedes administrar las tareas desde la [página de agentes][agents-page] de GitHub.com. Allí verás las tareas de los agentes que tienen PR abiertas, podrás consultar sus operaciones y orientar las sesiones en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube.
- orientarás una sesión en curso para solicitar otra funcionalidad.

## Escenario

Después de pedir al agente que cree un modo de alto contraste, el equipo ha decidido añadir también un modo claro. Como ya se están actualizando los estilos y se está añadiendo un control de alternancia, es lógico incluir esta funcionalidad. Orientarás al agente para pedirle que añada ambos modos.

## Revisa las tareas del agente de Copilot en la nube

Consulta el estado de las tareas asignadas al agente.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Examina las tareas del panel principal y del panel izquierdo. Deberías ver las que asignaste, entre ellas:
   - actualizar la documentación del código.
   - generar API para modificar juegos.
   - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea activa y revisa las operaciones realizadas por Copilot. Pueden incluir:
   - obtener el código del repositorio.
   - preparar el entorno.
   - configurar servidores MCP.
   - realizar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos concretos varían según el estado del trabajo y el enfoque del agente.

4. Examina el panel de PR de la derecha para consultar la solicitud y los archivos modificados.

## Orienta al agente en la nube

Pide a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto dependerá del nombre que haya elegido Copilot y del estado del trabajo.

   ![Sesión de accesibilidad en Mission Control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que haya terminado la configuración y empezado a trabajar.
3. En el cuadro **Steer active session while Copilot is working**, escribe:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarea del agente en la nube con el cuadro para orientar la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el mensaje.
5. Observa cómo Copilot lo incorpora al proceso.

## Deja que Copilot trabaje

Copilot incorporará la solicitud nueva al terminar el paso en curso. El proceso tardará varios minutos; puedes aprovechar para repasar lo aprendido.

## Resumen y próximos pasos

Has explorado la página de agentes de Copilot, el centro de supervisión y orientación de las tareas del agente en la nube. Puedes seguir las tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso.

En esta lección:

- exploraste Mission Control y la página de agentes para supervisar tareas.
- redirigiste una sesión en curso para pedir más funcionalidad.

A continuación, [iterarás sobre las solicitudes de incorporación de cambios de Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Próxima lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
