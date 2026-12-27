# DadoDorado — Objeto 06 de 11: `usp_obtenerRentasPorFecha`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_obtenerRentasPorFecha`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** consultar las rentas registradas dentro de un rango de fechas con su total calculado, **para** revisar la actividad del negocio por periodo sin modificar datos ni aplicar descuentos por membresía.

## Contexto

En *El Dado Dorado*, `usp_obtenerRentasPorFecha` es una consulta de solo lectura que devuelve las rentas cuya `FechaRenta` cae dentro del rango indicado, incluyendo ambos extremos completos sin importar la hora de registro. Si el rango no tiene rentas, devuelve cero filas y no se considera error. El total de cada renta se calcula al consultar como `Cantidad * PrecioCobrado` (nunca se almacena en tabla), y la membresía no aplica descuentos ni ajustes.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_obtenerRentasPorFecha` que valide el rango de fechas y, si todo es correcto, regrese las rentas correspondientes.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `@FechaInicio` | `DATE` | Fecha inicial del rango de consulta (no puede ser `NULL`). |
| `@FechaFin` | `DATE` | Fecha final del rango de consulta (no puede ser `NULL`; debe ser mayor o igual a `@FechaInicio`). |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| --- | --- | --- | --- |
| 1 | Fecha de inicio vacía (`NULL`) | `'000001'` | `'La fecha de inicio es obligatoria.'` |
| 2 | Fecha de fin vacía (`NULL`) | `'000002'` | `'La fecha de fin es obligatoria.'` |
| 3 | Fecha de inicio mayor que la fecha de fin (`@FechaInicio > @FechaFin`) | `'000003'` | `'La fecha de inicio no puede ser mayor que la fecha de fin.'` |

**Columnas de salida en caso de éxito:**

| Columna | Descripción |
| --- | --- |
| `IdRenta` | Identificador único de la renta. |
| `NombreCliente` | Nombre del cliente que realizó la renta. |
| `CorreoCliente` | Correo electrónico del cliente. |
| `NombreJuego` | Nombre del juego de mesa rentado. |
| `Cantidad` | Cantidad de unidades rentadas. |
| `PrecioCobrado` | Precio unitario cobrado al momento de registrar la renta. |
| `TotalCalculado` | Importe calculado como `Cantidad * PrecioCobrado`. |
| `FechaRenta` | Fecha y hora de registro de la renta. |

## Criterios de aceptación

* [ ] El procedimiento se llama exactamente `usp_obtenerRentasPorFecha` y recibe los parámetros `@FechaInicio` y `@FechaFin` como `DATE`.
* [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000003`).
* [ ] Si una validación falla, regresa un único `SELECT` con `ErrCodigo` y `ErrMensaje` y termina con `RETURN`, sin regresar filas de rentas.
* [ ] Si todo es correcto, regresa únicamente las filas de rentas (sin fila de `ErrCodigo = '000000'`); nunca regresa dos conjuntos de resultados.
* [ ] El rango incluye ambos días completos (inicio y fin), sin importar la hora en `FechaRenta`.
* [ ] `TotalCalculado` se calcula como `Cantidad * PrecioCobrado` sin aplicar descuentos por membresía.
* [ ] Los resultados se ordenan por `FechaRenta` y luego por `IdRenta`.
* [ ] Un rango sin rentas regresa cero filas y no se trata como error.
* [ ] Es de solo lectura: no inserta, no actualiza ni elimina filas en ninguna tabla.

**Sugerencia** (no se califica): Para incluir el día completo de la fecha de fin, compara con `CAST(FechaRenta AS DATE) BETWEEN @FechaInicio AND @FechaFin`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de cliente, juego y renta de prueba con fecha de hoy (000000)
DECLARE @Hoy DATE = CAST(GETDATE() AS DATE);
EXEC usp_insertarCliente 'Cliente Fecha', 'cliente.fecha@correo.com', 'Explorador';
EXEC usp_insertarJuegoMesa 'Juego de Prueba Fecha', 'Aventura', 60, 100.00;
EXEC usp_registrarRenta 'cliente.fecha@correo.com', 'Juego de Prueba Fecha', 2;

-- Caso 1: Éxito — Rango de hoy a hoy (debe incluir la renta de prueba con TotalCalculado 200.00)
EXEC usp_obtenerRentasPorFecha @Hoy, @Hoy;

-- Caso 2: Éxito sin filas — Rango pasado sin rentas de prueba (0 filas, sin error)
EXEC usp_obtenerRentasPorFecha '2000-01-01', '2000-01-31';

-- Caso 3: Error 000001 — Fecha de inicio NULL
EXEC usp_obtenerRentasPorFecha NULL, @Hoy;

-- Caso 4: Error 000002 — Fecha de fin NULL
EXEC usp_obtenerRentasPorFecha @Hoy, NULL;

-- Caso 5: Error 000003 — Fecha de inicio mayor que la fecha de fin
EXEC usp_obtenerRentasPorFecha @Hoy, '2000-01-01';

```

| Caso | Resultado esperado |
| --- | --- |
| Preparación. Alta de cliente, juego y renta de prueba | Éxito (`ErrCodigo = '000000'`) en cada `EXEC` previo. |
| 1. Rango `@Hoy` a `@Hoy` | Conjunto de filas de rentas de hoy (sin `ErrCodigo`), incluyendo la renta de `cliente.fecha@correo.com` con `Juego de Prueba Fecha`, `Cantidad = 2`, `PrecioCobrado = 100.00` y `TotalCalculado = 200.00`, ordenado por `FechaRenta, IdRenta`. |
| 2. Rango `'2000-01-01'` a `'2000-01-31'` | Cero filas (conjunto vacío, sin error ni fila de código). |
| 3. Fecha de inicio `NULL` | Un solo `SELECT`: `ErrCodigo = '000001'`, `ErrMensaje = 'La fecha de inicio es obligatoria.'`. |
| 4. Fecha de fin `NULL` | Un solo `SELECT`: `ErrCodigo = '000002'`, `ErrMensaje = 'La fecha de fin es obligatoria.'`. |
| 5. Fecha de inicio mayor que fecha de fin | Un solo `SELECT`: `ErrCodigo = '000003'`, `ErrMensaje = 'La fecha de inicio no puede ser mayor que la fecha de fin.'`. |
