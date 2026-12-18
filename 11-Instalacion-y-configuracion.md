# 11 — Instalación y configuración

## 1. Obtener la revisión del código

La etiqueta de entrega no corresponde a las fuentes integradas. Utilizar la revisión documentada en un clon de trabajo separado:

```bash
git clone https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado.git
cd Reto3_El_Legado_Escamado
git switch --detach 6543784c22ba80581d5c1cd25cd408e7b9855278
```

## 2. Backend con Docker Compose

Requisitos: Docker y Compose; conectividad para descargar imágenes. Desde `api/`, copiar `.env.example` a `.env` y editarlo en privado. Definir credenciales propias y una clave HMAC robusta. No publicar el archivo ni reutilizar claves de ejemplo en despliegues externos.

Linux Bash:
```bash
cd api
cp .env.example .env
# editar .env antes de iniciar
docker compose up -d
docker compose ps
curl -i http://127.0.0.1:8000/api/v1/health
```

Windows PowerShell (desde raíz):
```powershell
Set-Location api
Copy-Item .env.example .env
# editar .env antes de iniciar
docker compose up -d
docker compose ps
curl.exe -i http://127.0.0.1:8000/api/v1/health
```

Compose organiza API, migraciones y motores. Swagger en `http://127.0.0.1:8000/docs`. Si health está degradado, revisar `docker compose logs` y estado de los servicios. No borrar volúmenes como método de diagnóstico.

### Variables relevantes

| Grupo | Nombres |
|---|---|
| Servicio | `ENTORNO`, `API_HOST`, `API_PUERTO`, `URL_PUBLICA` |
| PostgreSQL | `POSTGRES_HOST`, `POSTGRES_PUERTO`, `POSTGRES_BD`, `POSTGRES_USUARIO`, `POSTGRES_CONTRASENA` |
| BaseX | `BASEX_URL`, `BASEX_USUARIO`, `BASEX_CONTRASENA`, `BASEX_BD`, `BASEX_TIMEOUT`, `BASEX_REINTENTOS` |
| PotterDB | `POTTERDB_URL`, `POTTERDB_TIMEOUT`, `POTTERDB_REINTENTOS` |
| Archivos | `DIRECTORIO_ALMACENAMIENTO`, `MAXIMO_SUBIDA_BYTES`, `MAXIMO_SUBIDA_VIDEO_BYTES`, `CLAVE_HMAC` |
| Logs | `NIVEL_LOG`, `LOG_ARCHIVO`, `LOG_TAMANO_MAXIMO_BYTES`, `LOG_COPIAS` |

### Alternativa local

Con Python 3.12 y PostgreSQL/BaseX configurados y accesibles, desde `api/`:
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m app.db.migrador
python -m app.servidor
```
En PowerShell, usar `.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt`, y el mismo ejecutable con `-m app.db.migrador` y `-m app.servidor`. Configurar primero `.env` para el entorno local.

## 3. JavaFX

JDK/JVM 21 x86-64, Maven 3.9+ para fuentes, sesión gráfica y bibliotecas de audio/vídeo. Desde `desktop-javafx/`:
```bash
mvn test
mvn javafx:run
mvn package -Pmultiplataforma -DskipTests
java -jar target/desktop-javafx-1.0.0-all-multiplataforma.jar
```
Para el JAR publicado: `java -jar El_Legado_Escamado.jar`. Configurar URL desde el menú Configuración y comprobar health. El nombre del archivo de distribución es distinto al nombre de salida de Maven.

## 4. Android

JDK 21, SDK 37, dispositivo API 30+. En `android/`, configurar SDK y ejecutar `./gradlew assembleDebug` (Bash) o `./gradlew.bat assembleDebug` (PowerShell). Instalar con `adb install -r app/build/outputs/apk/debug/app-debug.apk` o instalar el APK publicado desde el dispositivo. Para emulador local usar 10.0.2.2; en móvil físico usar dirección alcanzable y autorizada del servidor, no localhost.

## 5. Unity

Descomprimir el ZIP de la plataforma, mantener todos sus archivos juntos y abrir el ejecutable incluido. No se dispone de listado interno para dar un nombre exacto de ejecutable. Para fuentes usar Unity 6000.3.24f1 y sus módulos de compilación. Configurar `urlBaseApi` en `UIMenuLibro` si se construye un nuevo paquete.

## 6. Orden de arranque y diagnóstico

1. Motores y migraciones mediante Compose.
2. FastAPI; confirmar health y OpenAPI.
3. Importación autorizada si se necesita poblar un entorno nuevo; no repetirla automáticamente.
4. JavaFX, Android y Unity; usar la misma API alcanzable.
5. Consultar una ficha conocida y comprobar el UUID en los clientes. Si la red falla, verificar host/puerto y configuración; si falla un almacén, revisar health; si el vídeo no reproduce, comprobar soporte multimedia de la plataforma.

No se ha repetido una instalación de cero para esta revisión documental.

**Evidencias del repositorio:** [api/.env.example](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/.env.example) · [api/docker-compose.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docker-compose.yml) · [api/docs/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md) · [desktop-javafx/docs/manuales/instalacion.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/manuales/instalacion.md) · [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [unity/La cripta de los secretos/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md).

---
[Inicio](Home) · [Anterior](10-Unity-La-Cripta-de-los-Secretos) · [Siguiente](12-Manual-de-usuario)
