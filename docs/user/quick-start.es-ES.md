# Procesar el primer documento

Instala el complemento y elige un PDF que puedas abrir localmente en Zotero. Para leer el texto estructurado y buscar palabras clave, prepara una credencial de PaddleOCR o MinerU. Si vas a usar la búsqueda semántica, prepara también una clave de embeddings de Bailian. El servicio de análisis recibe el PDF seleccionado. [Instalar el complemento](installation.md) · [Obtener credenciales de API](api-credentials.md)

![Esquema desde un PDF local hasta el lector Markdown mediante la importación y la extracción](assets/showcase/first-paper-route.png)

## 1. Configura y guarda un servicio de análisis

Abre **Ajustes de Zotero → Knowledge MCP → Análisis de documentos**. En **Analizador**, elige **PaddleOCR (PaddleOCR VL-1.6)** o **MinerU (VLM)**. Introduce la credencial en **Clave API**, deja la dirección predeterminada, marca **Activar análisis** y pulsa **Guardar**.

Espera la confirmación de guardado. Consulta las direcciones y credenciales en [Configurar servicios](configuration.md).

## 2. Añade el artículo desde la biblioteca de Zotero

En la lista habitual de Zotero, haz clic derecho en el artículo y elige **Añadir a la base de conocimientos**. El artículo se añade a la biblioteca de conocimientos predeterminada y el PDF apto entra en la cola. Para elegir otra biblioteca o carpeta, usa **Añadir a la base de conocimientos…**.

## 3. Espera a que termine la extracción

Expande **Mi base de conocimientos** en la barra lateral izquierda y selecciona **Tareas de importación**. Abre la tarea del artículo y comprueba **Extraer el contenido del documento**. Una vez guardado el contenido, puedes leerlo y buscar texto. La indexación semántica es opcional.

Si no aparece la tarea, comprueba que el PDF esté disponible localmente y que el análisis esté activado y guardado. Si falla la extracción, abre los detalles, corrige el problema y vuelve a intentarlo. Consulta [Solución de problemas](troubleshooting.md).

## 4. Abre el PDF y pulsa M

Abre el mismo PDF en Zotero y pulsa **M** junto al botón de la barra lateral en la barra del lector. Si el PDF ya estaba abierto, ciérralo y vuelve a abrirlo. El panel Markdown muestra los títulos y el texto extraído.

[![Título, resumen e índice junto a la página 1 del PDF original](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

El panel izquierdo muestra el texto extraído en Markdown y el derecho, el PDF original. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Pulsa un título del índice o abre el panel de búsqueda y busca una palabra visible en el texto. Consulta [Lectura y edición](reader.md).

## 5. Busca en varios artículos o conecta un cliente

Encuentra pasajes mediante la [búsqueda de texto](search.md). Para buscar por significado, [configura un servicio de embeddings](configuration.md) y espera a la indexación. Para usar la biblioteca en una aplicación de IA local, [configura una conexión MCP](mcp.md).
