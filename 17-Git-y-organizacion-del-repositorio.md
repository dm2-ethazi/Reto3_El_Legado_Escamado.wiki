# 17 — Git y organización del repositorio

## Estructura integrada

```text
.github/workflows/   CI backend
api/                FastAPI, migraciones, XSD, pruebas y documentación
android/            Aplicación móvil Gradle
desktop-javafx/     Aplicación Maven y documentación DEIN
unity/              Proyecto Unity
docs/               Documentación común (CI)
scripts/            Automatización y hooks
```

Inventario de `main`: 1.016 entradas en el árbol recursivo, no necesariamente 1.016 archivos. Ramas `main` y `develop` aparecen protegidas; no se han auditado las reglas exactas de aprobación. Se localizaron 29 PR (#30–58), todas cerradas; #46 y #54 cerradas sin merge, las demás con fecha de merge. La fusión de ramas no implica prueba de integración funcional.

| Rama principal | SHA observado | PR de integración |
|---|---|---|
| main | `6543784c22ba` | [#58](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/58) |
| develop | `fb87598d6cf3` | [#58](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/58) |
| api | `5c191837eb30` | [#53](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/53) |
| android | `d3bb4eeb36d3` | [#56](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/56) |
| feature/javafx | `fa00d077ea5a` | [#57](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/57) |
| feature/unity_terminado | `14d0e23579c1` | [#51](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pull/51) |

## Ramas existentes

- `android`
- `api`
- `develop`
- `feature/basex-xsd-api`
- `feature/ci-backend`
- `feature/contrato-importacion-multimedia-api`
- `feature/crud-personajes-api`
- `feature/estados-y-reintento-android`
- `feature/estructura-android`
- `feature/estructura-api`
- `feature/importacion-potterdb-api`
- `feature/javafx`
- `feature/listado-paginado-y-ficha-android`
- `feature/magia-crud-api`
- `feature/medios-gps-recuperacion-api`
- `feature/multimedia-api`
- `feature/navegacion-cliente-http-android`
- `feature/postgresql-casas-gps-api`
- `feature/repositorios-modelos-api`
- `feature/unity_libros_api`
- `feature/unity_mejoras_varias`
- `feature/unity_menu_inicio`
- `feature/unity_menus`
- `feature/unity_prefab_libros`
- `feature/unity_salas_recorrido`
- `feature/unity_terminado`
- `feature/unity3d-input_System`
- `fix/acceso-externo-api`
- `fix/ci-solo-api`
- `main`
- `test/api-contrato-http`

## Calidad y flujo de trabajo

Se observan ramas feature/fix/test, integración mediante PR y Conventional Commits (mensajes como `feat(api): ...`). El workflow `CI Backend` se dispara por PR que modifican rutas relevantes de API/CI y manualmente; realiza Ruff, pytest y arranque, con 80 % mínimo de cobertura y fallo ante pruebas omitidas. No constituye una compilación automatizada de todos los clientes ni un despliegue continuo verificado.

[Pull requests](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/pulls?q=is%3Apr) · [Issues](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/issues) · [Actions](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/actions) · [Ramas](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/branches) · [Comparación v1.0.0–main](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/compare/v1.0.0...main).

El inventario no demuestra que todos los commits de cada rama auxiliar estén incorporados; se han identificado las PR de integración y el árbol final, sin reconstruir el diff completo de las 31 ramas.

**Evidencias del repositorio:** [README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/README.md) · [.github/workflows/ci-backend.yml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/.github/workflows/ci-backend.yml) · [docs/ci-backend.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/docs/ci-backend.md).

---
[Inicio](Home) · [Anterior](16-Seguridad-y-gestion-de-errores) · [Siguiente](18-Distribucion-y-Releases)
