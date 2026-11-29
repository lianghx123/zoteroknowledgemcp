# Obtener credenciales de API

| Qué quieres hacer | Qué necesitas |
| --- | --- |
| Instalar el complemento | Zotero y el XPI |
| Extraer un PDF para leerlo y buscar palabras clave | Una credencial de análisis de PaddleOCR o MinerU |
| Buscar por significado | Una clave de API de embeddings de Alibaba Cloud Model Studio (Bailian) |

El servicio de análisis recibe el PDF seleccionado. El servicio de embeddings recibe el texto extraído y las consultas semánticas. Comprueba las cuotas y los precios antes de procesar un lote. [Datos y privacidad](privacy.md)

## Análisis de PDF

Elige uno de los dos proveedores. En Zotero, abre **Ajustes → Knowledge MCP → Análisis de documentos**. Selecciona el servicio elegido antes de introducir la credencial en **Clave API**.

### PaddleOCR

1. Inicia sesión en el [https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr).
2. Abre la [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken), crea un token de acceso y cópialo.
3. Selecciona **PaddleOCR (PaddleOCR VL-1.6)** en Zotero y pega el token. Conserva la dirección predeterminada `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs`.

### MinerU

1. Inicia sesión en MinerU y abre la [gestión de tokens](https://mineru.net/apiManage/token).
2. Crea y copia un token para la API de análisis estándar. [Documentación de la API de MinerU](https://mineru.net/apiManage/docs)
3. Selecciona **MinerU (VLM)** en Zotero y pega el token. Conserva la dirección base `https://mineru.net/api/v4`.

Activa el análisis y guarda. En Zotero, haz clic con el botón derecho en un documento con un PDF local y elige **Añadir a la base de conocimientos**. Abre **Tareas de importación** y comprueba que finalice **Extraer el contenido del documento**. [Primer documento](quick-start.md)

## Embeddings para la búsqueda semántica

1. Inicia sesión en Alibaba Cloud. Activa Model Studio (Bailian) si te lo pide el portal.
2. Sigue la guía oficial para elegir una región y un espacio de trabajo, crear una clave de API y copiarla. El complemento utiliza por defecto la dirección de China (Pekín). La dirección y el modelo deben corresponder a la región de tu clave. [Guía internacional](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [Guía de China continental](https://help.aliyun.com/zh/model-studio/get-api-key)
3. Introduce la clave en el apartado de embeddings de **Ajustes → Knowledge MCP → Modelos y búsqueda**. Los valores predeterminados son `qwen3.7-text-embedding`, 768 dimensiones y `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`. Comprueba la disponibilidad del modelo en tu región. [Documentación de embeddings de Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. Prueba la conexión, activa los servicios de modelos y guarda y aplica los ajustes. Para los documentos ya analizados, ejecuta la vectorización y espera a que termine la indexación. [Configurar servicios](configuration.md)

Para conectar un agente de IA, crea un token de acceso MCP por separado en Zotero. [Configurar MCP](mcp.md)
