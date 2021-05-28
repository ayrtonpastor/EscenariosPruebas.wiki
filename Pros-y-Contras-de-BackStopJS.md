## ResembleJS:
| Pros         |Contras  |
|------------- |---------|
|* Los primeros pasos son más sencillos que backstop|* Documentación incompleta, no ofrece una descripción de todas sus funcionalidades.|
|* Metodología de implementación orientada a desarrollo iterativo|* Requiere validación de un humano.|
|* Flexible para usar con cualquier framework|* Esfuerzo adicional generando reporte de HTML.|
|* Iguala la escala entre ambas imágenes|* No tiene una integración sencilla con la herramienta de pruebas|
|* Permite definir como realizar la comparación entre ambas imagenes. Puede ser muy estricta en la comparación o definiendo un umbral entre las imágenes (colores, antialiasing y alfa).||
|* Calcula el porcentaje de diferencia entre las comparaciones.||

## BackStopJS:
| Pros         |Contras  |
|------------- |---------|
|* Genera un reporte html de forma automática |* No es amigable si se requiere modificar o crear un reporte personalizado|
|* Cada uno de los escenarios a comparar tiene un sección independiente y definida de configuración|* En cada ejecución se guarda las imagenes usadas incrementando considerablemente el tamaño de la carpeta de archivos|
|* Permite su uso como una herramienta "stand alone" o integrada dentro de una aplicación especifica|* Se requiere un paso inicial para ajustar los screenshots que toma como referencia|
|* Las rutas de las carpetas requeridas son fácilmente ajustables||
|* Permite el uso de múltiples archivos de configuración||
|* Se pueden usar diferentes viewports con tamaños personalizables||
|* Permite ajustar valor del porcentaje de comparacion para aprobar o fallar la prueba||






