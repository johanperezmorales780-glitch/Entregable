# DadoDorado — Objeto 02 de 11: `usp_darDeBajaCliente`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_darDeBajaCliente`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** dar de baja lógica a un cliente mediante su correo electrónico, **para** impedir que realice nuevas rentas sin borrar su registro en `Cliente` y conservando su historial en `Renta`.

## Contexto

En *El Dado Dorado*, la baja de clientes es lógica mediante `Activo = 0`: nunca se borra el cliente ni sus rentas, y todo el historial en `Renta` se conserva intacto (incluyendo `PrecioCobrado` y `Cantidad`). Quien realiza la baja conoce el correo electrónico del cliente y no su identificador interno.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_darDeBajaCliente` que valide las reglas de arriba y, si todo es correcto, dé de baja lógica al cliente.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `@CorreoCliente` | `VARCHAR(100)` | Correo electrónico del cliente a dar de baja (no puede ser `NULL`, `''` ni solo espacios). |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| :---: | :--- | :---: | :--- |
| 1 | Correo obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000001'` | `'El correo del cliente es obligatorio.'` |
| 2 | Cliente inexistente (buscando por `CorreoCliente` en `Cliente`) | `'000002'` | `'El cliente indicado no existe.'` |
| 3 | Cliente ya inactivo (`Activo = 0`) | `'000003'` | `'El cliente ya se encuentra inactivo.'` |
| — | Todo correcto | `'000000'` | `'Cliente dado de baja correctamente.'` |

## Criterios de aceptación

- [ ] El procedimiento se llama exactamente `usp_darDeBajaCliente` y recibe el parámetro `@CorreoCliente` con el tipo indicado.
- [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000003`).
- [ ] Si una validación falla, regresa `ErrCodigo` y `ErrMensaje` mediante un `SELECT` y termina inmediatamente con `RETURN`, sin modificar nada.
- [ ] La validación de vacío para el correo contempla `NULL`, `''` y cadenas compuestas únicamente por espacios.
- [ ] Si todas las validaciones pasan, actualiza `Cliente.Activo = 0` únicamente para el cliente con el `CorreoCliente` indicado.
- [ ] Nunca elimina filas de `Cliente` ni de `Renta`, y no altera `PrecioCobrado` ni `Cantidad` de ninguna renta histórica.
- [ ] No aplica ni modifica descuentos por membresía ni almacena totales calculados.
- [ ] En caso de éxito, regresa `ErrCodigo = '000000'` y `ErrMensaje = 'Cliente dado de baja correctamente.'`.

**Sugerencia** (no se califica): Para validar, guarda el dato en una variable con `SELECT ... FROM ... WHERE` y revísala con `IF @variable IS NULL` / `IS NOT NULL`.

## Casos de prueba

Parten de una instalación limpia (que ya contiene los datos iniciales, por lo que no se deben afirmar totales globales de filas; las pruebas filtran por el correo de prueba). Ejecútalos en orden.

```sql
-- Preparación: Alta del cliente de prueba (000000)
EXEC usp_insertarCliente @NombreCliente = 'Cliente Prueba Uno', @CorreoCliente = 'prueba1@correo.com', @NombreMembresia = 'Explorador';

-- Caso 1: Éxito (000000) — Baja lógica de prueba1@correo.com
EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba1@correo.com';

-- Caso 2: Error 000001 — Correo con solo espacios
EXEC usp_darDeBajaCliente @CorreoCliente = '     ';

-- Caso 3: Error 000002 — Cliente inexistente (prueba2@correo.com)
EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba2@correo.com';

-- Caso 4: Error 000003 — Intento de dar de baja nuevamente a prueba1@correo.com
EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba1@correo.com';
```

| Caso | ErrCodigo | ErrMensaje |
| :--- | :---: | :--- |
| Preparación. Alta de `prueba1@correo.com` | `'000000'` | `'Cliente registrado correctamente.'` |
| 1. Baja lógica de `prueba1@correo.com` | `'000000'` | `'Cliente dado de baja correctamente.'` |
| 2. Correo con solo espacios | `'000001'` | `'El correo del cliente es obligatorio.'` |
| 3. Cliente inexistente (`prueba2@correo.com`) | `'000002'` | `'El cliente indicado no existe.'` |
| 4. Reintento de baja de `prueba1@correo.com` | `'000003'` | `'El cliente ya se encuentra inactivo.'` |
