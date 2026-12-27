# Ficha 02 — `usp_darDeBajaCliente`

**Tipo:** Procedimiento almacenado  
**Base de datos:** `DadoDoradoDB`

## 1. Historia de usuario

Como administrador de la ludoteca *El Dado Dorado*, quiero dar de baja lógica a un cliente mediante su correo electrónico para impedir que realice nuevas rentas sin borrar su registro en `Cliente` y conservando su historial en `Renta`.

## 2. Firma

- **Nombre:** `usp_darDeBajaCliente`
- **Parámetros:**
  - `@CorreoCliente VARCHAR(100)`

## 3. Validaciones en orden

Se considera vacío `NULL`, `''` o una cadena compuesta únicamente por espacios (tras aplicar `LTRIM(RTRIM(...))`). Las validaciones se resuelven como *guard clauses* en este orden exacto:

1. **Correo obligatorio o vacío**
   - `ErrCodigo`: `'000001'`
   - `ErrMensaje`: `'El correo del cliente es obligatorio.'`
2. **Cliente inexistente** (buscando por `CorreoCliente` en `Cliente`)
   - `ErrCodigo`: `'000002'`
   - `ErrMensaje`: `'El cliente indicado no existe.'`
3. **Cliente ya inactivo** (verificando si `Activo` ya es `0` para el cliente encontrado)
   - `ErrCodigo`: `'000003'`
   - `ErrMensaje`: `'El cliente ya se encuentra inactivo.'`

## 4. Criterios de aceptación

1. Si falla cualquiera de las *guard clauses* en el orden definido (`000001` a `000003`), el procedimiento devuelve el `ErrCodigo` y `ErrMensaje` correspondiente, no modifica `Cliente` y sale con `RETURN`.
2. Si todas las validaciones pasan, actualiza `Cliente.Activo = 0` únicamente para el cliente con el `CorreoCliente` indicado.
3. Nunca elimina filas de `Cliente` ni de `Renta`, y no altera `PrecioCobrado` ni `Cantidad` de ninguna renta histórica.
4. No aplica ni modifica descuentos por membresía ni almacena totales calculados.
5. En caso de éxito, devuelve `ErrCodigo = '000000'` y `ErrMensaje = 'Cliente dado de baja correctamente.'`.

## 5. Ejemplo del resultado esperado

| ErrCodigo | ErrMensaje |
| :--- | :--- |
| `000000` | Cliente dado de baja correctamente. |

## 6. Casos de prueba

Parten de una instalación limpia de `DadoDoradoDB` (que ya contiene los datos iniciales de membresías, juegos, clientes y rentas, por lo que no se deben afirmar totales globales de filas) y se ejecutan en orden:

1. **Preparación — alta del cliente de prueba**
   - **Ejecución:** `EXEC usp_insertarCliente @NombreCliente = 'Cliente Prueba Uno', @CorreoCliente = 'prueba1@correo.com', @NombreMembresia = 'Explorador';`
   - **Resultado esperado:** `ErrCodigo = '000000'`, `ErrMensaje = 'Cliente registrado correctamente.'`; al consultar `<TuTablaDeClientes>` filtrando `WHERE CorreoCliente = 'prueba1@correo.com'`, existe 1 fila con `Activo = 1`.
2. **Éxito — baja lógica de `prueba1@correo.com`**
   - **Ejecución:** `EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba1@correo.com';`
   - **Resultado esperado:** `ErrCodigo = '000000'`, `ErrMensaje = 'Cliente dado de baja correctamente.'`; al consultar `<TuTablaDeClientes>` filtrando `WHERE CorreoCliente = 'prueba1@correo.com'`, la fila sigue existiendo con `Activo = 0` y sus rentas en `<TuTablaDeRentas>` (filtradas por `IdCliente` del correo de prueba) permanecen intactas.
3. **Error `000001` — correo con solo espacios**
   - **Ejecución:** `EXEC usp_darDeBajaCliente @CorreoCliente = '     ';`
   - **Resultado esperado:** `ErrCodigo = '000001'`, `ErrMensaje = 'El correo del cliente es obligatorio.'`; sin cambios en `<TuTablaDeClientes>` para `prueba1@correo.com`.
4. **Error `000002` — cliente inexistente (`prueba2@correo.com`)**
   - **Ejecución:** `EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba2@correo.com';`
   - **Resultado esperado:** `ErrCodigo = '000002'`, `ErrMensaje = 'El cliente indicado no existe.'`; al consultar `<TuTablaDeClientes>` filtrando `WHERE CorreoCliente = 'prueba2@correo.com'`, no existe fila.
5. **Error `000003` — intento de dar de baja nuevamente a `prueba1@correo.com`**
   - **Ejecución:** `EXEC usp_darDeBajaCliente @CorreoCliente = 'prueba1@correo.com';`
   - **Resultado esperado:** `ErrCodigo = '000003'`, `ErrMensaje = 'El cliente ya se encuentra inactivo.'`; al consultar `<TuTablaDeClientes>` filtrando `WHERE CorreoCliente = 'prueba1@correo.com'`, `Activo` sigue en `0`.
