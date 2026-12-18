# 15 — Pruebas y validación

## Evidencia automatizada del backend

La ejecución [CI Backend 50381866688](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/actions/runs/50381866688), correspondiente a `develop` en `fb87598d6cf379dc72a9c317500ec021179de368`, concluyó con éxito en los tres trabajos: Ruff, pytest y Arranque FastAPI. Se comprobaron migraciones, arranque y ausencia de pruebas pytest omitidas. El workflow exige cobertura mínima del 80 %. No se extrae de este estado el número exacto de pruebas o el porcentaje obtenido. La CI no compila ni valida los tres clientes.

El README API documenta comprobaciones históricas de 02/12 (146 pruebas), 03/12 importación (238) y multimedia (272); son resultados de aquellas revisiones, no recuentos de la release final. `docs/ci-backend.md` registra 130 pruebas y 88,71 % el 01/12.

## Ejecutar en entorno de ensayo

Desde `api/` con dependencias instaladas:
```bash
python -m ruff check .
python -m ruff format --check .
python -m pytest -m "not integracion"
# con bases de prueba disponibles:
python -m pytest --cov=app --cov-report=term-missing --cov-fail-under=80
```

Las suites de `api/tests/unit`, `contract` e `integracion` cubren modelos, formatos, media, GPS, errores, persistencia, recuperación y rutas HTTP. La existencia de una prueba no demuestra por sí sola su resultado.

## Clientes

| Módulo | Pruebas existentes o documentadas | Pendientes de acreditación |
|---|---|---|
| JavaFX | JUnit: repositorios HTTP, datos, informes PDF, accesibilidad y validación multimedia; matriz DEIN | Repetir pruebas de interfaz y mismo Fat JAR Windows/Linux; evidencias bajo target no publicadas |
| Android | ExampleUnitTest y ExampleInstrumentedTest; documentación de flujos | Ejecutar pruebas de dispositivo, permisos, vídeo límite, GPS real, rotación y red; no acreditar cobertura por pruebas de ejemplo |
| Unity | README y código de escenas | Ejecutar builds y recorrido completo, ocho personajes, retorno y errores HTTP |

Comandos: `mvn test` desde JavaFX; `./gradlew testDebugUnitTest` y `./gradlew connectedDebugAndroidTest` desde Android (tareas estándar a verificar con Gradle y dispositivo conectado). No se han ejecutado estos comandos durante la revisión.

## Criterios de demostración

Comprobar salud, consulta/filtros, CRUD, XML persistente tras reinicio, recuperación sin sobrescritura, vídeo de 60 s y rechazo superior, foto y GPS entre clientes, PDFs, CSV y paquetes en plataformas objetivo. Registrar fecha, revisión, pasos y resultado sin ocultar fallos.

**Evidencias del repositorio:** [.github/workflows/ci-backend.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/.github/workflows/ci-backend.yml) · [docs/ci-backend.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/docs/ci-backend.md) · [api/docs/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md) · [desktop-javafx/docs/TRAZABILIDAD.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) · [android/app/src/test/java/com/dm2/anuariomagico/ExampleUnitTest.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/test/java/com/dm2/anuariomagico/ExampleUnitTest.kt) · [android/app/src/androidTest/java/com/dm2/anuariomagico/ExampleInstrumentedTest.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/androidTest/java/com/dm2/anuariomagico/ExampleInstrumentedTest.kt).

---
[Inicio](Home) · [Anterior](14-Integracion-entre-modulos) · [Siguiente](16-Seguridad-y-gestion-de-errores)
