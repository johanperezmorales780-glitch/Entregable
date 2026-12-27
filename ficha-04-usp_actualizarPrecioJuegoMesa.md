# DadoDorado — Objeto 04 de 11: `usp_actualizarPrecioJuegoMesa`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_actualizarPrecioJuegoMesa`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** actualizar el precio vigente de renta de un juego de mesa mediante su nombre, **para** reflejar tarifas vigentes sin alterar las rentas ya cobradas ni duplicar la lógica de auditoría histórica.

## Contexto

En *El Dado Dorado*, quien actualiza conoce el nombre del juego y no su identificador interno. Solo se puede modificar el precio de un juego existente y activo (`Activo = 1`), el precio nuevo debe ser mayor a cero (y no nulo), y si coincide con el precio actual se rechaza por no constituir un cambio. El procedimiento únicamente actualiza `PrecioRenta` en `JuegoMesa`—no inserta en `HistoricoPrecio`, ya que eso corresponde al trigger `trg_registrarHistoricoPrecio` (Objeto 11)—y tampoco modifica `Renta` ni su `PrecioCobrado` histórico.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_actualizarPrecioJuegoMesa` que valide las reglas de arriba y, si todo es correcto, actualice el precio de renta del juego de mesa.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `@NombreJuego` | `VARCHAR(100)` | Nombre del juego de mesa al que se le actualizará el precio (no puede ser `NULL`, `''` ni solo espacios). |
| `@PrecioNuevo` | `DECIMAL(10,2)` | Nuevo precio de renta vigente (debe ser mayor a cero y distinto al precio actual). |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| :---: | :--- | :---: | :--- |
| 1 | Nombre obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000001'` | `'El nombre del juego es obligatorio.'` |
| 2 | Precio nuevo inválido (`NULL` o `<= 0`) | `'000002'` | `'El precio de renta debe ser mayor a cero.'` |
| 3 | El juego no existe (buscando por `NombreJuego` en `JuegoMesa`) | `'000003'` | `'El juego de mesa indicado no existe.'` |
| 4 | El juego está inactivo (`Activo = 0`) | `'000004'` | `'El juego de mesa se encuentra inactivo.'` |
| 5 | El precio nuevo es igual al precio actual (`PrecioRenta`) | `'000005'` | `'El precio nuevo es igual al precio actual.'` |
| — | Todo correcto | `'000000'` | `'Precio actualizado correctamente.'` |

## Criterios de aceptación

- [ ] El procedimiento se llama exactamente `usp_actualizarPrecioJuegoMesa` y recibe los parámetros `@NombreJuego` y `@PrecioNuevo` con los tipos indicados.
- [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000005`).
- [ ] Si una validación falla, regresa `ErrCodigo` y `ErrMensaje` mediante un `SELECT` y termina inmediatamente con `RETURN`, sin modificar nada.
- [ ] La validación de vacío para `@NombreJuego` contempla `NULL`, `''` y cadenas compuestas únicamente por espacios.
- [ ] Si todas las validaciones pasan, solo actualiza `PrecioRenta` en `JuegoMesa` para el juego indicado.
- [ ] No inserta filas en `HistoricoPrecio` (eso corresponde al trigger `trg_registrarHistoricoPrecio` del Objeto 11).
- [ ] No modifica `Renta` ni altera el `PrecioCobrado` de rentas ya registradas, ni almacena totales calculados.
- [ ] En caso de éxito, regresa `ErrCodigo = '000000'` y `ErrMensaje = 'Precio actualizado correctamente.'`.

**Sugerencia** (no se califica): Para validar, guarda el dato en una variable con `SELECT ... FROM ... WHERE` y revísala con `IF @variable IS NULL` / `IS NOT NULL`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas; las verificaciones filtran por el juego de prueba). Ejecútalos en orden.

```sql
-- Preparación: Alta de juego de prueba con precio inicial 100.00 (000000)
EXEC usp_insertarJuegoMesa 'Juego de Prueba Precio', 'Aventura', 60, 100.00;

-- Caso 1: Éxito (000000) — Actualizar precio de 'Juego de Prueba Precio' a 125.00
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Precio', 125.00;

-- Caso 2: Error 000001 — Nombre vacío / solo espacios
EXEC usp_actualizarPrecioJuegoMesa '   ', 150.00;

-- Caso 3: Error 000002 — Precio nuevo inválido (0.00)
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Precio', 0.00;

-- Caso 4: Error 000003 — Juego inexistente
EXEC usp_actualizarPrecioJuegoMesa 'Juego Inexistente', 150.00;

-- Caso 5: Error 000004 — Juego inactivo
UPDATE <TuTablaDeJuegos> SET <ColumnaActivo> = 0 WHERE <ColumnaNombre> = 'Juego de Prueba Precio';
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Precio', 150.00;
UPDATE <TuTablaDeJuegos> SET <ColumnaActivo> = 1 WHERE <ColumnaNombre> = 'Juego de Prueba Precio';

-- Caso 6: Error 000005 — Precio nuevo igual al actual (125.00)
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Precio', 125.00;
```

| Caso | ErrCodigo | ErrMensaje |
| :--- | :---: | :--- |
| Preparación. Alta de `Juego de Prueba Precio` | `'000000'` | `'Juego de mesa registrado correctamente.'` |
| 1. Éxito (`Juego de Prueba Precio` -> `125.00`) | `'000000'` | `'Precio actualizado correctamente.'` |
| 2. Nombre solo espacios | `'000001'` | `'El nombre del juego es obligatorio.'` |
| 3. Precio nuevo `0.00` | `'000002'` | `'El precio de renta debe ser mayor a cero.'` |
| 4. Juego inexistente | `'000003'` | `'El juego de mesa indicado no existe.'` |
| 5. Juego inactivo | `'000004'` | `'El juego de mesa se encuentra inactivo.'` |
| 6. Precio nuevo igual al actual (`125.00`) | `'000005'` | `'El precio nuevo es igual al precio actual.'` |
