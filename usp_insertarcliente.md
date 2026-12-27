# DadoDorado — Objeto 01 de 11: `usp_insertarCliente`

**Alumno:** Francis
**Objeto a crear:** Procedimiento almacenado `usp_insertarCliente`

---

## Historia de usuario

**Como** encargado de la ludoteca *El Dado Dorado*, **quiero** registrar un cliente nuevo con su nombre, correo electrónico y membresía activa, **para** habilitarlo para rentar juegos de mesa sin duplicar correos ni asignar membresías inválidas.

## Contexto

En *El Dado Dorado*, el correo identifica al cliente y no se puede repetir (incluyendo clientes dados de baja). Quien registra conoce el nombre de la membresía y no su id, por lo que el procedimiento debe buscarla por nombre y aceptar únicamente membresías activas. Todo cliente nuevo siempre se registra activo (`Activo = 1`), y la membresía solo clasifica al cliente: no aplica descuentos ni altera precios o totales.

## Tu tarea

Crea un procedimiento almacenado llamado exactamente `usp_insertarCliente` que valide las reglas de arriba y, si todo es correcto, registre al cliente.

## Firma del procedimiento

**Parámetros:**

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `@NombreCliente` | `VARCHAR(200)` | Nombre completo del cliente (no puede ser `NULL`, `''` ni solo espacios). |
| `@CorreoCliente` | `VARCHAR(100)` | Correo electrónico único del cliente (no puede ser `NULL`, `''` ni solo espacios). |
| `@NombreMembresia` | `VARCHAR(50)` | Nombre de la membresía existente y activa a asignar al cliente. |

**Validaciones y códigos de salida:**

| Orden | Validación | ErrCodigo | ErrMensaje |
| :---: | :--- | :---: | :--- |
| 1 | Nombre obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000001'` | `'El nombre del cliente es obligatorio.'` |
| 2 | Correo obligatorio o vacío (`NULL`, `''` o solo espacios tras `LTRIM(RTRIM(...))`) | `'000002'` | `'El correo del cliente es obligatorio.'` |
| 3 | Membresía no existe o está inactiva | `'000003'` | `'La membresía indicada no existe o está inactiva.'` |
| 4 | Correo duplicado (incluye clientes dados de baja) | `'000004'` | `'Ya existe un cliente registrado con ese correo.'` |
| — | Todo correcto | `'000000'` | `'Cliente registrado correctamente.'` |

## Criterios de aceptación

- [ ] El procedimiento se llama exactamente `usp_insertarCliente` y recibe los parámetros `@NombreCliente`, `@CorreoCliente` y `@NombreMembresia` con los tipos indicados.
- [ ] Las validaciones se implementan como *guard clauses* en el orden exacto de la tabla (`000001` a `000004`).
- [ ] Si una validación falla, regresa `ErrCodigo` y `ErrMensaje` mediante un `SELECT` y termina inmediatamente con `RETURN`, sin insertar ni modificar nada.
- [ ] La validación de vacío para nombre y correo contempla `NULL`, `''` y cadenas compuestas únicamente por espacios.
- [ ] La validación de correo duplicado cuenta también a los clientes dados de baja (`Activo = 0`).
- [ ] Si todas las validaciones pasan, inserta una fila en `Cliente` con `Activo = 1`, `FechaRegistro` por defecto y el `IdMembresia` correspondiente.
- [ ] La membresía solo clasifica al cliente; no aplica descuentos ni altera precios o totales.
- [ ] No modifica `Renta` ni almacena totales calculados.
- [ ] En caso de éxito, regresa `ErrCodigo = '000000'` y `ErrMensaje = 'Cliente registrado correctamente.'`.

**Sugerencia** (no se califica): Para validar, guarda el dato en una variable con `SELECT ... FROM ... WHERE` y revísala con `IF @variable IS NULL` / `IS NOT NULL`.

## Casos de prueba

Parten de una instalación limpia. Ejecútalos en orden.

```sql
-- Caso 1: Éxito (000000) — Registro válido con membresía activa
EXEC usp_insertarCliente 'Cliente Uno', 'prueba1@correo.com', 'Explorador';

-- Caso 2: Error 000001 — Nombre NULL
EXEC usp_insertarCliente NULL, 'prueba2@correo.com', 'Casual';

-- Caso 3: Error 000001 — Nombre solo espacios
EXEC usp_insertarCliente '   ', 'prueba2@correo.com', 'Casual';

-- Caso 4: Error 000002 — Correo vacío
EXEC usp_insertarCliente 'Cliente Dos', '', 'Casual';

-- Caso 5: Error 000003 — Membresía inexistente
EXEC usp_insertarCliente 'Cliente Dos', 'prueba2@correo.com', 'VIP';

-- Caso 6: Error 000003 — Membresía inactiva
UPDATE <TuTablaDeMembresias> SET <ColumnaActivo> = 0 WHERE <ColumnaNombre> = 'Casual';
EXEC usp_insertarCliente 'Cliente Dos', 'prueba2@correo.com', 'Casual';
UPDATE <TuTablaDeMembresias> SET <ColumnaActivo> = 1 WHERE <ColumnaNombre> = 'Casual';

-- Caso 7: Error 000004 — Correo duplicado
EXEC usp_insertarCliente 'Repetido', 'prueba1@correo.com', 'Estratega';
```

| Caso | ErrCodigo | ErrMensaje |
| :--- | :---: | :--- |
| 1. Registro válido (`prueba1@correo.com`) | `'000000'` | `'Cliente registrado correctamente.'` |
| 2. Nombre `NULL` | `'000001'` | `'El nombre del cliente es obligatorio.'` |
| 3. Nombre con solo espacios | `'000001'` | `'El nombre del cliente es obligatorio.'` |
| 4. Correo vacío | `'000002'` | `'El correo del cliente es obligatorio.'` |
| 5. Membresía inexistente | `'000003'` | `'La membresía indicada no existe o está inactiva.'` |
| 6. Membresía inactiva | `'000003'` | `'La membresía indicada no existe o está inactiva.'` |
| 7. Correo duplicado (`prueba1@correo.com`) | `'000004'` | `'Ya existe un cliente registrado con ese correo.'` |
