# 05 — Aplicación de escritorio JavaFX

## Arquitectura MVC y estructura

Raíz Java `es.legadoescamado.anuario`: `AnuarioApp` y `Launcher` inicializan la aplicación; `ui` organiza controladores, navegación y accesibilidad; `characters` contiene modelos y repositorios; `api` encapsula HTTP; `config` guarda configuración y textos; `reports` prepara y genera informes. La interfaz utiliza FXML y CSS bajo `src/main/resources`.

| Funcionalidad | Componentes |
|---|---|
| Listado, búsqueda, filtros y CRUD | `StudentsController`, `StudentForm`, `HttpCharacterRepository` |
| Detalle y complementos | `StudentDetailController`, `StudentMagicController`, `MagicRepository` |
| Foto, galería, vídeo | `StudentMediaController`, `MediaRepository`, `ProfilePhotoCache` |
| GPS y mapa | `StudentLocationController`, `LocationRepository`, `LocationMap` |
| Informes | `ReportsController`, `JasperReportsService`, `ReportPreparation` |
| Sincronización | `SyncView`, `Transfers` |
| Accesibilidad | `AccessibilitySupport`, `ResponsiveLayout`, `KeyboardNavigation`, `KeyTips` |
| Configuración e idiomas | `ApiConfiguration`, `Texts`, `LanguagePreference` |
| Registro | `AppLog`, `HttpLog` |

La búsqueda de escritorio se realiza por nombre (la matriz DEIN excluye búsqueda por alias y filtro Sin casa por acuerdo local). El backend sí ofrece alias como parámetro independiente. La gestión remota usa HTTP y JSON; no se confunde el repositorio de demostración incluido en las fuentes con la persistencia compartida.

## Informes y CSV

Dos plantillas JRXML: ficha individual A4 vertical con nueve campos y foto opcional; listado A4 horizontal con nombre, casa, rol, especie y descripción, para todas las coincidencias de los filtros. JasperReports recibe datos preparados desde la API y PDFBox permite la vista previa. El CSV completo es independiente del filtro del listado; se descarga desde la API.

## Interfaz, conexión y empaquetado

Castellano, euskara e inglés con cambio durante la sesión y arranque en castellano según el manual vigente. F1 abre ayuda de teclado, Alt muestra KeyTips y F11 alterna pantalla completa. La URL se puede cambiar y probar desde Configuración. El registro local rota cinco archivos de 5 MiB. El perfil Maven `multiplataforma` incluye nativos de Windows/Linux x86-64, sin JVM; la misma distribución en ambos sistemas está pendiente de acreditación.

## Manuales

- [Instalación](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/instalacion.pdf)
- [Usuario](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/usuario.pdf)
- [Técnico](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/tecnico.pdf)
- [Atlas UML](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/uml.pdf)
- [Trazabilidad](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/pdf/trazabilidad.pdf)

**Evidencias del repositorio:** [desktop-javafx/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/README.md) · [desktop-javafx/pom.xml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/pom.xml) · [desktop-javafx/docs/TRAZABILIDAD.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/docs/TRAZABILIDAD.md) · [desktop-javafx/src/main/resources/reports/ficha_individual.jrxml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/src/main/resources/reports/ficha_individual.jrxml) · [desktop-javafx/src/main/resources/reports/listado_personajes.jrxml](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/src/main/resources/reports/listado_personajes.jrxml) · [desktop-javafx/src/main/java/es/legadoescamado/anuario/characters/HttpCharacterRepository.java](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/src/main/java/es/legadoescamado/anuario/characters/HttpCharacterRepository.java) · [desktop-javafx/src/main/java/es/legadoescamado/anuario/api/ApiClient.java](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/src/main/java/es/legadoescamado/anuario/api/ApiClient.java).

---
[Inicio](Home) · [Anterior](04-Tecnologias-utilizadas) · [Siguiente](06-Aplicacion-Android)
