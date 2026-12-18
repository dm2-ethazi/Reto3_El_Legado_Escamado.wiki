# 07 — Backend FastAPI

## Diseño y contrato HTTP

`app/main.py` registra cinco routers con prefijo `/api/v1`. Los esquemas Pydantic, servicios y repositorios separan contrato, reglas y acceso a persistencia. Swagger `/docs`, OpenAPI `/openapi.json` y ReDoc `/redoc` son las referencias del servidor en ejecución.

### Rutas reales (relativas a `/api/v1`)

| Método | Ruta | Entrada / resultado habitual |
|---|---|---|
| GET | `/health` | Estado agregado; 200 o 503 |
| GET | `/personajes` | `nombre`, `casa`, `rol`, `especie`, `alias`, `page=1`, `size=20`; página JSON |
| GET | `/personajes/{id}` | UUID; detalle JSON combinado, ETag |
| POST | `/personajes` | PersonajeAlta; 201, Location, ETag |
| PUT | `/personajes/{id}` | PersonajeActualizacion; reemplazo, 200 |
| PATCH | `/personajes/{id}` | PersonajeParche; campos enviados, 200 |
| DELETE | `/personajes/{id}` | UUID; 204 |
| PUT | `/personajes/{id}/ubicacion` | JSON de ubicación o `null`; detalle, 200 |
| GET | `/personajes/{id}/magia` | ComplementoEsquema, revisión y ETag |
| PUT | `/personajes/{id}/magia` | ComplementoAlta; 201 al crear, 200 al reemplazar |
| PATCH | `/personajes/{id}/magia` | ComplementoParche; 200 |
| DELETE | `/personajes/{id}/magia` | 204, idempotente para documento ausente |
| GET | `/personajes/{id}/multimedia` | Colección de imágenes y vídeos |
| POST | `/personajes/{id}/multimedia/perfil` | Multipart `archivo`; 201, ImagenEsquema |
| POST | `/personajes/{id}/multimedia/imagenes` | Multipart `archivo`; 201 |
| POST | `/personajes/{id}/multimedia/videos` | Multipart `archivo`; 201, VideoEsquema |
| DELETE | `/personajes/{id}/multimedia/perfil` | 204 |
| GET | `/multimedia/{id}` | Metadatos de imagen o vídeo |
| GET | `/multimedia/{id}/contenido` | Bytes, MIME real |
| DELETE | `/multimedia/{id}` | 204 |
| POST | `/importaciones` | Lote PotterDB; 201 y resumen LoteEsquema |
| GET | `/exportaciones/csv` | CSV simplificado de cinco columnas |

`{id}` representa el parámetro UUID `identificador` en el código. Los campos completos de alta, actualización, parche y respuestas se encuentran en los esquemas enlazados. Las rutas `/xml/{id}` y `/medios/{id}` de la propuesta no son el contrato real. El filtro `q` previsto se sustituye por `nombre` y `alias` separados.

### Ejemplo de GPS (solo ficha de ensayo y servidor autorizado)

```json
{"latitud":43.26,"longitud":-2.93,"nombre_lugar":"Lugar de prueba"}
```

La API fija `actualizada_en` y `origen`. El envío de `null` elimina la ubicación. PATCH conserva los campos omitidos; PUT reemplaza. Los ETag permiten detectar escrituras obsoletas mediante If-Match, con 409 para conflicto y 400 para cabecera inválida. El control de versiones no equivale a autenticación.

### Errores

Respuestas con `status`, `error`, `message`, `request_id`; cabecera `X-Request-ID`. Se contemplan 400, 404, 409, 413, 415, 422, 500, 502 y 503 según operación. Un health degradado no equivale a servidor inaccesible. Para probar lectura sin modificar datos:

```bash
curl -fsS 'http://127.0.0.1:8000/api/v1/personajes?page=1&size=20'
```

Las operaciones de escritura e importación requieren una instancia autorizada y datos de prueba.

**Evidencias del repositorio:** [api/app/main.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/main.py) · [api/app/routers/personajes.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/personajes.py) · [api/app/routers/multimedia.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/multimedia.py) · [api/app/routers/importaciones.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/importaciones.py) · [api/app/routers/exportaciones.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/exportaciones.py) · [api/app/routers/health.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/health.py) · [api/app/schemas/personaje.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/schemas/personaje.py) · [api/app/schemas/complemento.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/schemas/complemento.py) · [api/app/schemas/ubicacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/schemas/ubicacion.py) · [api/app/schemas/importacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/schemas/importacion.py) · [api/docs/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md).

---
[Inicio](Home) · [Anterior](06-Aplicacion-Android) · [Siguiente](08-Bases-de-datos-y-persistencia)
