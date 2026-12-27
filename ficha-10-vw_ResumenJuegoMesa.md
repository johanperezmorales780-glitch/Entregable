# DadoDorado — Objeto 10 de 11: `vw_ResumenJuegoMesa`

**Alumno:** Francis
**Objeto a crear:** Vista `vw_ResumenJuegoMesa`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** consultar una vista resumen por cada juego de mesa con su actividad de rentas y total cobrado, **para** evaluar de un vistazo el desempeño del catálogo sin perder juegos sin rentas ni registros dados de baja.

## Contexto

En *El Dado Dorado*, `vw_ResumenJuegoMesa` devuelve una fila por cada juego de mesa con su resumen histórico, incluyendo juegos que nunca se han rentado (con ceros en sus métricas) y juegos inactivos (conservando `Activo` para distinguirlos). `VecesRentado` cuenta cuántas rentas tiene el juego, `UnidadesRentadas` suma `Cantidad` y `TotalCobrado` suma `Cantidad * PrecioCobrado` del historial—no `PrecioRenta` vigente—sin aplicar descuentos por membresía; al ser una vista de solo lectura, no modifica tablas.

## Tu tarea

Crea una vista llamada exactamente `vw_ResumenJuegoMesa` que cumpla con las reglas de arriba y muestre el resumen de cada juego de mesa.

## Columnas de la vista

| Columna | Origen | Descripción |
| --- | --- | --- |
| `IdJuegoMesa` | `JuegoMesa` | Identificador único del juego de mesa. |
| `NombreJuego` | `JuegoMesa` | Nombre del juego de mesa. |
| `Tema` | `JuegoMesa` | Temática o categoría del juego. |
| `DuracionMinutos` | `JuegoMesa` | Duración estimada de partida en minutos. |
| `PrecioRenta` | `JuegoMesa` | Precio vigente de renta en `JuegoMesa`. |
| `Activo` | `JuegoMesa` | Indicador de estado lógico del juego (`1` activo, `0` inactivo). |
| `VecesRentado` | Calculado (`Renta`) | Cantidad de rentas asociadas al juego, calculada con `COUNT(Renta.IdRenta)` (`0` si no tiene). |
| `UnidadesRentadas` | Calculado (`Renta`) | Total de unidades rentadas, calculado como `ISNULL(SUM(Renta.Cantidad), 0)`. |
| `TotalCobrado` | Calculado (`Renta`) | Ingreso acumulado histórico, calculado como `ISNULL(SUM(Renta.Cantidad * Renta.PrecioCobrado), 0.00)` sin descuentos. |

## Criterios de aceptación

* [ ] La vista se llama exactamente `vw_ResumenJuegoMesa`.
* [ ] Regresa las 9 columnas exactas en el orden indicado (`IdJuegoMesa`, `NombreJuego`, `Tema`, `DuracionMinutos`, `PrecioRenta`, `Activo`, `VecesRentado`, `UnidadesRentadas`, `TotalCobrado`).
* [ ] Devuelve una fila por cada juego de mesa registrado.
* [ ] Incluye juegos sin rentas mostrando `0` en `VecesRentado`, `UnidadesRentadas` y `TotalCobrado`.
* [ ] Incluye juegos inactivos (`Activo = 0`) sin filtrarlos.
* [ ] `VecesRentado` cuenta rentas (`COUNT(Renta.IdRenta)`) y `UnidadesRentadas` suma `Cantidad`.
* [ ] `TotalCobrado` suma `Cantidad * PrecioCobrado` usando el precio cobrado en cada renta, no `PrecioRenta` actual, y sin descuentos por membresía.
* [ ] Es de solo lectura: no inserta, no actualiza ni elimina filas en ninguna tabla.

**Sugerencia** (no se califica): Parte de `JuegoMesa` con `LEFT JOIN` a `Renta`, agrupa con `GROUP BY` por los datos del juego y envuelve los `SUM` en `ISNULL(..., 0)` para que los juegos sin rentas den `0` y no `NULL`. Cuenta con `COUNT(Renta.IdRenta)`, no con `COUNT(*)`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de cliente, juegos y rentas de prueba (000000)
EXEC usp_insertarCliente 'Cliente Resumen', 'resumen.juego@correo.com', 'Explorador';
EXEC usp_insertarJuegoMesa 'Juego de Prueba Resumen', 'Aventura', 60, 100.00;
EXEC usp_insertarJuegoMesa 'Juego Resumen Sin Rentas', 'Estrategia', 45, 80.00;
EXEC usp_registrarRenta 'resumen.juego@correo.com', 'Juego de Prueba Resumen', 2;
EXEC usp_registrarRenta 'resumen.juego@correo.com', 'Juego de Prueba Resumen', 1;

-- Caso 1: Juego con rentas (esperado: 1 fila con VecesRentado 2, UnidadesRentadas 3, TotalCobrado 300.00)
SELECT *
FROM vw_ResumenJuegoMesa
WHERE NombreJuego = 'Juego de Prueba Resumen';

-- Caso 2: Juego sin rentas (esperado: 1 fila con VecesRentado 0, UnidadesRentadas 0, TotalCobrado 0.00)
SELECT *
FROM vw_ResumenJuegoMesa
WHERE NombreJuego = 'Juego Resumen Sin Rentas';

```

| Caso | Resultado esperado |
| --- | --- |
| Preparación. Alta de cliente, juegos y rentas de prueba | Éxito (`ErrCodigo = '000000'`) en cada `EXEC` previo. |
| 1. `Juego de Prueba Resumen` | 1 fila con `Activo = 1`, `VecesRentado = 2`, `UnidadesRentadas = 3` y `TotalCobrado = 300.00`. |
| 2. `Juego Resumen Sin Rentas` | 1 fila con `Activo = 1`, `VecesRentado = 0`, `UnidadesRentadas = 0` y `TotalCobrado = 0.00`. |
