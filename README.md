# PracticaWorkflows

**Autor:** Maximiliano Astor

Automatización con triggers de GitHub Actions. En `.github/workflows/` hay un flujo distinto por evento, para practicar cuándo se ejecuta cada uno.

## Resumen de los 6 triggers

| Trigger | Qué hace (resumen) |
|--------|---------------------|
| **push** | Se ejecuta al hacer `push` a una rama que contenga el workflow. |
| **pull_request** | Se ejecuta al abrir, actualizar o volver a abrir un pull request (según la config por defecto del evento). |
| **issues** | Se ejecuta ante eventos de issues (p. ej. abrir, editar, cerrar), según lo definido en el workflow. |
| **issue_comment** | Reacciona a comentarios; en este repo el job **solo corre** si el comentario es en un **pull request** (no en un issue suelto). |
| **workflow_dispatch** | Ejecución **manual** desde la pestaña Actions; incluye un input tipo **choice** (nivel de alerta) e imprime el valor elegido. |
| **schedule** | Se ejecuta según un **cron**; aquí está configurado **cada 5 minutos** (UTC) e imprime un mensaje fijo de ejecución programada. El mismo flujo acepta `workflow_dispatch` para probarlo sin esperar al cron. |
