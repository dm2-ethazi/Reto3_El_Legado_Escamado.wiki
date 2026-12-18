# 18 — Distribución y Releases

## Release publicada

[Descargas v1.0.0](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/releases/tag/v1.0.0). Metadatos consultados el 18/12/2026:

| Archivo | Bytes | Plataforma declarada |
|---|---:|---|
| [El_Legado_Escamado.jar](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/releases/download/v1.0.0/El_Legado_Escamado.jar) | 44093956 | Windows/Linux x86-64 según distribución DEIN |
| [El_Legado_Escamado_Android.apk](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/releases/download/v1.0.0/El_Legado_Escamado_Android.apk) | 19390610 | Android |
| [LaCriptaDeLosSecretos_Linux_x86_64.zip](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/releases/download/v1.0.0/LaCriptaDeLosSecretos_Linux_x86_64.zip) | 45953993 | Linux x86-64 |
| [LaCriptaDeLosSecretos_Windows_x86_64.zip](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/releases/download/v1.0.0/LaCriptaDeLosSecretos_Windows_x86_64.zip) | 48237478 | Windows x86-64 |

### SHA-256 publicados por GitHub

- `El_Legado_Escamado.jar`: `96f218339bdc99ecd6b946efd57f0f1dae352be666559be3c07613208d831eda`
- `El_Legado_Escamado_Android.apk`: `8553c7b8835121c2e7b6d0c77e2459023e35b512e6b74311cb403c8682f59deb`
- `LaCriptaDeLosSecretos_Linux_x86_64.zip`: `665b4184d8168dcda15af3f87bf737fc2efbfce1c7778cda4f0f4b75a34f4e99`
- `LaCriptaDeLosSecretos_Windows_x86_64.zip`: `d1b2039c8dc67e341ac019de0d27b1487ff52e98b585b401b1bd5b11694e2a7a`

Para contrastar un archivo descargado:
```powershell
Get-FileHash -Algorithm SHA256 .\El_Legado_Escamado.jar
```
```bash
sha256sum El_Legado_Escamado.jar
```
Repetir para cada archivo y comparar con la huella correspondiente. Las huellas se obtuvieron de metadatos, no de un cálculo independiente.

## Ejecución

JavaFX: Java 21 y entorno gráfico, `java -jar El_Legado_Escamado.jar`; configurar API. Android: API 30+ según fuentes, instalar APK en dispositivo autorizado. Unity: descomprimir el ZIP de la plataforma, conservar carpetas auxiliares y ejecutar la aplicación incluida; los nombres internos y dependencias del ZIP no han sido inspeccionados. Los tres clientes requieren una API alcanzable para consultar datos compartidos.

## Correspondencia de código

La etiqueta `v1.0.0` apunta a `1057d991e0877205172cd38ab6460ea9e95ee795` y su árbol contiene únicamente README y estructura inicial con `.gitkeep`. El código integrado documentado apunta a `6543784c22ba80581d5c1cd25cd408e7b9855278`. [La comparación](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/compare/v1.0.0...main) devuelve `ahead`, 105 commits por delante y 0 por detrás. Aunque la Release tenga los paquetes, no existe aquí evidencia de que se construyeran exactamente desde una revisión reproducible identificada. No se ha alterado la etiqueta ni los archivos publicados. La aceptación del Fat JAR único en Windows y Linux está pendiente según la matriz de DEIN.

---
[Inicio](Home) · [Anterior](17-Git-y-organizacion-del-repositorio) · [Siguiente](19-Cumplimiento-del-reto-y-trazabilidad)
