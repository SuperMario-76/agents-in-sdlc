---
title: "Ejercicio 2: agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Probablemente haya pocas organizaciones que no tengan deuda técnica: incidencias de seguridad pendientes, código heredado que necesita una actualización o funcionalidades que siguen en el backlog por falta de tiempo. El agente de GitHub Copilot en la nube puede actualizar código y añadir funcionalidades de forma autónoma. Al terminar, crea una PR en borrador para que un desarrollador la revise. Así puedes delegar tareas tediosas y centrarte en el trabajo de mayor alcance.

En este ejercicio explorarás cómo:

- personalizar el entorno de generación de código.
- garantizar que las operaciones se realicen de forma segura.
- definir incidencias con un alcance claro.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica. La documentación de la primera versión del sitio es insuficiente: falta por completo. El primer paso será añadir comentarios TSDoc a las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles. Todavía no necesita una implementación pulida; solo algo con lo que probar la experiencia. Este trabajo está bloqueado, pero hay otras incidencias de mayor prioridad.

Son tareas que suelen quedar relegadas y que encajan bien con el agente en la nube. El agente puede trabajar en segundo plano mientras tú te ocupas de otras tareas y, después, puedes revisar su trabajo.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes [asignarle una incidencia de GitHub](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Copilot crea una PR en borrador, prepara el entorno y empieza a trabajar. Puedes consultar la sesión durante el proceso o después. Cuando la solución esté lista para revisión, te mencionará en la PR.

## La importancia de delimitar bien las instrucciones

GitHub Copilot no hace magia: no puedes saltarte el análisis. Incluso las tareas aparentemente sencillas pueden ser complejas. Ten en cuenta las [prácticas recomendadas para definir el alcance de las tareas][cloud-agent-best-practices]. Trabaja por etapas, aprende, experimenta y adapta el proceso. Los fundamentos del desarrollo de software no cambian al incorporar IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores has aprendido cómo guían a Copilot las instrucciones personalizadas. Antes de asignar trabajo al agente, examina los archivos de instrucciones del repositorio para reconocer su influencia más adelante.

Abre estos archivos en la interfaz web de GitHub o en un Codespace:

- `.github/copilot-instructions.md`: revisa **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en el frontmatter `applyTo`, que aplica las instrucciones a `**/*.test.ts`.

Cuando asignes al agente la incidencia `Code lacks documentation`, fíjate en los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo de la PR. Proceden de estos archivos de instrucciones.

## Configura el entorno de desarrollo del agente

El agente usa [GitHub Actions][github-actions] para preparar su entorno. Puedes personalizarlo con un flujo de trabajo de configuración en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que el agente empiece. Este taller ya incluye la configuración necesaria: Node.js, dependencias, navegadores para pruebas de extremo a extremo y la base de datos SQLite migrada y preparada para la aplicación Astro.

El archivo de configuración incluido en el repositorio tiene este aspecto:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio.
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Asigna a tus pasos los permisos mínimos necesarios. Copilot recibirá su propio token para realizar sus operaciones.
    permissions:
      # Si quieres clonar el repositorio durante la configuración, por ejemplo, para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en estos pasos, Copilot lo hará automáticamente cuando terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (ahora toda la aplicación usa Astro y Drizzle/libSQL).
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos iniciales en SQLite local para que la compilación y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier otro flujo de trabajo de GitHub, pero tiene dos características importantes:

- Contiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions** del repositorio. Así puedes probarlo sin esperar a que Copilot lo ejecute.

## Añade documentación

La documentación suele estar desactualizada o faltar, aunque es importante para la productividad y el mantenimiento del código. Copilot puede ayudar a crearla en segundo plano. En un ejercicio posterior revisarás el resultado.

1. Abre tu repositorio en github.com en una pestaña nueva.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y, después, **Blank issue**.
4. Escribe `Code lacks documentation` en **Title**.
5. Escribe esta descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecciona **Create** para crear la incidencia.
7. Selecciona **Assign to Copilot** en el panel derecho y, después, **Assign**.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona la pestaña **Pull Requests** y abre la PR que Copilot ha creado, con un título parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
9. Espera a que Copilot cree una lista de tareas. Puede tardar unos minutos mientras prepara el entorno, ejecuta el flujo y analiza el proyecto.
10. Revisa las tareas y desplázate por la cronología de la PR hasta que Copilot indique que ha empezado a trabajar.
11. Selecciona **View session** para consultar la sesión en directo.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que debas actualizar la ventana para ver el indicador actualizado.

Observa cómo Copilot explora el código, analiza su estado, elige un plan y crea código. El proceso puede tardar varios minutos. Mientras trabaja, asignarás otra tarea al agente y escribirás código para añadir funcionalidades.

## Añade una sección de juegos relacionados a la página de detalles

Una ventaja del agente en la nube es poder dividir el trabajo: tú puedes ocuparte de una tarea mientras él trabaja en otra.

1. Vuelve al repositorio en github.com.
2. Abre **Issues** y selecciona **New issue** y **Blank issue**.
3. Escribe `Show related games on the game details page` en **Title**.
4. Para **Description**, introduce:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Selecciona **Create** y, en el panel derecho, **Assign to Copilot** y **Assign**.

Al poco tiempo verás 👀 en el primer comentario de la incidencia: Copilot ya está trabajando.

![Copilot usa el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

El agente trabajará en segundo plano; no tienes que supervisarlo continuamente. Revisa el resultado cuando termine. Mientras tanto, aprenderás a crear y usar agentes personalizados.

## Resumen y próximos pasos

Has explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Puedes asignarle incidencias para que trabaje de forma asíncrona en deuda técnica, funcionalidades o migraciones entre frameworks.

Has explorado estos conceptos:

- personalizar el entorno de generación de código.
- garantizar que las operaciones se realicen de forma segura.
- definir incidencias con un alcance claro.
- asignar incidencias a Copilot.

Mientras Copilot trabaja, aprenderás a crear y usar agentes personalizados. El [agente en la nube también puede usar servidores MCP][cloud-agent-mcp] e instrucciones personalizadas, que ya has explorado.

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Próxima lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
