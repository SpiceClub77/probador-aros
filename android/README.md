# Probador Eclips para Android

Proyecto de Android Studio (Kotlin). Es una app que abre el probador web
(https://spiceclub77.github.io/probador-aros/) dentro de un WebView, con:

- elegir fotos del teléfono (subir aros y orejas),
- guardar las imágenes directo en la galería (carpeta Pictures/Eclips),
- enlaces externos abiertos en el navegador.

Como carga la página web, cada mejora que se publica en la web aparece sola en la app.

## Abrir en Android Studio
File > Open > elegir esta carpeta `android`. Android Studio descarga lo necesario.
Run ▶ para instalar en un teléfono conectado.

## APK automático
Cada cambio en `android/` compila el APK en GitHub Actions y lo publica en
Releases (etiqueta `apk`):
https://github.com/SpiceClub77/probador-aros/releases/download/apk/ProbadorEclips.apk

`eclips-debug.keystore` (clave "android") firma todas las versiones igual,
para que se puedan instalar encima. No es una clave de Play Store.
