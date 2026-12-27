# DadoDorado — Objeto 03 de 11: `usp_insertarJuegoMesa`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_insertarJuegoMesa`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** registrar un juego de mesa nuevo con su nombre, tema, duración y precio vigente, **para** ampliar el catálogo disponible para rentas sin duplicar títulos ni registrar valores inválidos.

## Contexto

En *El Dado Dorado*, el nombre del juego de mesa es único y no se puede repetir. Tanto la duración en minutos como el precio de renta deben ser mayores a cero (y no nulos). Todo juego nuevo se registra activo (`Activo = 1`), y al tratarse de un alta inicial no se escribe nada en `HistoricoPrecio`, ya que ese histórico solo se llena mediante el trigger cuando cambia el precio de un juego que ya existe.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_insertarJuegoMesa` que valide las reglas de arriba y, si todo es correcto, registre el juego de mesa.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `@NombreJuego` | `VARCHAR(100)` | Nombre único del juego de mesa (no puede ser `NULL`, `''` ni solo espacios). |
| `@Tema` | `VARCHAR(100)` | Temática o categoría del juego (no puede ser `NULL`, `''` ni solo espacios). |
| `@DuracionMinutos` | `INT` | Duración estimada de partida en minutos (debe ser mayor a cero). |
| `@PrecioRenta` | `DECIMAL(10,2)` | Precio vigente de renta por unidad (debe ser mayor a cero). |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| :---: | :--- | :---: | :--- |
| 1 | Nombre obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000001'` | `'El nombre del juego es obligatorio.'` |
| 2 | Tema obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000002'` | `'El tema del juego es obligatorio.'` |
| 3 | Duración inválida (`NULL` o `<= 0`) | `'000003'` | `'La duración debe ser mayor a cero.'` |
| 4 | Precio inválido (`NULL` o `<= 0`) | `'000004'` | `'El precio de renta debe ser mayor a cero.'` |
| 5 | Nombre de juego duplicado (en `JuegoMesa.NombreJuego`) | `'000005'` | `'Ya existe un juego de mesa con ese nombre.'` |
| — | Todo correcto | `'000000'` | `'Juego de mesa registrado correctamente.'` |

## Criterios de aceptación

- [ ] El procedimiento se llama exactamente `usp_insertarJuegoMesa` y recibe los parámetros `@NombreJuego`, `@Tema`, `@DuracionMinutos` y `@PrecioRenta` con los tipos indicados.
- [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000005`).
- [ ] Si una validación falla, regresa `ErrCodigo` y `ErrMensaje` mediante un `SELECT` y termina inmediatamente con `RETURN`, sin insertar nada en `JuegoMesa`.
- [ ] La validación de vacío para nombre y tema contempla `NULL`, `''` y cadenas compuestas únicamente por espacios.
- [ ] Si todas las validaciones pasan, inserta en `JuegoMesa` con `Activo = 1`.
- [ ] No inserta filas en `HistoricoPrecio` ni modifica `Renta` ni almacena totales calculados.
- [ ] En caso de éxito, regresa `ErrCodigo = '000000'` y `ErrMensaje = 'Juego de mesa registrado correctamente.'`.

**Sugerencia** (no se califica): Para validar, guarda el dato en una variable con `SELECT ... FROM ... WHERE` y revísala con `IF @variable IS NULL` / `IS NOT NULL`.

## Casos de prueba

Parten de una instalación limpia (que ya contiene los 6 juegos definidos y demás datos iniciales, por lo que no se deben afirmar totales globales de filas; las verificaciones filtran por `NombreJuego = 'Juego de Prueba'`). Ejecútalos en orden.

```sql
-- Caso 1: Éxito (000000) — Registro válido de 'Juego de Prueba'
EXEC usp_insertarJuegoMesa 'Juego de Prueba', 'Aventura', 60, 100.00;

-- Caso 2: Error 000001 — Nombre vacío
EXEC usp_insertarJuegoMesa '', 'Aventura', 60, 100.00;

-- Caso 3: Error 000002 — Tema con solo espacios
EXEC usp_insertarJuegoMesa 'Otro Juego', '   ', 60, 100.00;

-- Caso 4: Error 000003 — Duración 0
EXEC usp_insertarJuegoMesa 'Otro Juego', 'Aventura', 0, 100.00;

-- Caso 5: Error 000004 — Precio 0.00
EXEC usp_insertarJuegoMesa 'Otro Juego', 'Aventura', 60, 0.00;

-- Caso 6: Error 000005 — Nombre duplicado ('Juego de Prueba')
EXEC usp_insertarJuegoMesa 'Juego de Prueba', 'Aventura', 60, 100.00;
```

| Caso | ErrCodigo | ErrMensaje |
| :--- | :---: | :--- |
| 1. Registro válido (`Juego de Prueba`) | `'000000'` | `'Juego de mesa registrado correctamente.'` |
| 2. Nombre vacío (`''`) | `'000001'` | `'El nombre del juego es obligatorio.'` |
| 3. Tema con solo espacios | `'000002'` | `'El tema del juego es obligatorio.'` |
| 4. Duración `0` | `'000003'` | `'La duración debe ser mayor a cero.'` |
| 5. Precio `0.00` | `'000004'` | `'El precio de renta debe ser mayor a cero.'` |
| 6. Nombre duplicado (`Juego de Prueba`) | `'000005'` | `'Ya existe un juego de mesa con ese nombre.'` |
