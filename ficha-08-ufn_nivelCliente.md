# DadoDorado — Objeto 08 de 11: `ufn_nivelCliente`

**Alumno:** Francis
**Objeto a crear:** Función escalar `ufn_nivelCliente`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** consultar el nivel de actividad de un cliente mediante su correo electrónico, **para** clasificar su recurrencia de forma informativa sin modificar su membresía ni alterar el historial de rentas.

## Contexto

En *El Dado Dorado*, quien consulta conoce el correo del cliente y no su identificador interno. El nivel se calcula contando cuántas filas de renta tiene registradas en `Renta` (no unidades: una renta de 5 unidades cuenta como 1), incluye el historial aunque el cliente esté inactivo (`Activo = 0`) y funciona únicamente como clasificación de consulta—no es la membresía, no la modifica y no aplica descuentos. Si el cliente no existe o el correo viene vacío (`NULL`, `''` o solo espacios), regresa `NULL`; al ser función escalar de solo lectura, no modifica tablas ni devuelve `ErrCodigo` o `ErrMensaje`.

## Tu tarea

Crea una función escalar llamada exactamente `ufn_nivelCliente` que calcule y regrese el nivel del cliente según las reglas de arriba.

## Firma de la función

**Parámetros:**

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `@CorreoCliente` | `VARCHAR(100)` | Correo electrónico del cliente a consultar (si es `NULL`, `''`, solo espacios o no existe, regresa `NULL`). |

**Valor de retorno:** `VARCHAR(20)`

| Rentas registradas | Regresa |
| --- | --- |
| 0 a 2 rentas | `'Nuevo'` |
| 3 a 5 rentas | `'Frecuente'` |
| 6 o más rentas | `'Experto'` |
| Cliente inexistente o correo vacío (`NULL`, `''` o solo espacios) | `NULL` |

## Criterios de aceptación

* [ ] La función se llama exactamente `ufn_nivelCliente`, recibe `@CorreoCliente VARCHAR(100)` y regresa `VARCHAR(20)`.
* [ ] Cuenta filas de `Renta` asociadas al cliente (no suma `Cantidad`: una renta de varias unidades cuenta como 1).
* [ ] Aplica exactamente los rangos `'Nuevo'` (0 a 2), `'Frecuente'` (3 a 5) y `'Experto'` (6 o más).
* [ ] Regresa `NULL` si el cliente no existe o si `@CorreoCliente` es `NULL`, `''` o solo espacios.
* [ ] Calcula el nivel con el historial completo aunque el cliente esté inactivo (`Activo = 0`).
* [ ] Es solo de consulta: no cambia la membresía, no aplica descuentos, no devuelve `ErrCodigo` o `ErrMensaje` y no modifica ninguna tabla.

**Sugerencia** (no se califica): Primero busca el `IdCliente` por correo en una variable; si queda `NULL` regresa `NULL`, y si existe cuenta sus rentas con `COUNT(*)` y decide el nivel con `IF` / `ELSE IF`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de juego y clientes de prueba con membresía Casual (000000)
EXEC usp_insertarJuegoMesa 'Juego de Prueba Nivel', 'Aventura', 60, 50.00;
EXEC usp_insertarCliente 'Cliente Nuevo', 'nivel.nuevo@correo.com', 'Casual';
EXEC usp_insertarCliente 'Cliente Frecuente', 'nivel.frecuente@correo.com', 'Casual';
EXEC usp_insertarCliente 'Cliente Experto', 'nivel.experto@correo.com', 'Casual';

-- Rentas para nivel.frecuente@correo.com (3 rentas de 1 unidad)
EXEC usp_registrarRenta 'nivel.frecuente@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.frecuente@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.frecuente@correo.com', 'Juego de Prueba Nivel', 1;

-- Rentas para nivel.experto@correo.com (6 rentas de 1 unidad)
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;
EXEC usp_registrarRenta 'nivel.experto@correo.com', 'Juego de Prueba Nivel', 1;

-- Caso 1: Éxito (0 rentas) — Esperado: 'Nuevo'
SELECT dbo.ufn_nivelCliente('nivel.nuevo@correo.com') AS NivelCliente;

-- Caso 2: Éxito (3 rentas) — Esperado: 'Frecuente'
SELECT dbo.ufn_nivelCliente('nivel.frecuente@correo.com') AS NivelCliente;

-- Caso 3: Éxito (6 rentas) — Esperado: 'Experto'
SELECT dbo.ufn_nivelCliente('nivel.experto@correo.com') AS NivelCliente;

-- Caso 4: Cliente inexistente — Esperado: NULL
SELECT dbo.ufn_nivelCliente('noexiste@correo.com') AS NivelCliente;

-- Caso 5: Correo vacío / solo espacios — Esperado: NULL
SELECT dbo.ufn_nivelCliente('   ') AS NivelCliente;

```

| Caso | Valor esperado |
| --- | --- |
| 1. `nivel.nuevo@correo.com` (0 rentas) | `'Nuevo'` |
| 2. `nivel.frecuente@correo.com` (3 rentas) | `'Frecuente'` |
| 3. `nivel.experto@correo.com` (6 rentas) | `'Experto'` |
| 4. Cliente inexistente | `NULL` |
| 5. Correo vacío / solo espacios | `NULL` |
