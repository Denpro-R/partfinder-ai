# PartFinder AI · VAG Ref Inspector · v13

El botón «Escanear Pieza» usa OCR local LiteRT con cámara en directo. Cuando detecta una o varias referencias exactas del listado activo, marca todas las filas correspondientes sin pedir confirmación. Las referencias que no coinciden exactamente siguen requiriendo revisión.

«Nuevo Listado» admite Excel/CSV y fotos. Una foto de listado se lee con el mismo OCR local, presenta las filas detectadas para corregirlas o quitarlas y, al pulsar «Guardar Listado en iPhone», crea el proyecto en IndexedDB. El guardado se confirma solo si la transacción termina correctamente.

Las imágenes no se envían a Gemini ni a otro servicio OCR y las fotos del escáner no se guardan en el carrete. La primera descarga del motor requiere Internet. Los listados creados desde una foto conservan una copia comprimida en el almacenamiento local de la aplicación para mostrar la posición de la referencia.

Se mantiene la interfaz VAG Ref Inspector, el buscador manual, el filtro y la persistencia de marcas. La precisión de filas y descripciones extraídas de fotografías depende de la calidad y disposición de la tabla; por eso se ofrece una revisión antes del guardado.
