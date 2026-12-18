# 06 — Aplicación Android

## Aplicación nativa

Paquete `com.dm2.anuariomagico`. Kotlin, actividades y layouts XML, RecyclerView y adaptaciones para orientación horizontal y pantallas anchas. No se atribuye una arquitectura MVVM ni una base Room: los archivos revisados muestran actividades, modelos, adaptadores, utilidades y cliente HTTP.

| Pantalla o clase | Función |
|---|---|
| `MainActivity` | Inicio y navegación |
| `ConexionActivity`, `Ajustes` | URL base y estado de salud; SharedPreferences |
| `AlumnadoActivity`, `AlumnoAdapter` | Listado, búsqueda, filtros, paginación |
| `FichaActivity` | Datos del personaje |
| `MultimediaActivity` | Galería, vídeos, lugares |
| `AgregarActivity` | Cámara/galería, grabación/selección y GPS |
| `ReproductorActivity` | Reproducción desde caché del archivo remoto |
| `ApiClient` | HttpURLConnection, JSON, subida multipart, errores |

La foto de perfil y las imágenes adicionales se envían a rutas separadas. Vídeo: grabadora del sistema con límite de 60 s; validación documentada de 0,5–60 s, 50 MiB y MP4/WebM. GPS: `LocationManager`, permisos, nombre y coordenadas; mapa OpenStreetMap/Leaflet en WebView y edición manual alternativa. No se acredita un temporizador propio de grabación mediante la documentación inspeccionada. La API fija la procedencia y fecha de GPS.

Los datos compartidos se consultan por HTTP; las preferencias y cachés son locales. No se acredita una base de datos local operativa ni sincronización offline persistente. El servidor no atiende `Range` según README Android, por lo que la app descarga el vídeo antes de reproducirlo.

## Compilación y uso

JDK 21, SDK plataforma 37; Android 11 (API 30) o superior. Configurar `local.properties` con ruta del SDK, compilar con `./gradlew assembleDebug` (Linux) o `./gradlew.bat assembleDebug` desde PowerShell. Instalar `app/build/outputs/apk/debug/app-debug.apk` con `adb install -r`. Para el APK publicado véase Distribución. Configurar Conexión con el servidor autorizado; emulador Android Studio: `http://10.0.2.2:8000` si el backend se ejecuta en el anfitrión.

**Evidencias del repositorio:** [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [android/app/build.gradle.kts](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/build.gradle.kts) · [android/app/src/main/java/com/dm2/anuariomagico/ApiClient.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/main/java/com/dm2/anuariomagico/ApiClient.kt) · [android/app/src/main/java/com/dm2/anuariomagico/AgregarActivity.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/main/java/com/dm2/anuariomagico/AgregarActivity.kt) · [android/app/src/main/java/com/dm2/anuariomagico/Ajustes.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/main/java/com/dm2/anuariomagico/Ajustes.kt).

---
[Inicio](Home) · [Anterior](05-Aplicacion-de-escritorio-JavaFX) · [Siguiente](07-Backend-FastAPI)
