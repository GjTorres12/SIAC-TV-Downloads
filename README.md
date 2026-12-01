# SIAC TV — Nexora Systems

Repositorio público reservado exclusivamente para instaladores auditados de SIAC TV. **Todavía no hay una versión publicada ni un código Downloader activo.**

## Estado de la primera publicación

El paquete de Actions 46072473237 contiene una APK 0.4 beta de tipo debug y un IPK webOS 0.3.0 de QA, configurados para el entorno QA del Centro Médico San Marcos. No se han incluido estos archivos aquí como versión oficial.

Para publicar:

1. Preparar la configuración autorizada para el Centro Médico San Marcos, sin incluir enlaces privados de pantalla, tokens, credenciales ni datos de pacientes.
2. Firmar la APK con una clave de distribución estable, custodiada fuera de este repositorio; conservar la misma clave, identificador de paquete y versionCode creciente para futuras actualizaciones. Verificar la firma con apksigner y probar una actualización real.
3. Auditar el contenido del IPK y APK y validar las funciones en el JVC Google TV y un LG webOS compatible.
4. Publicar una Release con SIAC-TV.apk, SIAC-TV.ipk, instrucciones, versión y SHA256SUMS.txt. Mantener exactamente esos nombres en cada Release.
5. Descargar de forma anónima ambos archivos desde los enlaces de la última Release y verificar tipo, SHA256 y firma antes de generar el código Downloader en go.aftvnews.com para la URL directa de la APK.

En el JVC: abrir Downloader, introducir el código verificado, descargar la APK, permitir la instalación de aplicaciones desconocidas solo para Downloader, instalar, abrir SIAC TV y configurar el enlace privado de pantalla desde SIAC. Desactivar luego el permiso de instalación desconocida. No introducir el enlace privado en este repositorio ni en Downloader.
