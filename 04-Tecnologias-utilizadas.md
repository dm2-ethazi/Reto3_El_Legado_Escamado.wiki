# 04 — Tecnologías utilizadas

## Inventario comprobado en archivos de configuración

| Tecnología | Versión o configuración observada | Uso |
|---|---|---|
| Python | 3.12 en CI | Backend |
| FastAPI / Uvicorn | 0.165.0 / 0.55.0 | API ASGI |
| Pydantic / settings | 2.14.4 / 2.16.3 | Validación y configuración |
| psycopg / HTTPX | 3.3.9 / 0.29.0 | PostgreSQL y HTTP externo |
| PostgreSQL / BaseX | 16-alpine / 13.0 | Persistencia |
| Java / JavaFX | 21 / 21.0.10 | Escritorio MVC |
| Jackson | 2.21.7 | JSON Java |
| JasperReports / PDFBox | 7.0.6 / 3.0.7 | PDF y previsualización |
| Maven / JUnit | Maven 3.9+ recomendado / JUnit 5.12.1 | Build y pruebas Java |
| Kotlin y Android Gradle Plugin | AGP 9.4.1; minSdk 30, compile/target 37 | Android nativo |
| AndroidX / Material | RecyclerView 1.4.0, Material 1.14.0 | Interfaz móvil |
| Unity / C# | 6000.3.24f1 (README) | Cliente 3D |
| URP / Input System | 17.3.0 / 1.20.0 (README) | Renderizado e interacción |
| Docker Compose / GitHub Actions | Definidos en repositorio | Servicios y CI |
| MessagePack / HMAC-SHA256 | Codificador propio en `msgpack_lote.py` | Lotes binarios autenticados |

Las versiones son declaraciones de los archivos fuente, no una inspección de los binarios descargables.

**Evidencias del repositorio:** [api/requirements.txt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/requirements.txt) · [api/docker-compose.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docker-compose.yml) · [desktop-javafx/pom.xml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/pom.xml) · [android/app/build.gradle.kts](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/build.gradle.kts) · [android/gradle/libs.versions.toml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/gradle/libs.versions.toml) · [unity/La cripta de los secretos/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md) · [api/app/importacion/msgpack_lote.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/msgpack_lote.py) · [.github/workflows/ci-backend.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/.github/workflows/ci-backend.yml).

---
[Inicio](Home) · [Anterior](03-Arquitectura-general) · [Siguiente](05-Aplicacion-de-escritorio-JavaFX)
