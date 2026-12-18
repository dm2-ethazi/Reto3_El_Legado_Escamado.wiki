# 19 — Cumplimiento del reto y trazabilidad

## Método de trazabilidad

P = Pliego Reto 03 (Conjunto), 9 páginas, cláusulas 1–6 y anexos I–V. V = propuesta técnica v2.1, 36 páginas, 26/11/2026. La propuesta indica prioridad del contrato CT-ANUARIO-R3-2026 y sus anexos A–I; ese documento contractual adicional no ha sido aportado íntegramente para esta revisión. Las decisiones locales no anulan automáticamente un requisito del pliego.

Estado «Implementado y verificado» exige una prueba documentada o CI observable; si es histórica, solo acredita la revisión y escenario indicados. «Pendiente de validación» significa código o documentación técnica identificados, sin nueva ejecución acreditada de la entrega. «Parcialmente» señala un límite concreto, no un porcentaje. La matriz DEIN enlaza evidencias locales que no están disponibles en el árbol publicado.

| Requisito | Módulo responsable | Implementación | Evidencia | Estado |
|---|---|---|---|---|
| §4.1 funcionamiento | Todos | Instalación y clientes | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md) | Implementado, pendiente de validación |
| §4.2 arquitectura | Todos | Tres clientes y backend desacoplado | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/main.py) | Implementado, pendiente de validación |
| §4.3 API CRUD y filtros | PYTH/ADAT | Routers, esquemas, servicios | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/routers/personajes.py) | Implementado y verificado |
| §4.4 API externa | ADAT/PYTH | PotterDB paginado | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md) | Implementado y verificado |
| §4.5 JSON y CSV | ADAT/PYTH | CSV técnico, relectura, exportación | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/services/importacion.py) | Implementado y verificado |
| §4.5 XML nativo | ADAT | BaseX, XQuery, XSD | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/basex.md) | Implementado, pendiente de validación |
| §4.5 binario | ADAT/PYTH | MessagePack, HMAC, recuperación | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/binario.py) | Implementado, pendiente de validación |
| §4.6 objeto-relacional GPS | ADAT | tipo compuesto, validación y repositorio | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/postgresql.md) | Implementado, pendiente de validación |
| §4.7 imágenes y vídeo | Backend, clientes | Multipart, metadatos y bytes, máximo 60 s | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/multimedia.md) | Implementado, pendiente de validación |
| §4.8 CRUD JavaFX y PDF | DEIN | MVC, repositorios, JasperReports | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) | Implementado, pendiente de validación |
| §4.8 Fat JAR Windows/Linux | DEIN | Perfil multiplataforma | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/pom.xml) | Implementado, pendiente de validación |
| §4.8 accesibilidad | DEIN | Foco, teclado, contraste, escalado | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) | Implementado, pendiente de validación |
| §4.8.1 Unity | UNITY | Escenas, Input System y libros API | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md) | Implementado, pendiente de validación |
| §4.8.2 móvil | PROM/PMDM | Consulta, foto, vídeo, GPS; temporizador propio no acreditado | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) | Implementado parcialmente |
| §3 propagación entre clientes | Todos | API y UUID; prueba física común pendiente | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) | Implementado, pendiente de validación |
| §4.9 logs | PYTH/DEIN | Registro y rotación | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/core/logging.py) | Implementado, pendiente de validación |
| §4.10 Git y CI | Equipo | PR, Ruff, pytest y arranque | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/docs/ci-backend.md) | Implementado y verificado |
| §4.11 documentación | Equipo | Manuales y UML DEIN, README otros módulos | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/uml/README.md) | Implementado parcialmente |
| V §7.4 recuperación selectiva | Backend | Módulos de recuperación y coordinación; cierre pendiente | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/importacion/recuperacion.py) | Implementado parcialmente |
| V §8.1 alias / Sin casa en DEIN | DEIN | Excluido de interfaz según matriz local | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) | Fuera del alcance acordado |
| V §9 cartografía | Android/DEIN | Mapa depende de proveedor externo | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) | Dependencia externa |
| §4.8 explicación pública | Equipo/DEIN | Defensa y demostración por realizar o acreditar | [Fuente](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) | Pendiente |

La CI observable en [run 50381866688](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/actions/runs/50381866688) acredita el backend de la revisión de `develop` indicada en Pruebas; las verificaciones históricas de CRUD e importación se detallan en el README API. La evaluación definitiva exige revisar la ejecución final y los anexos del contrato; esta matriz no certifica aceptación global.

**Anexos por módulo:** I ADAT (RA1/2/4/5/6); II DEIN (RA1/2/4/5/6/7); III Unity (RA2/3/4/5/6); IV PYTH (RA1/2/3); V PROM (RA1/2/3). Consultar el pliego para indicadores específicos. Para los 43 requisitos R01–R43 del escritorio, reutilizar la matriz DEIN completa.

**Evidencias del repositorio:** [desktop-javafx/docs/TRAZABILIDAD.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) · [desktop-javafx/docs/pdf/trazabilidad.pdf](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/trazabilidad.pdf) · [api/docs/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md).

---
[Inicio](Home) · [Anterior](18-Distribucion-y-Releases) · [Siguiente](20-Incidencias-conocidas-y-mejoras-futuras)
