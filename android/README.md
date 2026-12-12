# Canal de actualizaciones de AG POS Android

Este directorio es exclusivo de **AG POS Android / Andrew15** y no sustituye las publicaciones de Windows.

- `android/latest.json` se creará únicamente cuando GitHub Actions publique una APK firmada de forma permanente.
- Los APK se publicarán como **pre-releases** con etiquetas `android-vX.Y.Z`; no se modifica el enlace `releases/latest/download` utilizado por el POS Windows.
- La APK Android verifica HTTPS, SHA-256, identificador, versión y mismo certificado de la app instalada.
- Android exige confirmación local de la instalación; Tailscale conecta la terminal con el HUB, pero no concede permisos para instalar silenciosamente.
- No publicar archivos .keystore, certificados privados, contraseñas ni PIN en este repositorio.

La primera firma estable requiere configurar `AG_POS_ANDROID_KEYSTORE_B64`, `AG_POS_ANDROID_STORE_PASSWORD`, `AG_POS_ANDROID_KEY_ALIAS` y `AG_POS_ANDROID_KEY_PASSWORD` como secretos en el repositorio privado de código.
