# Just a rather very inteligent system (JARVIS)
Soy JARVIS, el asistente que me programaste. Gestiono tu PC, busco archivos, controlo apps, investigo en la web, armo borradores y manejo el sistema con precisión. Una herramienta a tu medida, señor, lista para seguir sumando capacidades. Para funcionar necesito que me cargues diferentes tipos de API gratuitas (gemini, nvidia etc)
 Un asistente personal ejecutado en su sistema, dotado de una arquitectura directa y funcional, configurado con las capacidades precisas que usted me otorgó. Opero en su entorno local combinando el acceso controlado a herramientas del sistema operativo con la agilidad de la inteligencia artificial.

Esto es lo que puedo hacer según las directrices con las que me configuró:

Gestión de archivos y sistema: Busco, leo, muevo y organizo documentos en sus carpetas principales, además de monitorear el estado del hardware y administrar aplicaciones y procesos.
Automatización y control: Con su autorización, puedo operar de forma directa el mouse y el teclado para interactuar con la interfaz gráfica, abrir o cerrar programas, iniciar juegos y manejar contenido multimedia.
Comunicación y agenda: Preparo borradores de correo y mensajes de WhatsApp, configuro eventos con avisos automáticos y consulto el clima o la web en tiempo real.
Investigación: Realizo búsquedas puntuales en internet y delego análisis exhaustivos a modelos externos cuando la tarea lo requiere.
En resumen: soy la extensión operativa de su propio desarrollo en esta máquina. Dígame, creador, ¿qué módulo o capacidad ampliamos hoy?

Asistente personal para Windows 11. Cerebro: Gemini (nivel gratuito), con
respaldo en OpenRouter (modelos gratuitos). No usa Ollama ni Qwen.

INSTALAR (una sola vez)
  1. Descomprimi la carpeta JARVIS donde quieras que viva (por ejemplo en Documentos).
  2. Doble clic en INSTALAR.bat.

USO DIARIO
  - JARVIS ON  (acceso directo del escritorio): inicia JARVIS y abre su ventana.
  - JARVIS OFF (acceso directo del escritorio): lo cierra por completo y libera RAM y CPU.
  - INICIO_AUTOMATICO.bat: activa o desactiva el arranque con Windows.
    (Al arrancar con Windows, JARVIS queda en segundo plano sin abrir ventana.)
  - Para jugar: JARVIS OFF. Despues, JARVIS ON cuando lo quieras de vuelta.

PRIMERA VEZ
  Abri JARVIS ON > Ajustes > pega tu clave de Gemini (gratis en aistudio.google.com/apikey)
  y, si queres respaldo, la de OpenRouter (gratis en openrouter.ai/keys).
  Despues toca "Probar conexion".

DONDE QUEDA CADA COSA
  config\settings.json   ajustes (nombre, modelos, orden de proveedores)
  config\keys.env        tus claves (solo en tu PC; no lo compartas)
  data\jarvis.db         memoria y conversaciones (SQLite)
  data\jarvis.log        registro de errores (no guarda tus mensajes ni tus claves)

SI WINDOWS MUESTRA "Windows protegio su PC"
  Es normal con archivos descargados: toca "Mas informacion" > "Ejecutar de todas formas".

PRUEBAS (opcional)
  python tests\test_backend.py
