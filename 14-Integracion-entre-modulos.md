# 14 — Integración entre módulos

## Contratos compartidos

| Integración | Implementación localizada | Verificación |
|---|---|---|
| JavaFX ↔ FastAPI | HttpClient/Jackson y repositorios HTTP | Matriz DEIN informa pruebas, varias evidencias locales no disponibles |
| Android ↔ FastAPI | ApiClient, HttpURLConnection, multipart, GPS | README y código de cliente; prueba física extremo a extremo no repetida |
| Unity → FastAPI | UIMenuLibro / UnityWebRequest, DTO PersonajeAPI | Código y README; ejecución final no acreditada aquí |
| FastAPI ↔ PostgreSQL/BaseX | Repositorios, adaptador, esquemas, migraciones | CI de backend satisfactoria en develop y documentación histórica |
| FastAPI ↔ PotterDB | Servicio de importación paginada | Comprobaciones históricas en documentación; no nueva importación |

## Flujo de lectura tras una escritura

```mermaid
sequenceDiagram
  participant A as Android
  participant API as FastAPI
  participant PG as PostgreSQL
  participant F as Archivos
  participant J as JavaFX
  participant U as Unity
  A->>API: POST retrato multipart por UUID
  API->>F: Guardar bytes validados
  API->>PG: Confirmar metadatos
  API-->>A: 201 y metadatos
  J->>API: GET ficha por UUID
  API-->>J: JSON con imagen_url vigente
  U->>API: GET ficha por ID
  API-->>U: JSON del personaje
```

Secuencia de contrato (no ejecución observada). Una lectura nueva debe reflejar el cambio confirmado; no se presupone que una vista abierta se refresque por sí sola ni que Unity represente todas las clases de medio. Los clientes han de tratar fallos HTTP, ausencia de datos y conectividad. El backend controla el vínculo por UUID, el acceso a almacenamiento y las reglas de concurrencia.

## Prueba de aceptación pendiente de reproducir

En un entorno aislado, elegir un personaje común, capturar foto y GPS reales desde Android, verificar respuesta y UUID, consultar desde JavaFX y abrir el libro de Unity correspondiente. Comprobar qué campos realmente se presentan, repetir tras reinicio y documentar capturas, respuestas, versiones y hashes. No utilizar datos privados en la evidencia.

**Evidencias del repositorio:** [desktop-javafx/src/main/java/es/legadoescamado/anuario/characters/HttpCharacterRepository.java](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/src/main/java/es/legadoescamado/anuario/characters/HttpCharacterRepository.java) · [android/app/src/main/java/com/dm2/anuariomagico/ApiClient.kt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/app/src/main/java/com/dm2/anuariomagico/ApiClient.kt) · [unity/La cripta de los secretos/Assets/Scripts/UIMenuLibro.cs](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/Assets/Scripts/UIMenuLibro.cs) · [api/app/routers/personajes.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/personajes.py) · [desktop-javafx/docs/TRAZABILIDAD.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md).

---
[Inicio](Home) · [Anterior](13-Diagramas-UML) · [Siguiente](15-Pruebas-y-validacion)
