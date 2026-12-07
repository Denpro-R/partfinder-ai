# PartFinder AI · VAG Ref Inspector · v16

El escáner usa OCR local LiteRT con cámara en directo. Marca automáticamente las referencias encontradas en el listado activo, incluidas varias referencias en una misma lectura. Una confusión OCR entre O/0 o B/8 se acepta cuando corresponde a un único código del listado; las lecturas con otros cambios siguen requiriendo revisión.

«Nuevo Listado» admite Excel/CSV y fotos. Una foto de listado se lee localmente, presenta las filas detectadas para corregirlas o quitarlas y crea el proyecto en IndexedDB después de pulsar «Guardar Listado en iPhone». El guardado se confirma solo si la transacción termina correctamente.

La cabecera muestra el logo SEAT/CUPRA mucho más grande. En vertical, el título queda centrado debajo del logo para darle espacio; al girar el iPhone, la app aprovecha el ancho de la pantalla. En móviles apaisados anchos, el escáner y el listado aparecen en dos columnas. Los demás elementos de la interfaz VAG Ref Inspector conservan su estructura.

Las imágenes no se envían a Gemini ni a otro servicio OCR y las fotos del escáner no se guardan en el carrete. La primera descarga del motor requiere Internet. Los listados creados desde una foto conservan una copia comprimida en el almacenamiento local de la aplicación para mostrar la posición de la referencia.
