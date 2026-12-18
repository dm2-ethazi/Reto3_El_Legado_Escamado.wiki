# 10 — Unity: La Cripta de los Secretos

## Experiencia de juego

La Cripta de los Secretos es un juego en primera persona con estética PS1 y filtro CRT. El jugador explora el castillo, recoge 20 grageas, habla con Hagrid y Dumbledore, aprende un hechizo y abre una puerta; también puede usar Lumos. Los libros consultan información del anuario mediante la API común.

| Acción | Teclado/ratón | Mando Xbox |
|---|---|---|
| Movimiento | WASD | Stick izquierdo |
| Mirar | Ratón | Stick derecho |
| Saltar | Espacio | A |
| Interactuar | F | X |
| Hechizo | K | RT |
| Lumos | L | Y |
| Pausa | Esc | Start |

## Escenas y scripts

- `Inicio.unity`: menú principal, opciones y salida.
- `Castillo.unity`: escenario de juego.
- `PlayerMovement`, `Player_input`: movimiento, cámara e Input System.
- `SistemaDialogo`, `SistemaDialogoSecundario`, `ScoreManager`, `gragea`: progresión y recogida.
- `LanzadorHechizo`, `ProyectilHechizo`, `HechizoLumos`, `TeletransportePuerta`: hechizo, luz y transición.
- `LibroInteractivo`, `UIMenuLibro`, `PersonajeAPI`: interacción, consulta HTTP y DTO.
- `MenuPrincipal`, `MenuPausa`, `MenuOpciones`: navegación; preferencias mediante PlayerPrefs.

`UIMenuLibro` utiliza `UnityWebRequest`, concatena el ID a `urlBaseApi` y muestra los datos o el error. La dirección se configura en el componente de la escena. El recuento contractual de ocho personajes diferenciados y la ejecución sin fallos bloqueantes necesitan verificación de escena y build; no se deducen del número de scripts.

## Compilación y distribución

Abrir el proyecto con Unity 6000.3.24f1 (versión del README), instalar módulos de build Windows y Linux, restaurar paquetes, seleccionar las escenas Inicio y Castillo y generar el ejecutable en la plataforma correspondiente. Para jugar a los ZIP publicados véase Distribución. No se ha verificado el contenido interno de los ZIP ni la disponibilidad del servidor configurado en ellos.

**Evidencias del repositorio:** [unity/La cripta de los secretos/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md) · [unity/La cripta de los secretos/Assets/Scripts/UIMenuLibro.cs](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/Assets/Scripts/UIMenuLibro.cs) · [unity/La cripta de los secretos/Assets/Scripts/LibroInteractivo.cs](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/Assets/Scripts/LibroInteractivo.cs) · [unity/La cripta de los secretos/Assets/Scripts/PersonajeAPI.cs](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/Assets/Scripts/PersonajeAPI.cs) · [unity/La cripta de los secretos/Packages/manifest.json](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/Packages/manifest.json) · [unity/La cripta de los secretos/ProjectSettings/ProjectVersion.txt](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/ProjectSettings/ProjectVersion.txt).

---
[Inicio](Home) · [Anterior](09-Importacion-exportacion-y-sincronizacion) · [Siguiente](11-Instalacion-y-configuracion)
