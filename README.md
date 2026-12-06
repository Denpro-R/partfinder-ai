# PartFinder AI · VAG Ref Inspector

Versión 11: prueba del reconocimiento de texto local del iPhone mediante Atajos. La interfaz y los listados de la PWA se mantienen. No se usa un servicio OCR de pago ni se guarda cada foto en el álbum.

## Instalar el Atajo una sola vez en el iPhone

1. Abre **Atajos** y pulsa **+**. Ponle exactamente el nombre **PartFinder OCR**.
2. Añade la acción **Tomar foto**. Debe entregar la foto a la siguiente acción. No añadas **Guardar en álbum**.
3. Añade **Extraer texto de imagen** y selecciona la foto tomada como entrada.
4. Añade **Copiar en portapapeles** y selecciona como entrada el texto extraído.
5. Guarda el Atajo. Ejecútalo una vez desde Atajos para aceptar los permisos que solicite iOS.

Los nombres de las acciones pueden variar ligeramente según la versión de iOS. El Atajo debe contener esas tres acciones, en ese orden.

## Uso

1. Abre PartFinder desde su icono de la pantalla de inicio y pulsa **Escanear Pieza**. La primera vez, pulsa **Abrir Atajo** en la ventana que aparece.
2. Haz la foto en Atajos y confirma la captura.
3. Vuelve a PartFinder con el selector de apps del iPhone.
4. Pulsa **Leer resultado**, comprueba la referencia y pulsa **Buscar referencia**. Si la lectura es parecida a una pieza del listado, confirma la sugerencia antes de marcarla.

El regreso automático por URL abriría Safari, que en iPhone puede tener listados locales distintos de los de la PWA instalada. Por eso esta versión usa el portapapeles y el retorno manual. El botón **Usar cámara normal** conserva la alternativa de la versión anterior.

## Actualización del sitio

Sube todos los archivos de este paquete a la raíz del repositorio, manteniendo la carpeta `assets`. Los directorios antiguos `assets/ocr` y `assets/paddleocr` ya no se usan y se pueden retirar del repositorio. Reemplazar los archivos del sitio no borra los listados guardados en el iPhone; evita eliminar el icono de la PWA o borrar sus datos hasta tener una copia de tus listados.
