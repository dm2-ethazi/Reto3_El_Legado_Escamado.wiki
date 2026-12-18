# 20 — Incidencias conocidas y mejoras futuras

## Incidencias y límites constatados

| Prioridad | Incidencia | Siguiente comprobación |
|---|---|---|
| Alta | Etiqueta `v1.0.0` apunta a la estructura inicial, no a las fuentes integradas | Acordar una referencia de distribución reproducible con el equipo; no cambiar etiquetas sin autorización |
| Alta | No se acredita una prueba extremo a extremo de foto y GPS entre los tres clientes | Ejecutar prueba de aceptación aislada y conservar evidencia |
| Alta | El mismo Fat JAR no está acreditado en Windows y Linux | Ejecutar el mismo archivo y comprobar multimedia y hashes |
| Alta | Recuperación selectiva y coherencia de motores requieren validación completa | Ensayar interrupciones, reinicio y conservación de modificaciones locales |
| Media | La importación genera también CSV público por lote, a diferencia de V §7.1.1 | Documentar o resolver la divergencia contractual |
| Media | Búsqueda por alias y filtro Sin casa excluidos de JavaFX, pese a la propuesta inicial | Confirmar aceptación del alcance acordado |
| Media | Android usa grabadora del sistema; temporizador propio no acreditado | Demostrar temporizador y límites exigidos por el pliego |
| Media | CI limitada a backend | Añadir validación de builds/pruebas de clientes en futuras revisiones |
| Media | Recuento de ocho personajes y ejecución de Unity no acreditados | Comprobar escena y builds de ambas plataformas |
| Media | Android admite HTTP claro y el README documenta descarga completa de vídeos sin Range | Revisar exposición, HTTPS y reproducción progresiva si procede |
| Media | Evidencias DEIN referenciadas bajo `target/` no accesibles en el árbol | Publicar evidencias saneadas, con revisión y fecha |

## Mejoras futuras

Automatizar trazabilidad entre release, SHA y build; incorporar pruebas de cliente y contratos compartidos; revisar autenticación y autorización si se despliega públicamente; probar restauración coordinada y documentar procedimientos operativos. Las mejoras no son funcionalidades existentes. Revisar además el contrato CT-ANUARIO-R3-2026 y sus anexos si se dispone de ellos.

**Evidencias del repositorio:** [desktop-javafx/docs/TRAZABILIDAD.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) · [api/app/services/importacion.py](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/app/services/importacion.py) · [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [.github/workflows/ci-backend.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/.github/workflows/ci-backend.yml).

---
[Inicio](Home) · [Anterior](19-Cumplimiento-del-reto-y-trazabilidad) · [Siguiente](21-Glosario-tecnico)
