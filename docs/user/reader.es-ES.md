# Leer y editar el texto extraído

Tras el análisis, abre el PDF en el lector nativo de Zotero y pulsa **M**. El panel Markdown muestra el texto publicado del adjunto con fórmulas, tablas, imágenes y contexto disponibles. El PDF y las anotaciones permanecen en el lector nativo.

## Navegación

- El **Índice** sigue el encabezado actual y sus antecesores durante la lectura.
- La búsqueda documental encuentra texto o resultados de modelos dentro del PDF.
- Pasa el cursor o enfoca una cita reconocida para consultar referencias y acciones. Las coincidencias ambiguas pueden mostrar varios candidatos.
- La barra flotante cambia el tamaño del texto o vuelve al inicio.

Visibilidad, proporción de paneles, ajustes del índice y tamaño persisten entre documentos y reinicios. La extracción y las citas pueden contener errores; comprueba redacción y atribuciones exactas en el PDF.

## Corregir un bloque

1. Activa la edición con el lápiz o el menú contextual del bloque.
2. Edita Markdown y alterna código y vista previa. Las fórmulas son editables cuando el mapeo lo permite.
3. Aplica el bloque para actualizar la vista de trabajo, el índice y la búsqueda textual local.
4. Usa deshacer/rehacer y **Guardar documento** para publicar los cambios.

El cambio de tipo, la inserción y el borrado confirmado están disponibles para bloques con origen inequívoco. No todos admiten todas las operaciones.

Aplicar un bloque no guarda el documento. Los cambios sin guardar y el historial en memoria se pierden al cerrar el lector PDF o reiniciar Zotero/el complemento. Ocultar Markdown conserva la sesión.

Guardar publica una generación nueva con detección de conflictos. Se pueden reutilizar vectores compatibles sin cambios; el texto modificado sigue la política de embeddings en segundo plano. Ante un conflicto, conserva el texto pendiente antes de recargar.

## ReAct en Zotero { #react-showcase }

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
