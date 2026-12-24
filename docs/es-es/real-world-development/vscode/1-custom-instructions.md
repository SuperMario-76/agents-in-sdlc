---
title: "Ejercicio 1: instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Próxima lección: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información adicional, asegúrate de que pueda acceder a ella. Los [archivos de instrucciones][instruction-files] proporcionan directrices para la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación.
- generarás la primera parte de los datos para el filtrado (un ayudante de editores) con las instrucciones actuales.
- añadirás un estándar global a `.github/copilot-instructions.md`.
- repetirás el mismo mensaje y observarás cómo el código adopta el nuevo estándar.
- confirmarás los cambios de instrucciones y del filtrado en `main` para que Copilot pueda usar las directrices actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no cumplir todos los estándares indicados porque Copilot no es determinista. El objetivo es observar la tendencia del comportamiento después de actualizar las instrucciones, no obtener un resultado idéntico carácter por carácter.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene directrices de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La UI debe usar un tema oscuro y tener un aspecto moderno.
- El código debe incluir documentación en forma de comentarios TSDoc.
- Cada archivo debe empezar con un bloque de comentarios que describa su propósito.

Usarás archivos de instrucciones para proporcionar a Copilot el contexto necesario.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan contexto y preferencias a Copilot para que entienda mejor el estilo y los requisitos del proyecto. Puedes especificar convenciones, bibliotecas y comentarios. Crea instrucciones para todo el repositorio o para tipos de archivos y tareas específicos.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, un archivo único que se envía en todas las solicitudes del repositorio. Debe contener información global, como la pila tecnológica, una descripción del proyecto, prácticas recomendadas y otras directrices.
- `.github/instructions/*.instructions.md`, archivos para tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de UI o pruebas unitarias.

> [!NOTE]
> En el IDE, los archivos de instrucciones se usan para generar código en Copilot Chat, pero no para completar código ni para sugerir las siguientes ediciones.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube usan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también [admite otros formatos de instrucciones][custom-instructions-support], como AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para administrar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en las directrices globales: descripción, estructura y estándares del proyecto.
- Usa `*.instructions.md` para tipos de archivo específicos (pruebas unitarias, componentes Astro, capa de datos) o tareas concretas.
- Escribe en lenguaje natural, con directrices claras y ejemplos del código deseado y del que se debe evitar.

No hay una única forma de crear instrucciones o usar IA. La experimentación te ayudará a encontrar la adecuada.

> [!TIP]
> Todo proyecto que use GitHub Copilot debería tener una colección completa de archivos de instrucciones. En este proyecto encontrarás archivos para tareas como [actualizar la UI][ui-instructions] y trabajar con [Astro][astro-instructions].
>
> Copilot también puede generar archivos de instrucciones. Por ejemplo, VS Code ofrece **Configure Chat → Generate Agent Instructions** y Copilot CLI ofrece `/init`. El ejercicio de cada entorno indicará cómo usar estas funciones.
>
> Para encontrar plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas del proyecto

Lee los archivos de instrucciones incluidos en el repositorio en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Examina la descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. Dentro de **Code standards**, fíjate en las directrices de **GitHub Actions Workflows**.
3. Explora la carpeta `.github/instructions`, que contiene directrices para Astro, la capa de datos Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y fíjate en `applyTo`. Define un patrón relativo a la raíz del repositorio; por ejemplo, coincide con archivos de prueba TypeScript como `**/*.test.ts`.
5. Examina las instrucciones para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y a archivos existentes. Las rutas son relativas al archivo de instrucciones y permiten reutilizar ejemplos y dividir directrices extensas.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación, pero todavía no exige documentación en el código. En los pasos siguientes añadirás comentarios TSDoc y encabezados de archivo.

## Crea una rama para los cambios

Sigue las prácticas recomendadas y crea una rama para estos cambios.

1. Vuelve al Codespace del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama y cámbiate a ella:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. La selección de modo y modelo varía entre ejercicios; los pasos correspondientes lo indican.

Primero enviarás un mensaje con las instrucciones actuales. Más adelante actualizarás las instrucciones y repetirás el mismo mensaje para comparar el resultado.

1. Cierra las pestañas abiertas del editor para que Copilot solo reciba el contexto que necesitas.
2. Abre `src/lib/publishers.ts` para indicar dónde debe estar el ayudante.
3. En el menú desplegable de agentes de Chat, selecciona **Agent** para que Copilot pueda editar archivos.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía este mensaje:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica cambios, a menudo en el archivo del ayudante y en las pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editores, de acuerdo con `.github/instructions/drizzle.instructions.md` (que se aplica a `src/lib/*.ts`).
7. Observa que el código propuesto **no incluye** comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Como Copilot no es determinista, puede que añada comentarios de documentación aunque no se lo pidas. No pasa nada; lo importante es observar cómo mejora la uniformidad al actualizar las instrucciones.

## Añade un estándar para todo el repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27. Todavía no incluye una regla de documentación en el código, por eso el ayudante generado no tiene comentarios.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Usa `.github/copilot-instructions.md` para las directrices globales y `*.instructions.md` para lenguajes, tipos de archivos o tareas específicos. La regla de comentarios de documentación afecta a todo el proyecto, por lo que corresponde al archivo global.

## Repite el mensaje y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para borrar el contexto anterior.
2. Abre `src/lib/publishers.ts` para que Copilot se centre en el archivo.
3. Envía el **mismo mensaje**:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto ahora empieza con un bloque parecido a este:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observa que la función propuesta incluye un comentario TSDoc parecido a este:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has orientado a Copilot para que siga un estándar nuevo y lo aplique al código sobre el que trabajarás en el ejercicio siguiente.

## Confirma las instrucciones y sube la rama

Los archivos de instrucciones, como cualquier otro archivo del repositorio, se administran mediante el control de código fuente.

1. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Comprueba que las instrucciones y el ayudante están presentes:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Sube la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Con la rama publicada, crea una PR asociada a la incidencia del backlog sobre las instrucciones. Copilot puede buscar la incidencia, crear la PR y combinarla.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actúa en GitHub. La plantilla del proyecto ya conecta las herramientas de GitHub. La primera vez que Copilot use una herramienta, VS Code puede pedirte que inicies sesión. Sigue las instrucciones para autorizarlo. Más adelante aprenderás cómo funciona esta conexión (Model Context Protocol).

1. Abre Copilot Chat en tu Codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista y confirma que está seleccionado **Agent**.
3. Pide a Copilot que encuentre la incidencia y cree una PR desde la rama actual:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará la PR.
5. Cuando se te pida **Allow** para las acciones de GitHub, revisa el comando y autorízalo si procede.
6. Una vez creada la PR, pide a Copilot que la combine y vuelva a `main`:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se te pida permiso para las acciones de GitHub y los comandos del shell, revisa el comando y autorízalo si procede.

¡Has creado y combinado una PR con GitHub Copilot!

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has usado Copilot Chat en VS Code para:

- enviar un mensaje de generación de código y observar el resultado con las instrucciones *existentes*.
- añadir un estándar global a `.github/copilot-instructions.md`.
- repetir el mismo mensaje y observar cómo el código adopta el estándar.
- confirmar las instrucciones y el ayudante en `main` para que el siguiente ejercicio pueda usarlos.

A continuación, aplicarás las instrucciones en el [modo agente][next-lesson] para añadir una funcionalidad al código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para mejorar las instrucciones personalizadas de Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas de GitHub Copilot][personal-instructions]
- [Awesome Copilot: colección de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
