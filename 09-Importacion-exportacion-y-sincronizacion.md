# 09 — Importación, exportación y sincronización

## Recorrido implementado del lote

`ServicioImportacion._ejecutar` descarga páginas PotterDB, normaliza y asigna identificadores, escribe rechazos y CSV técnico, relee y comprueba el CSV, escribe CSV público del lote, construye XML a partir de registros releídos, guarda en BaseX, serializa el binario y confirma finalmente PostgreSQL.

```mermaid
flowchart TD
  P[PotterDB JSON paginado] --> N[Normalizar y asignar UUID]
  N --> R[Rechazos CSV]
  N --> C[CSV tecnico]
  C --> L[Relectura y comprobacion]
  L --> S[CSV publico del lote]
  L --> X[Construir XML y guardar BaseX]
  X --> B[Binario versionado HMAC]
  B --> DB[Confirmar lote PostgreSQL]
  DB --> E[Exportacion CSV actual por API]
```

El CSV público del lote es una diferencia relevante: la propuesta v2.1 preveía conservar exclusivamente el CSV técnico y generar el simplificado bajo demanda. El código también genera un CSV público durante la importación. La exportación operativa por HTTP sigue siendo una operación diferente.

## Normalización y duplicados

La documentación de importación explica el tratamiento de nulos, nombres, casas, alias, roles, origen UUID, campos provisionales y registros rechazados. El catálogo no pretende incluir todas las fichas de PotterDB. La identidad estable y las operaciones de upsert evitan duplicar registros al reimportar. El código incorpora secuencia del lote, huellas y registro de fases; la política exhaustiva de precedencia, bajas y recuperación selectiva requiere validación específica.

## Binario y fallos

El binario `lote.anubin` utiliza serialización MessagePack propia, firma HMAC-SHA256 y comprobación de integridad; no equivale a un backup de fotos, vídeos, GPS e historia. Los módulos `recuperacion.py` y `recuperar.py` ofrecen lógica y CLI de recuperación. `CLAVE_HMAC` debe suministrarse de forma privada. La recuperación de lotes antiguos no debe sobrescribir cambios locales posteriores; la matriz DEIN registra recuperación parcial y dependencia del backend.

```mermaid
flowchart TD
  O[Registrar operacion] --> B[BASEX]
  B --> M[BINARIO]
  M --> P[POSTGRESQL]
  P --> C[Confirmacion]
  B -. fallo .-> F[Registrar fallo y fase]
  M -. fallo .-> F
  P -. fallo .-> F
  F --> R[Recuperacion controlada]
```

No se afirma que cualquier fallo revierta automáticamente BaseX. La recuperación y las pruebas de interrupción deben hacerse en datos aislados. El README registra una reimportación de 200 registros sin duplicados el 03/12/2026 en una base de ensayo, no una repetición sobre la versión final.

**Evidencias del repositorio:** [api/app/services/importacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/services/importacion.py) · [api/docs/importacion.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/importacion.md) · [api/app/importacion/potterdb.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/potterdb.py) · [api/app/importacion/normalizacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/normalizacion.py) · [api/app/importacion/binario.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/binario.py) · [api/app/importacion/recuperacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/recuperacion.py) · [api/app/importacion/recuperar.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/recuperar.py) · [api/app/routers/exportaciones.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/exportaciones.py) · [api/tests/integracion/test_recuperacion_almacenes.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/tests/integracion/test_recuperacion_almacenes.py).

---
[Inicio](Home) · [Anterior](08-Bases-de-datos-y-persistencia) · [Siguiente](10-Unity-La-Cripta-de-los-Secretos)
