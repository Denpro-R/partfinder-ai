# PartFinder AI · VAG Ref Inspector · v18

El escáner usa OCR local LiteRT con cámara en directo. Marca automáticamente las referencias encontradas en el listado activo, incluidas varias referencias en una misma lectura. Una confusión OCR entre O/0 o B/8 se acepta cuando corresponde a un único código del listado; las lecturas con otros cambios siguen requiriendo revisión.

«Nuevo Listado» admite Excel/CSV y fotos. Una foto de listado se lee localmente, presenta las filas detectadas para corregirlas o quitarlas y crea el proyecto en IndexedDB después de pulsar «Guardar Listado en iPhone». El guardado se confirma solo si la transacción termina correctamente.

La cabecera muestra el logo SEAT/CUPRA a la izquierda, el icono y el título centrados y «+ Nuevo» a la derecha, en una sola fila. Al girar el iPhone, la app aprovecha el ancho de la pantalla. En móviles apaisados anchos, el escáner y el listado aparecen en dos columnas. Los demás elementos de la interfaz VAG Ref Inspector conservan su estructura.

Al reconocer una pieza, el escáner lleva directamente a la tarjeta verde «Pieza en listado». La tabla conserva la marca de cada referencia encontrada sin desplazar la pantalla hacia esa fila. Cada fila marcada cuenta cuántas veces se encontró la pieza; «Borrar» restablece su marca y su contador. El recuadro de «Listado cargado» indica el total de referencias y la suma de piezas encontradas.

Las imágenes no se envían a Gemini ni a otro servicio OCR y las fotos del escáner no se guardan en el carrete. La primera descarga del motor requiere Internet. Los listados creados desde una foto conservan una copia comprimida en el almacenamiento local de la aplicación para mostrar la posición de la referencia.

La vista de cámara queda por encima de la cabecera y la tabla durante el escaneo. El contador de «Listado cargado» se mantiene en dos líneas. En la tarjeta verde se omite la frase «O/0 o B/8 interpretado».
