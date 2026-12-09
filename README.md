# Conexión entre GitHub y Jira

## Qué hace

Cada vez que subo un commit (`push`), el pipeline revisa si el nombre de la rama o el mensaje del commit tiene la clave de un ticket de Jira, por ejemplo `TS-1`.

- **Si la tiene:** escribe un comentario en el ticket con el autor, la rama, el mensaje y el enlace del commit, lo pasa al estado **Code Review** y le asigna un revisor en el campo **Code Reviewer**.
- **Si no la tiene:** termina sin hacer nada y sin errores.

## Secrets que necesita

Se guardan en GitHub (Settings > Secrets and variables > Actions). Aquí solo van los nombres:

- `JIRA_BASE_URL`: la dirección de mi sitio de Jira.
- `JIRA_USER_EMAIL`: el correo de mi cuenta de Atlassian.
- `JIRA_API_TOKEN`: el token para que GitHub pueda entrar a Jira.
- `JIRA_REVIEWER_ACCOUNT_ID`: el identificador de la persona que será el revisor.
- `JIRA_REVIEWER_FIELD_ID`: el identificador del campo Code Reviewer en Jira.
