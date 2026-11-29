# Zotero Knowledge MCP

Lee artículos estructurados en Zotero y deja que tu agente de IA consulte esa misma bibliografía. Zotero Knowledge MCP organiza los PDF seleccionados en una base local con secciones, tablas, figuras y bloques de texto.

[Lectura estructurada](#structured-reading) · [Conectar un agente](#connect-agent) · [Instalación y APIs](#install-and-api)

**Versión actual: 0.2.0-preview.1.** Requiere Zotero **10.0.x**. La validación nativa se realizó en Windows con Zotero 10.0.6–10.0.8; queda pendiente una validación equivalente en macOS y Linux. Esta versión preliminar se instala y actualiza manualmente.

[Descargar XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[Suma de verificación SHA-256](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Notas y todas las versiones](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Lee un artículo estructurado junto al PDF original { #structured-reading }

Pulsa **M** en el lector de PDF de Zotero para abrir el panel Markdown. Usa el índice para ir a una sección y comparar las figuras, tablas y texto con el PDF. Puedes editar y guardar correcciones cuando haga falta.

El panel izquierdo muestra el texto extraído en Markdown y el derecho, el PDF original. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![Título, resumen e índice junto a la página 1 del PDF original](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*Título, resumen e índice junto a la página 1 del PDF original.*

[![Figura 1 y su pie junto a la misma figura en la página 2 del PDF](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Figura 1 y su pie junto a la misma figura en la página 2 del PDF.*

[![Un párrafo continuo en Markdown junto al salto entre las páginas 3 y 4 del PDF](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*Un párrafo continuo en Markdown junto al salto entre las páginas 3 y 4 del PDF.*

[![Resultados de ALFWorld y WebShop en Markdown junto a las tablas 3 y 4 en la página 8 del PDF](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*Resultados de ALFWorld y WebShop en Markdown junto a las tablas 3 y 4 en la página 8 del PDF.*

[![La cita de WebGPT enlazada a su referencia bibliográfica junto al pasaje de la página 9 del PDF](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*La cita de WebGPT enlazada a su referencia bibliográfica junto al pasaje de la página 9 del PDF.*

[Guía de lectura](reader.md)

## Da a un agente de IA acceso a la base mediante MCP { #connect-agent }

Un agente compatible en el mismo equipo puede buscar en las bibliotecas autorizadas, localizar un artículo y leer una sección o bloque concreto. Los resultados contienen Markdown e identificadores que permiten rastrear los pasajes hasta el artículo.

[![MCP conecta Zotero con un agente de IA](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[Conexión MCP](mcp.md) · [Bibliotecas de conocimiento](knowledge-libraries.md) · [Búsqueda](search.md)

## Instala el complemento y lee tu primer artículo { #install-and-api }

1. [Instala el complemento](installation.md) — Instala el XPI en Zotero y comprueba que **Knowledge MCP** aparece en los ajustes.
2. [Obtener credenciales de API](api-credentials.md) — Consigue un token de análisis de PaddleOCR o MinerU. Si vas a buscar por significado, consigue también una clave de embeddings de Bailian.
3. [Procesa tu primer documento](quick-start.md) — Configura un servicio de análisis, añade un PDF y abre el texto Markdown con **M**.
4. [Conexión MCP](mcp.md) — Activa MCP cuando quieras conectar un agente con la biblioteca.

[Configura la búsqueda semántica](configuration.md) · [Datos y privacidad](privacy.md) · [Solución de problemas](troubleshooting.md)

Autor: [lianghx123](https://github.com/lianghx123). El [código y las versiones](https://github.com/lianghx123/zoteroknowledgemcp) son de acceso público.
