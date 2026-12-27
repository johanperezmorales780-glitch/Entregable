### Ficha 01 — `usp_insertarCliente`

1. **Historia de usuario:** Como encargado de *El Dado Dorado*, quiero registrar un cliente nuevo con su nombre, correo y membresía activa para habilitarlo a rentar juegos sin duplicar correos ni asignar membresías inválidas.
2. **Firma:** `usp_insertarCliente(@NombreCliente VARCHAR(200), @CorreoCliente VARCHAR(100), @NombreMembresia VARCHAR(50))`
3. **Validaciones en orden** (se considera vacío `NULL`, `''` o cadena compuesta solo por espacios, tras `LTRIM(RTRIM(...))`):
   - `000001`: Nombre obligatorio o vacío (`'El nombre del cliente es obligatorio.'`).
   - `000002`: Correo obligatorio o vacío (`'El correo del cliente es obligatorio.'`).
   - `000003`: Membresía no existe o está inactiva (`'La membresía indicada no existe o está inactiva.'`).
   - `000004`: Correo duplicado (`'Ya existe un cliente registrado con ese correo.'`).
4. **Criterios de aceptación:**
   1. Valida en guard clauses en el orden indicado (`000001` a `000004`) y sale con `RETURN` ante cualquier fallo sin insertar en `Cliente`.
   2. Inserta en `Cliente` con `Activo = 1`, `FechaRegistro` por defecto y el `IdMembresia` correspondiente.
   3. La membresía solo clasifica; no aplica descuentos ni altera precios o totales.
   4. No modifica `Renta` ni almacena totales calculados.
   5. Devuelve `ErrCodigo = '000000'`, `ErrMensaje = 'Cliente registrado correctamente.'`.
5. **Ejemplo del resultado esperado:** `ErrCodigo = '000000'`, `ErrMensaje = 'Cliente registrado correctamente.'`.
6. **Casos de prueba (instalación limpia, en orden):**
   - Éxito: `EXEC usp_insertarCliente 'Cliente Uno', 'prueba1@correo.com', 'Explorador'` -> `ErrCodigo = '000000'`, `ErrMensaje = 'Cliente registrado correctamente.'`.
   - Error `000001` (NULL): `EXEC usp_insertarCliente NULL, 'prueba2@correo.com', 'Casual'` -> `'000001'`, `'El nombre del cliente es obligatorio.'`.
   - Error `000001` (espacios): `EXEC usp_insertarCliente '   ', 'prueba2@correo.com', 'Casual'` -> `'000001'`, `'El nombre del cliente es obligatorio.'`.
   - Error `000002` (vacío): `EXEC usp_insertarCliente 'Cliente Dos', '', 'Casual'` -> `'000002'`, `'El correo del cliente es obligatorio.'`.
   - Error `000003` (inexistente): `EXEC usp_insertarCliente 'Cliente Dos', 'prueba2@correo.com', 'VIP'` -> `'000003'`, `'La membresía indicada no existe o está inactiva.'`.
   - Error `000003` (inactiva, tras marcar `Activo = 0` en `<TuTablaDeMembresias>` para `Casual`): `EXEC usp_insertarCliente 'Cliente Dos', 'prueba2@correo.com', 'Casual'` -> `'000003'`, `'La membresía indicada no existe o está inactiva.'`.
   - Error `000004` (duplicado): `EXEC usp_insertarCliente 'Repetido', 'prueba1@correo.com', 'Estratega'` -> `'000004'`, `'Ya existe un cliente registrado con ese correo.'`.
