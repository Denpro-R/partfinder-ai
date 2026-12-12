# PartFinder AI · VAG Ref Inspector · v28

El icono de la pantalla de inicio se ha sustituido por la nueva imagen «Chip y lupa», con el motivo más grande. Se incluyen tamaños de 180, 192 y 512 píxeles, con nombres nuevos para que el navegador solicite la imagen actualizada. El logo de la cabecera permanece igual. Una instalación ya existente en iPhone puede conservar el icono anterior. Si tiene listados o marcas, no la elimines solo para cambiar el icono: esa instalación guarda sus datos localmente.

En la tabla, fila y referencia se mantienen en una línea. Solo la descripción puede ocupar hasta dos líneas, separando por espacios sin partir palabras. La descripción completa sigue disponible en la tarjeta de coincidencia. La tabla continúa sin desplazamiento lateral.

La tabla de «Listado cargado» se ajusta al ancho disponible. Sus cuatro columnas mantienen proporciones fijas; fila y referencia permanecen en una línea, mientras que la descripción puede ocupar hasta dos. El desplazamiento vertical para consultar más filas permanece.

Al buscar o escanear una referencia, la tarjeta de resultado aparece sin mover la página. La fila encontrada sigue marcada en el listado inferior, pero no se desplaza la pantalla hasta ella.

La tarjeta verde de coincidencia muestra el rótulo «Descripción».

## Identidad y presentación de referencias

El logo de la cabecera se ha sustituido por la imagen nueva. La tabla, la tarjeta de coincidencia, el historial y la vista previa de importación desde foto presentan las referencias en bloques de tres desde la izquierda: `2Q0916107E` aparece como `2Q0 916 107 E`, y una referencia de 11 caracteres termina con un bloque de dos. Esta separación es visual: la búsqueda y el escáner siguen comparando los códigos sin espacios. Se aplica también a los listados ya guardados en el dispositivo.

## Corrección de NombreCOPS

El importador de fotos reconoce el identificador de 15 caracteres en cuatro bloques `XX X XXXXXXXXXXX X`, incluso si el OCR junta todos los caracteres. En la vista previa se muestra en un campo editable. La corrección escrita por el usuario tiene prioridad sobre la lectura automática. Si el campo no tiene ese formato, la app detiene el guardado y pide revisarlo. El nombre se muestra en el selector con el total de piezas una sola vez.

## Foto de un listado tabulado

Si la foto muestra las columnas `NombreCOPS`, `Número de pieza_12`, `Denom. pieza` y `Combinación PrNr`, el OCR usa la posición de las palabras para separar los campos. La descripción se obtiene solo de `Denom. pieza`; el nombre del vehículo se toma del valor repetido bajo `NombreCOPS`. Si algún encabezado no se lee, se infiere la posición de la descripción a partir de las referencias y la columna de códigos PrNr. La vista previa permite corregir cualquier lectura antes de guardar. La selección de proyectos muestra el número de piezas una sola vez.

Los proyectos de foto guardados con versiones anteriores conservan sus datos. Para aplicar esta corrección a una foto ya importada, hay que volver a importarla.

## Excel de comisionado

Al cargar un Excel con las cabeceras `NombreCOPS`, `Número de pieza_12` y `Denom. pieza`, la app toma el nombre del vehículo de la columna B, la referencia de la D y la descripción de la E. Conserva el número de fila original. Las referencias se comparan sin espacios ni separadores, por lo que `2Q0915107E` y `2Q0 915 107 E` equivalen.

El filtro de filas guardado en el Excel determina el listado de trabajo. En el archivo de ejemplo, se muestran 22 piezas filtradas de 3.542. El botón «Vehículo completo» permite consultar y buscar todas las filas; «Volver a filtradas» recupera el listado de trabajo. El contador y el nombre del vehículo indican el tamaño de la vista activa. En el vehículo completo, una lectura de una referencia repetida marca una sola fila pendiente. La tabla carga 120 filas por bloque para mantener la respuesta del iPhone.

## Cámara

Durante el escaneo se puede ampliar la imagen con dos dedos o con el control de zoom. Si el navegador ofrece control de zoom de la cámara, la app lo utiliza; en caso contrario amplía la imagen central que se muestra y se analiza. Este último modo no añade detalle a la fotografía.

El escáner usa OCR local LiteRT con cámara en directo. Marca automáticamente las referencias encontradas en el listado activo, incluidas varias referencias en una misma lectura. Una confusión OCR entre O/0 o B/8 se acepta cuando corresponde a un único código del listado; las lecturas con otros cambios siguen requiriendo revisión.

«Nuevo Listado» admite Excel/CSV y fotos. Una foto de listado se lee localmente, presenta las filas detectadas para corregirlas o quitarlas y crea el proyecto en IndexedDB después de pulsar «Guardar Listado en iPhone». El guardado se confirma solo si la transacción termina correctamente.

La cabecera muestra el logo SEAT/CUPRA a la izquierda, el icono y el título centrados y «+ Nuevo» a la derecha, en una sola fila. Al girar el iPhone, la app aprovecha el ancho de la pantalla. En móviles apaisados anchos, el escáner y el listado aparecen en dos columnas. Los demás elementos de la interfaz VAG Ref Inspector conservan su estructura.

Al reconocer una pieza, el escáner lleva directamente a la tarjeta verde «Pieza en listado». La tabla conserva la marca de cada referencia encontrada sin desplazar la pantalla hacia esa fila. Cada fila marcada cuenta cuántas veces se encontró la pieza; «Borrar» restablece su marca y su contador. El recuadro de «Listado cargado» indica el total de referencias y la suma de piezas encontradas.

Las imágenes no se envían a Gemini ni a otro servicio OCR y las fotos del escáner no se guardan en el carrete. La primera descarga del motor requiere Internet. Los listados creados desde una foto conservan una copia comprimida en el almacenamiento local de la aplicación para mostrar la posición de la referencia.

La vista de cámara queda por encima de la cabecera y la tabla durante el escaneo. El contador de «Listado cargado» se mantiene en dos líneas. En la tarjeta verde se omite la frase «O/0 o B/8 interpretado».
