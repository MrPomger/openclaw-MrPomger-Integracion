# Notas de Configuración — OpenClaw Connection

- **Configuración inicial e identidad:** Se realizó la instalación estándar ingresando la API Key correspondiente y personalizando el agente por chat con el nombre **Elco** y el saludo *"QLQ, soy Elco, ¿en qué puedo ayudarte hoy?"*.
- **Incidencia con la ruta del agente:** Durante la configuración general surgió un problema con la ruta del agente de IA, el cual se resolvió con apoyo del Project Manager (PM).
- **Optimización de RAM en el VPS:** Al conectar el MCP de Zapier, la extensión remota de VS Code consumía toda la memoria RAM del servidor, por lo que se migró la conexión SSH a **PowerShell** para completar la integración sin saturar recursos.
- **Seguridad en Google Workspace:** Se creó una cuenta de Google nueva y aislada exclusivamente para vincular **Google Docs** y **Google Calendar** mediante Zapier MCP sin comprometer datos personales.
- **Integración con Telegram:** El bot creado con BotFather se enlazó directamente y funcionó sin inconvenientes en las pruebas de extremo a extremo.
