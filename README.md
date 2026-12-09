# Jira sync con GitHub Actions

Cuando se hace `push` a cualquier rama, el workflow `.github/workflows/jira-sync.yml`:

1. Busca la clave de ticket (ej. `TS-1`) en el nombre de la rama y, si no aparece, en el mensaje del commit.
2. Si no hay clave, termina sin errores y no toca Jira.
3. Si hay clave, en el ticket de Jira:
   - agrega un comentario con autor, rama, mensaje y enlace del commit;
   - lo mueve al estado **Code Review**;
   - asigna el campo personalizado **Code Reviewer**.

## Secrets necesarios (Settings > Secrets and variables > Actions)

| Secret | Contenido |
|---|---|
| `JIRA_BASE_URL` | URL del sitio Jira (`https://tusitio.atlassian.net`) |
| `JIRA_USER_EMAIL` | Email de la cuenta Atlassian dueña del token |
| `JIRA_API_TOKEN` | API token de Atlassian |
| `JIRA_REVIEWER_ACCOUNT_ID` | accountId del usuario revisor |
| `JIRA_REVIEWER_FIELD_ID` | ID del campo Code Reviewer (`customfield_XXXXX`) |

Los valores nunca se guardan en el repositorio.

## Prueba

- Rama `feature/TS-1-descripcion` + commit + push: el ticket se actualiza.
- Rama `feature/sin-ticket` + commit + push: el pipeline termina en verde sin cambios en Jira.
