# PartFinder AI · VAG Ref Inspector · v12

El botón «Escanear Pieza» abre una cámara en directo con OCR local LiteRT. No guarda fotos en el carrete ni envía imágenes a un servicio OCR. La primera lectura descarga el motor y sus modelos; por eso requiere conexión. El reconocimiento se ejecuta en el dispositivo y no tiene coste por lectura. La disponibilidad sin conexión del motor tras la primera descarga depende de la caché del navegador.

Una única referencia con coincidencia exacta debe repetirse en dos lecturas para marcar automáticamente la pieza del listado activo. Si aparecen varias referencias, la app deja elegir. Una lectura sin coincidencia exacta no marca ninguna pieza automáticamente; se muestra para revisión y la búsqueda existente puede proponer una coincidencia cercana que exige confirmación.

El diseño principal, el buscador manual, el filtro, los listados y las marcas persistentes conservan su estructura de la versión 11. El flujo anterior con Atajos permanece en el código como alternativa técnica, pero el botón principal ya no lo abre.

Esta versión está preparada para revisión local. La página de prueba aislada se validó por el usuario en iPhone, incluso con letra manuscrita. La integración completa aún requiere una prueba con etiquetas reales y un listado activo en el iPhone antes de sustituir la versión publicada.
