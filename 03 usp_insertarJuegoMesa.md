# Ficha 03 — `usp_insertarJuegoMesa`

**Tipo:** Procedimiento almacenado

**Base de datos:** `DadoDoradoDB`

## 1. Historia de usuario

Como administrador de la ludoteca *El Dado Dorado*, quiero registrar un juego de mesa nuevo con su nombre, tema, duración en minutos y precio de renta vigente mayor a cero, para ampliar el catálogo sin duplicar nombres ni afectar el histórico de precios.

## 2. Firma

* **Nombre:** `usp_insertarJuegoMesa`

* **Parámetros:**

  * `@NombreJuego VARCHAR(100)`

  * `@Tema VARCHAR(100)`

  * `@DuracionMinutos INT`

  * `@PrecioRenta DECIMAL(10,2)`

## 3. Validaciones en orden

Se considera vacío `NULL`, `''` o una cadena compuesta únicamente por espacios (tras aplicar `LTRIM(RTRIM(...))`). Las validaciones se resuelven como *guard clauses* en este orden exacto:

1. **Nombre obligatorio o vacío**

   * `ErrCodigo`: `'000001'`

   * `ErrMensaje`: `'El nombre del juego es obligatorio.'`

2. **Tema obligatorio o vacío**

   * `ErrCodigo`: `'000002'`

   * `ErrMensaje`: `'El tema del juego es obligatorio.'`

3. **Duración inválida** (`NULL` o `<= 0`)

   * `ErrCodigo`: `'000003'`

   * `ErrMensaje`: `'La duración debe ser mayor a cero.'`

4. **Precio inválido** (`NULL` o `<= 0`)

   * `ErrCodigo`: `'000004'`

   * `ErrMensaje`: `'El precio de renta debe ser mayor a cero.'`

5. **Nombre de juego duplicado** (verificando que no exista ya en `JuegoMesa.NombreJuego`)

   * `ErrCodigo`: `'000005'`

   * `ErrMensaje`: `'Ya existe un juego de mesa con ese nombre.'`

## 4. Criterios de aceptación

1. Si falla cualquiera de las *guard clauses* en el orden definido (`000001` a `000005`), el procedimiento devuelve el `ErrCodigo` y `ErrMensaje` correspondiente, no inserta ninguna fila en `JuegoMesa` y sale con `RETURN`.

2. Si todas las validaciones pasan, inserta una fila en `JuegoMesa` con `NombreJuego`, `Tema`, `DuracionMinutos`, `PrecioRenta` y `Activo = 1`.

3. Al tratarse de un registro inicial del juego y no de un cambio de precio, **no** se inserta ningún registro en `HistoricoPrecio`.

4. No se modifica `Renta` ni se almacena ningún total calculado.

5. En caso de éxito, devuelve `ErrCodigo = '000000'` y `ErrMensaje = 'Juego de mesa registrado correctamente.'`.

## 5. Ejemplo del resultado esperado

| ErrCodigo | ErrMensaje | 
| ----- | ----- | 
| `000000` | Juego de mesa registrado correctamente. | 

## 6. Casos de prueba

Parten de una instalación limpia de `DadoDoradoDB` (que ya contiene los 6 juegos de mesa y demás datos iniciales, por lo que no se deben afirmar totales globales de filas) y se ejecutan en orden:

1. **Éxito — registro de `'Juego de Prueba'`**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = 'Juego de Prueba', @Tema = 'Aventura', @DuracionMinutos = 60, @PrecioRenta = 100.00;`

   * **Resultado esperado:** `ErrCodigo = '000000'`, `ErrMensaje = 'Juego de mesa registrado correctamente.'`; al consultar `JuegoMesa` filtrando `WHERE NombreJuego = 'Juego de Prueba'`, existe 1 fila con `Tema = 'Aventura'`, `DuracionMinutos = 60`, `PrecioRenta = 100.00` y `Activo = 1`. En `HistoricoPrecio` no existe ningún registro asociado a ese `IdJuegoMesa`.

2. **Error `000001` — nombre vacío**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = '', @Tema = 'Aventura', @DuracionMinutos = 60, @PrecioRenta = 100.00;`

   * **Resultado esperado:** `ErrCodigo = '000001'`, `ErrMensaje = 'El nombre del juego es obligatorio.'`; sin cambios en `JuegoMesa`.

3. **Error `000002` — tema de solo espacios**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = 'Juego Sin Tema', @Tema = '     ', @DuracionMinutos = 60, @PrecioRenta = 100.00;`

   * **Resultado esperado:** `ErrCodigo = '000002'`, `ErrMensaje = 'El tema del juego es obligatorio.'`; al consultar `JuegoMesa` filtrando `WHERE NombreJuego = 'Juego Sin Tema'`, no existe fila.

4. **Error `000003` — duración `0`**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = 'Juego Duracion Cero', @Tema = 'Aventura', @DuracionMinutos = 0, @PrecioRenta = 100.00;`

   * **Resultado esperado:** `ErrCodigo = '000003'`, `ErrMensaje = 'La duración debe ser mayor a cero.'`; al consultar `JuegoMesa` filtrando `WHERE NombreJuego = 'Juego Duracion Cero'`, no existe fila.

5. **Error `000004` — precio `0.00`**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = 'Juego Precio Cero', @Tema = 'Aventura', @DuracionMinutos = 60, @PrecioRenta = 0.00;`

   * **Resultado esperado:** `ErrCodigo = '000004'`, `ErrMensaje = 'El precio de renta debe ser mayor a cero.'`; al consultar `JuegoMesa` filtrando `WHERE NombreJuego = 'Juego Precio Cero'`, no existe fila.

6. **Error `000005` — intento de insertar otra vez `'Juego de Prueba'`**

   * **Ejecución:** `EXEC usp_insertarJuegoMesa @NombreJuego = 'Juego de Prueba', @Tema = 'Estrategia', @DuracionMinutos = 90, @PrecioRenta = 120.00;`

   * **Resultado esperado:** `ErrCodigo = '000005'`, `ErrMensaje = 'Ya existe un juego de mesa con ese nombre.'`; al consultar `JuegoMesa` filtrando `WHERE NombreJuego = 'Juego de Prueba'`, sigue existiendo únicamente 1 fila con los valores originales (`'Aventura'`, `60`, `100.00`, `Activo = 1`).
