# Instalación y actualización

[Descargar XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[Suma de verificación SHA-256](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Notas y todas las versiones](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Requisitos

Instala Zotero 10.0.x. Para instalar el complemento solo necesitas Zotero y el XPI. Cuando vayas a procesar un artículo, ten a mano un PDF local y una credencial de API de un servicio de análisis. [Obtener credenciales de API](api-credentials.md)

## Instala el XPI en Zotero

![Esquema del recorrido desde el archivo XPI hasta Knowledge MCP en los ajustes de Zotero, pasando por el gestor de extensiones](assets/showcase/install-route.png)

1. **Descarga.** Guarda [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) en una carpeta fácil de encontrar, como Descargas. En los archivos de la versión en GitHub, elige el que termina en `.xpi`.
2. **Abre el gestor.** En la aplicación de escritorio Zotero, elige **Herramientas → Extensiones**. Pulsa el icono de engranaje en la parte superior.
3. **Elige el archivo.** Selecciona **Instalar extensión desde archivo…**, abre el XPI descargado y confirma la instalación. Reinicia Zotero si te lo pide.
4. **Comprueba la instalación.** Busca **Zotero Knowledge MCP** en la lista de extensiones. Abre los ajustes desde **Editar** en Windows o Linux, o desde **Zotero** en macOS, y elige **Knowledge MCP**.

Si se abre el panel, la instalación ha terminado. El análisis, la búsqueda semántica y MCP están desactivados al principio. [Obtener credenciales de API](api-credentials.md) · [Procesar el primer documento](quick-start.md)

Si Zotero rechaza el archivo, comprueba la extensión `.xpi`, la versión de Zotero y la suma de comprobación que se explica abajo. Consulta [Solución de problemas](troubleshooting.md).

## Comprobar la descarga

Descarga `SHA256SUMS` de la misma versión y compara el hash del XPI con esta salida:

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

En macOS: `shasum -a 256 zotero-knowledge-mcp.xpi`; en Linux: `sha256sum zotero-knowledge-mcp.xpi`.

## Actualizar con seguridad

1. Cierra Zotero y crea una copia externa de todo su directorio de datos, incluido `knowledgemcp/`.
2. Lee las notas de la versión de destino e instala su XPI con los mismos pasos.
3. Conserva la copia hasta comprobar bibliotecas y documentos procesados.

Las versiones preliminares siempre se instalan y actualizan manualmente. El canal automático solo ofrece versiones estables verificadas. Los ajustes de actualización de Zotero controlan su instalación. Sin una versión estable publicada, la fuente permanece vacía. Instalar un XPI anterior no reduce la versión del esquema; la recuperación requiere una copia externa compatible si una versión antigua rechaza un esquema más reciente.

Desactivar o desinstalar conserva los datos. Consulta [Datos y privacidad](privacy.md) antes de restablecer o cambiar el directorio de Zotero.
