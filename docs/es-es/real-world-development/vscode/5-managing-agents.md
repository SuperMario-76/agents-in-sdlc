---
title: "Ejercicio 5: supervisa y administra agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, GitHub Copilot trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu máquina en tiempo real, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones de archivos. Puedes revisar las diferencias, aceptar o rechazar cada cambio y orientar la conversación con mensajes de seguimiento sin salir del editor.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás las ediciones propuestas.
- orientarás la sesión para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita añadir también un modo claro. En vez de empezar otra conversación, ampliarás el trabajo de la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso del agente: archivos que explora, comandos que ejecuta y cambios propuestos. Cada edición aparece en el chat con las diferencias y los controles **Keep** y **Undo**.

1. Vuelve a Copilot Chat desde el ejercicio 4.
2. Mientras trabaja, desplázate por el chat para ver cada llamada a herramienta, lectura, edición y comando de terminal.
3. Cuando proponga una edición:
   - selecciona **Keep** para aceptar el cambio.
   - selecciona **Undo** para revertirlo y permitir que el agente vuelva a intentarlo.
4. También puedes abrir **Files changed** en la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta necesita permiso (por ejemplo, para ejecutar un comando del terminal), el agente se detendrá y mostrará **Allow**. Autoriza solo los comandos que consideres adecuados.

5. Espera a que el agente termine de implementar el modo de alto contraste. Mostrará un resumen de los cambios.

## Orienta al agente para añadir el modo claro

Amplía la misma conversación para añadir un control de modo claro. Como continuarás en la misma sesión, el agente conservará el contexto de los componentes, los estilos y el patrón de almacenamiento local que ya utilizó.

1. Envía este mensaje de seguimiento en Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente examinará los cambios existentes y propondrá las adiciones del modo claro.
3. Revisa cada cambio nuevo y selecciona **Keep** o **Undo**.
4. Si el agente toma una dirección que no quieres, por ejemplo, reorganiza demasiado la UI de los controles, detenlo con **Stop** y envía una aclaración.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Pide ajustes como «simplifica el CSS y usa variables CSS», corrige el rumbo («integra el modo claro en el panel de configuración existente») o amplía el alcance («añade también métodos abreviados de teclado»).

## Revisa los archivos modificados

Antes de confirmar el trabajo, revisa los archivos que ha modificado el agente.

1. Abre **Source Control** en VS Code.
2. Revisa la lista completa de archivos. Deberías ver cambios en componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y revisa las diferencias. Comprueba que se aplican los patrones de accesibilidad indicados por el agente: atributos ARIA, navegación con teclado, HTML semántico y persistencia en el almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Source Control. Los publicarás en [la lección siguiente][next-lesson].

## Resumen y próximos pasos

Has usado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: revisaste cada edición, aceptaste o rechazaste cambios y enviaste mensajes para ampliar el trabajo sin perder contexto.

En esta lección:

- supervisaste el trabajo del agente en tiempo real.
- aceptaste y rechazaste ediciones de archivos.
- orientaste la sesión mediante mensajes de seguimiento.

En la [próxima lección][next-lesson], publicarás los cambios de accesibilidad como una solicitud de incorporación de cambios y revisarás los resultados del agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Próxima lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
