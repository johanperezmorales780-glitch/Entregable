# DadoDorado — Objeto 05 de 11: `usp_registrarRenta`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_registrarRenta`

---

## Historia de usuario

**Como** encargado de la ludoteca *El Dado Dorado*, **quiero** registrar la renta de un juego de mesa a un cliente mediante su correo electrónico, el nombre del juego y la cantidad, **para** documentar el préstamo con el precio vigente al momento sin alterar el historial ni aplicar descuentos por membresía.

## Contexto

En *El Dado Dorado*, quien registra conoce el correo del cliente y el nombre del juego, no sus identificadores. Solo pueden rentar clientes existentes y activos, y solo se pueden rentar juegos existentes y activos, con una cantidad entre 1 y 10 (no nula). `PrecioCobrado` se copia del `PrecioRenta` vigente del juego al momento de rentar—de modo que cambios posteriores no alteran rentas ya registradas—, `FechaRenta` toma el valor por defecto de la tabla, el total no se almacena (se calcula como `Cantidad * PrecioCobrado` al consultar) y la membresía solo clasifica sin aplicar descuentos.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_registrarRenta` que valide las reglas de arriba y, si todo es correcto, registre la renta.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `@CorreoCliente` | `VARCHAR(100)` | Correo electrónico del cliente que realiza la renta (no puede ser `NULL`, `''` ni solo espacios). |
| `@NombreJuego` | `VARCHAR(100)` | Nombre del juego de mesa a rentar (no puede ser `NULL`, `''` ni solo espacios). |
| `@Cantidad` | `INT` | Cantidad de unidades a rentar (debe ser un entero entre `1` y `10`, no `NULL`). |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| --- | --- | --- | --- |
| 1 | Correo obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000001'` | `'El correo del cliente es obligatorio.'` |
| 2 | Nombre del juego obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000002'` | `'El nombre del juego es obligatorio.'` |
| 3 | Cantidad inválida (`NULL`, `< 1` o `> 10`) | `'000003'` | `'La cantidad debe estar entre 1 y 10.'` |
| 4 | El cliente no existe (buscando por `CorreoCliente` en `Cliente`) | `'000004'` | `'El cliente indicado no existe.'` |
| 5 | El cliente está inactivo (`Activo = 0`) | `'000005'` | `'El cliente se encuentra inactivo.'` |
| 6 | El juego no existe (buscando por `NombreJuego` en `JuegoMesa`) | `'000006'` | `'El juego de mesa indicado no existe.'` |
| 7 | El juego está inactivo (`Activo = 0`) | `'000007'` | `'El juego de mesa se encuentra inactivo.'` |
| — | Todo correcto | `'000000'` | `'Renta registrada correctamente.'` |

## Criterios de aceptación

* [ ] El procedimiento se llama exactamente `usp_registrarRenta` y recibe los parámetros `@CorreoCliente`, `@NombreJuego` y `@Cantidad` con los tipos indicados.
* [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000007`).
* [ ] Si una validación falla, regresa `ErrCodigo` y `ErrMensaje` mediante un `SELECT` y termina inmediatamente con `RETURN`, sin insertar ni modificar nada.
* [ ] Si todas las validaciones pasan, inserta en `Renta` usando el `IdCliente` y el `IdJuegoMesa` localizados, copiando `PrecioCobrado` desde `JuegoMesa.PrecioRenta` vigente y dejando `FechaRenta` con su valor por defecto.
* [ ] No almacena el total de la renta en la tabla ni modifica `JuegoMesa.PrecioRenta` ni `HistoricoPrecio`.
* [ ] La membresía solo clasifica al cliente; no aplica descuentos ni altera el `PrecioCobrado`.
* [ ] En caso de éxito, regresa `ErrCodigo = '000000'` y `ErrMensaje = 'Renta registrada correctamente.'`.

**Sugerencia** (no se califica): Para validar, guarda el dato en una variable con `SELECT ... FROM ... WHERE` y revísala con `IF @variable IS NULL` / `IS NOT NULL`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de clientes y juego de prueba (000000)
EXEC usp_insertarCliente 'Cliente Renta', 'cliente.renta@correo.com', 'Explorador';
EXEC usp_insertarCliente 'Cliente Inactivo', 'cliente.inactivo@correo.com', 'Casual';
EXEC usp_insertarJuegoMesa 'Juego de Prueba Renta', 'Aventura', 60, 100.00;

-- Caso 1: Éxito (000000) — Rentar 2 unidades de 'Juego de Prueba Renta' a cliente.renta@correo.com
EXEC usp_registrarRenta 'cliente.renta@correo.com', 'Juego de Prueba Renta', 2;

-- Caso 2: Error 000001 — Correo vacío / solo espacios
EXEC usp_registrarRenta '   ', 'Juego de Prueba Renta', 1;

-- Caso 3: Error 000002 — Nombre del juego vacío / solo espacios
EXEC usp_registrarRenta 'cliente.renta@correo.com', '   ', 1;

-- Caso 4: Error 000003 — Cantidad fuera de rango (0)
EXEC usp_registrarRenta 'cliente.renta@correo.com', 'Juego de Prueba Renta', 0;

-- Caso 5: Error 000004 — Cliente inexistente
EXEC usp_registrarRenta 'noexiste@correo.com', 'Juego de Prueba Renta', 1;

-- Caso 6: Error 000005 — Cliente inactivo
EXEC usp_darDeBajaCliente 'cliente.inactivo@correo.com';
EXEC usp_registrarRenta 'cliente.inactivo@correo.com', 'Juego de Prueba Renta', 1;

-- Caso 7: Error 000006 — Juego inexistente
EXEC usp_registrarRenta 'cliente.renta@correo.com', 'Juego Inexistente', 1;

-- Caso 8: Error 000007 — Juego inactivo
UPDATE <TuTablaDeJuegos> SET <ColumnaActivo> = 0 WHERE <ColumnaNombre> = 'Juego de Prueba Renta';
EXEC usp_registrarRenta 'cliente.renta@correo.com', 'Juego de Prueba Renta', 1;
UPDATE <TuTablaDeJuegos> SET <ColumnaActivo> = 1 WHERE <ColumnaNombre> = 'Juego de Prueba Renta';

```

| Caso | ErrCodigo | ErrMensaje |
| --- | --- | --- |
| Preparación. Alta `cliente.renta@correo.com` | `'000000'` | `'Cliente registrado correctamente.'` |
| Preparación. Alta `cliente.inactivo@correo.com` | `'000000'` | `'Cliente registrado correctamente.'` |
| Preparación. Alta `Juego de Prueba Renta` | `'000000'` | `'Juego de mesa registrado correctamente.'` |
| 1. Éxito (2 unidades a `cliente.renta@correo.com`) | `'000000'` | `'Renta registrada correctamente.'` |
| 2. Correo solo espacios | `'000001'` | `'El correo del cliente es obligatorio.'` |
| 3. Nombre de juego solo espacios | `'000002'` | `'El nombre del juego es obligatorio.'` |
| 4. Cantidad `0` | `'000003'` | `'La cantidad debe estar entre 1 y 10.'` |
| 5. Cliente inexistente | `'000004'` | `'El cliente indicado no existe.'` |
| 6. Cliente inactivo (`cliente.inactivo@correo.com`) | `'000005'` | `'El cliente se encuentra inactivo.'` |
| 7. Juego inexistente | `'000006'` | `'El juego de mesa indicado no existe.'` |
| 8. Juego inactivo (`Juego de Prueba Renta`) | `'000007'` | `'El juego de mesa se encuentra inactivo.'` |
