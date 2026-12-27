# Mi Capital para Android

Proyecto Android que empaqueta la aplicación HTML local dentro de un WebView. No necesita publicar la web ni conectarse a Internet para mostrar la aplicación. Los datos de la aplicación se guardan en el almacenamiento local de WebView.

## Compilar sin Android Studio

1. Sube el contenido de este proyecto a la raíz de un repositorio GitHub **privado**.
2. Abre la pestaña **Actions** y habilita GitHub Actions si GitHub lo solicita.
3. Ejecuta **Build Mi Capital APK** con **Run workflow**, o espera a que termine el flujo tras subir los archivos.
4. Abre la ejecución completada y descarga el artefacto `mi-capital-apk`.
5. Descomprime el artefacto en el móvil e instala `app-debug.apk`.

La APK de depuración sirve para instalar y probar en tu dispositivo. No es una publicación de Play Store ni una APK firmada para distribución pública.
