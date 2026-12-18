# 03 — Arquitectura general

## Componentes y comunicaciones

FastAPI actúa como punto común de acceso a los datos del anuario. Los clientes intercambian JSON y, para multimedia, peticiones multipart y respuestas de contenido binario. El backend usa PostgreSQL, BaseX y almacenamiento de archivos; PotterDB se consume desde el servicio de importación.

```mermaid
flowchart TD
  J[JavaFX] <-->|HTTP JSON y archivos| API[FastAPI]
  A[Android] <-->|HTTP JSON y multipart| API
  U[Unity] -->|HTTP consulta de ficha| API
  API -->|HTTP JSON paginado| P[PotterDB]
  API <-->|SQL psycopg| PG[(PostgreSQL)]
  API <-->|REST XQuery XSD| BX[(BaseX)]
  API <-->|Lectura y escritura| F[(Archivos multimedia y lotes)]
```

La cartografía de los clientes puede consumir servicios externos de mapas; una imagen de catálogo puede conservar una URL externa. Estas dependencias no suponen conexión directa del cliente a las bases de datos del anuario.

## Capas del backend

Routers y esquemas validan la interfaz HTTP; servicios coordinan el dominio; repositorios encapsulan el acceso a datos; los módulos `importacion`, `medios` y `xml` procesan formatos. Las aplicaciones pueden ejecutarse por separado si la red y los servicios necesarios están disponibles.

## Despliegue

Compose contiene `api`, `migraciones`, `postgres` y `basex`. La API publica el puerto configurable (8000 por defecto); los puertos publicados de PostgreSQL y BaseX están restringidos a la interfaz local. Los clientes deben utilizar la dirección alcanzable de la API. Véase la guía de instalación.

**Evidencias del repositorio:** [api/app/main.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/main.py) · [api/docker-compose.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docker-compose.yml) · [desktop-javafx/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/README.md) · [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [unity/La cripta de los secretos/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md).

---
[Inicio](Home) · [Anterior](02-Equipo-y-organizacion) · [Siguiente](04-Tecnologias-utilizadas)
