# 01 — Descripción del proyecto

## Contexto y objetivo

El pliego exige una solución capaz de construir, mantener y explotar el anuario, partiendo de JSON externo y utilizando CSV, XML en un motor nativo, serialización binaria y persistencia relacional/objeto-relacional. El objetivo es que un cambio confirmado por el backend sea consultable por los otros clientes sin copiar archivos manualmente.

## Alcance

| Componente | Responsabilidad |
|---|---|
| JavaFX / DEIN | Administración y consulta, informes PDF, CSV, complementos, medios y ubicación |
| Android / PROM (PMDM) | Consulta táctil, captura y envío de foto, vídeo y GPS |
| Unity | Recorrido 3D, interacción con libros y consulta dinámica de personajes |
| Backend / PYTH y ADAT | API HTTP, reglas, acceso a PotterDB, transformación, persistencia y coordinación |
| Calidad | Repositorio compartido, CI, logs, manuales y demostración |

## Límites

El modelo público no pretende reproducir todos los atributos del universo PotterDB. La propuesta excluye campos secundarios como parentescos, estado civil y características físicas. La recuperación de lotes no equivale a una copia integral de datos locales. Los clientes no deben acceder directamente a los motores. El alcance real y las divergencias respecto a la propuesta se detallan en la matriz de trazabilidad. El videojuego incluye mecánicas adicionales documentadas en su README.

**Evidencias del repositorio:** [README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/README.md) · [android/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/android/README.md) · [desktop-javafx/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/desktop-javafx/README.md) · [unity/La cripta de los secretos/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/unity/La%20cripta%20de%20los%20secretos/README.md) · [api/docs/README.md](https://github.com/dm2-ethazi/Reto3_El_Legado_Escamado/blob/6543784c22ba80581d5c1cd25cd408e7b9855278/api/docs/README.md).

---
[Inicio](Home) · [Anterior](Home) · [Siguiente](02-Equipo-y-organizacion)
