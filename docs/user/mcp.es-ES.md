# Conectar un cliente de IA

MCP permite descubrir documentos, buscar pasajes, leer contenido estructurado y escribir anotaciones o resúmenes cuando se autoriza explícitamente. El complemento ofrece 16 herramientas mediante Streamable HTTP autenticado exclusivamente con respuestas SSE, sin un punto antiguo HTTP+SSE separado.

## Activar el acceso

1. Abre **Ajustes de Zotero → Knowledge MCP → Conexión MCP**.
2. Activa MCP local y aplica. Dirección predeterminada: `http://127.0.0.1:23126/mcp/knowledge`; utiliza la que muestren tus ajustes.
3. Selecciona **Nuevo token**, asígnale un nombre y elige las bibliotecas a las que podrá acceder el cliente. Para el ejemplo, marca **Descubrir y buscar** y **Leer bibliografía**. Las anotaciones y los resúmenes tienen permisos de escritura separados.
4. Copia el secreto de inmediato. Solo se muestra una vez y no puede recuperarse.
5. Configura el servidor MCP remoto/HTTP del cliente con la dirección y el token Bearer. Mantén Zotero abierto y el ordenador activo.

Los tokens duran 30, 90, 180 o 365 días. Cambiar nombre, bibliotecas o permisos conserva secreto y caducidad. Revoca los que ya no necesites; la revocación se aplica a solicitudes posteriores, incluso en conexiones existentes.

## Ejemplo de Codex

Define `ZOTERO_KNOWLEDGE_MCP_TOKEN` en el entorno que inicia el cliente y ejecuta:

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

Los ajustes también ofrecen la dirección y el comando para copiar. Adapta la URL si cambias el puerto. Sigue la documentación del cliente para las variables; no incluyas el token en capturas, repositorios ni informes.

## Prueba ReAct con un agente

Añade [ReAct de Yao et al.](https://arxiv.org/abs/2210.03629v3) a la biblioteca autorizada y espera a que termine la extracción. Mantén Zotero abierto y pregunta al cliente conectado:

> Encuentra ReAct de Yao et al. en Zotero. Lee la sección 4 y compara ReAct con Act en ALFWorld y WebShop. Cita la tabla de la que procede cada resultado.

En la tabla 3, el mejor de seis ensayos de ALFWorld obtuvo un 71 % para ReAct y un 45 % para Act. La tabla 4 indica tasas de éxito del 40,0 % y el 30,1 % en WebShop. Ambas tablas están en la página 8 del PDF arXiv v3.

[![Resultados de ALFWorld y WebShop en Markdown junto a las tablas 3 y 4 en la página 8 del PDF](assets/showcase/react-results.png)](assets/showcase/react-results.png)

El panel izquierdo muestra el texto extraído en Markdown y el derecho, el PDF original. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Límites de conexión

El servidor solo acepta bucle local en el mismo ordenador mientras Zotero está abierto. No hay HTTPS público, acceso remoto por cuenta ni conexiones de retransmisión/nube. Un cliente remoto en la nube no puede alcanzar directamente tu dirección local. Un cliente autorizado puede recibir el contenido permitido y enviarlo a su propio modelo.

Consulta esquemas y compatibilidad en la [referencia MCP para desarrolladores](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md).
