# 08 — Bases de datos y persistencia

## PostgreSQL y BaseX

PostgreSQL 16 conserva fichas, casas, metadatos de medios, lotes y control de operaciones. Las ocho migraciones versionadas evolucionan desde el esquema inicial hasta el contrato de importación y multimedia. El UUID interno relaciona datos, XML y medios; el identificador de origen permite reconocer registros de PotterDB. La casa es una relación con la tabla de casas; el origen puede incluir registros sin casa, aunque DEIN restringe el formulario según acuerdo local.

## Mecanismo objeto-relacional

El atributo `ubicacion_muggle` representa latitud, longitud y nombre del lugar mediante el tipo compuesto `tipo_ubicacion`, con rangos validados. Las operaciones de acceso a subcampos permiten consultar coordenadas sin separar la ubicación en otra entidad. Frente a tres columnas convencionales agrupa la semántica y la actualización, a cambio de sintaxis específica y menor portabilidad; una tabla de ubicaciones independiente facilitaría una relación 1:N.

## BaseX

BaseX 13 conserva complementos XML por UUID: patronus, varitas e historia y metadatos de revisión/operación. El adaptador realiza consultas parametrizadas mediante variables externas y valida XSD antes de escribir. Existen esquemas de complemento y lote. La ficha HTTP combina los almacenes; la baja del complemento no debe confundirse con la baja del personaje.

## Medios y consistencia

Los metadatos de imágenes/vídeos viven en PostgreSQL y los bytes en el sistema de archivos gestionado por el backend. El servicio distingue retrato vigente y galería; usa nombres generados, firma de formato, tamaño, duración y huellas. Los repositorios de operaciones y recuperación permiten seguir fallos parciales. No se promete atomicidad distribuida entre PostgreSQL y BaseX; se necesitan reintentos y verificación de coherencia.

```mermaid
flowchart LR
  C[Casa] -->|1 a N| P[Personaje UUID]
  P -->|0 o 1| G[Ubicacion compuesta]
  P -->|0 o 1 por UUID| X[Complemento XML BaseX]
  P -->|0 a N| M[Metadatos de medios]
  M --> F[Archivo gestionado]
```
Diagrama conceptual: no sustituye al DDL de las migraciones.

**Evidencias del repositorio:** [api/docs/postgresql.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/postgresql.md) · [api/docs/basex.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/basex.md) · [api/migraciones/001_esquema_inicial.sql](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/migraciones/001_esquema_inicial.sql) · [api/migraciones/006_medios_gps_recuperacion.sql](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/migraciones/006_medios_gps_recuperacion.sql) · [api/migraciones/008_contrato_importacion_multimedia.sql](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/migraciones/008_contrato_importacion_multimedia.sql) · [api/xsd/complemento_personaje.xsd](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/xsd/complemento_personaje.xsd) · [api/xsd/lote_importacion.xsd](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/xsd/lote_importacion.xsd) · [api/app/repositories/operaciones.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/repositories/operaciones.py).

---
[Inicio](Home) · [Anterior](07-Backend-FastAPI) · [Siguiente](09-Importacion-exportacion-y-sincronizacion)
