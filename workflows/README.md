# Exportaciones de workflows

El archivo `Consultas_EcoBici_por_Telegram.json` es la copia preparada para publicar. La exportación original se guarda localmente en `workflows/local/`, carpeta excluida de Git.

Antes de agregarlas al repositorio, revisá y quitá o reemplazá:

- IDs de chat de Telegram y datos personales.
- Referencias específicas de la instancia que no sean necesarias.
- Tokens, contraseñas, claves u otros secretos.

Al importar el workflow público en otra instancia, habrá que seleccionar las credenciales propias de PostgreSQL, Telegram y Ollama. Los IDs de nodo se conservan para la estructura; los IDs de webhook se regeneraron en la copia pública.
