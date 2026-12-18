# 16 — Seguridad y gestión de errores

## Validación y secretos

Pydantic y modelos de dominio comprueban los datos antes de persistirlos; PostgreSQL incorpora restricciones, BaseX valida con XSD. La configuración de backend usa `SecretStr` para credenciales y clave HMAC; los valores deben suministrarse desde variables o `.env` privado. En CI se generan credenciales temporales y se enmascaran. No se reproducen valores de credenciales de desarrollo ni URLs de túneles del equipo en esta Wiki.

Los adaptadores documentan SQL parametrizado y variables externas XQuery. Los medios se validan por firma real, límites de tamaño y duración, y se almacenan bajo rutas gestionadas por la API. Las huellas de archivos y la firma HMAC tienen finalidades distintas: integridad y autenticidad del lote.

## Concurrencia y fallos

Los ETag/If-Match permiten control optimista para operaciones soportadas. El middleware de request-id y los manejadores de excepciones ofrecen contexto de diagnóstico y mensajes HTTP homogéneos. El cliente debe distinguir 409, errores de validación, degradación de los almacenes y pérdida de conexión. El registro de fases de importación ayuda a diagnosticar operaciones parciales.

## Logs y exposición

El backend incorpora logs a archivo con rotación (PR #52); JavaFX dispone de AppLog y HttpLog. La configuración expone variables de nivel, ruta, tamaño y copias. Android permite HTTP claro para red local: no constituye cifrado. No se acredita autenticación, autorización por roles ni endurecimiento de un despliegue público; el ETag no protege el acceso. Mantener el servicio en una red autorizada y usar HTTPS cuando corresponda. No exponer bases de datos ni datos GPS/fotos de personas reales en demostraciones públicas.

**Evidencias del repositorio:** [api/app/core/config.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/config.py) · [api/app/core/etag.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/etag.py) · [api/app/core/exceptions.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/exceptions.py) · [api/app/core/handlers.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/handlers.py) · [api/app/core/logging.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/logging.py) · [api/app/middleware/request_id.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/middleware/request_id.py) · [api/docs/multimedia.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/multimedia.md) · [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [desktop-javafx/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/README.md).

---
[Inicio](Home) · [Anterior](15-Pruebas-y-validacion) · [Siguiente](17-Git-y-organizacion-del-repositorio)
