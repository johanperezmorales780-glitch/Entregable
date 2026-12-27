# DadoDorado — Objeto 11 de 11: `trg_registrarHistoricoPrecio`

**Alumno:** Francis
**Objeto a crear:** Trigger `trg_registrarHistoricoPrecio`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** que el sistema registre automáticamente en `HistoricoPrecio` cada cambio real en `PrecioRenta` de `JuegoMesa`, **para** mantener una auditoría fiel de tarifas (incluso en actualizaciones masivas) sin alterar rentas pasadas ni duplicar lógica en los procedimientos.

## Contexto

En *El Dado Dorado*, `trg_registrarHistoricoPrecio` es un trigger `AFTER UPDATE` sobre `JuegoMesa` que actúa únicamente cuando `PrecioRenta` cambia de valor—no registra nada en altas iniciales (`INSERT`), ni cuando solo cambian otras columnas (`Tema`, `Activo`), ni cuando el precio nuevo coincide con el anterior. Por cada juego cuyo precio cambie (incluyendo `UPDATE` multi-fila), inserta una fila en `HistoricoPrecio` con `IdJuegoMesa`, `PrecioAnterior`, `PrecioNuevo` y `FechaCambio` por defecto; `usp_actualizarPrecioJuegoMesa` no escribe en el histórico porque delega esa responsabilidad aquí, y el trigger no modifica `JuegoMesa` ni `Renta` (ni su `PrecioCobrado`).

## Tu tarea

Crea un trigger llamado exactamente `trg_registrarHistoricoPrecio` que cumpla con las reglas de arriba y registre automáticamente el historial de precios.

## Disparo del trigger

| Aspecto | Valor |
| --- | --- |
| Tabla | `JuegoMesa` |
| Momento y evento | `AFTER UPDATE` |
| Condición de disparo | Solo si `PrecioRenta` cambió de valor respecto al registro anterior |
| Tabla donde inserta | `HistoricoPrecio` |

**Columnas que inserta:**

| Columna | Origen | Descripción |
| --- | --- | --- |
| `IdJuegoMesa` | `inserted` / `deleted` | Identificador del juego de mesa cuyo precio cambió. |
| `PrecioAnterior` | `deleted` | Precio vigente antes de la actualización (`PrecioRenta`). |
| `PrecioNuevo` | `inserted` | Precio vigente después de la actualización (`PrecioRenta`). |
| `FechaCambio` | Valor por defecto (`DEFAULT`) | Fecha y hora de registro generada por la tabla (no se fuerza manualmente si tiene `DEFAULT`). |

## Criterios de aceptación

* [ ] El trigger se llama exactamente `trg_registrarHistoricoPrecio` y está definido como `AFTER UPDATE` sobre `JuegoMesa`.
* [ ] Solo inserta en `HistoricoPrecio` cuando `PrecioRenta` cambia de valor.
* [ ] No inserta nada si solo se actualizan otras columnas (como `Tema` o `Activo`) ni si el precio nuevo es igual al anterior.
* [ ] No actúa durante un `INSERT` (el alta inicial de un juego no genera histórico).
* [ ] Soporta actualizaciones de múltiples filas en un solo `UPDATE`, insertando una fila en `HistoricoPrecio` por cada juego modificado.
* [ ] No modifica `JuegoMesa` ni `Renta`, y no altera el `PrecioCobrado` de rentas ya registradas.

**Sugerencia** (no se califica): Une `inserted` con `deleted` por `IdJuegoMesa` y filtra `WHERE inserted.PrecioRenta <> deleted.PrecioRenta` (considerando nulos si aplica). No guardes una sola fila en variables, porque un `UPDATE` puede tocar varios juegos.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de juego de prueba con precio inicial 100.00 (000000)
EXEC usp_insertarJuegoMesa 'Juego de Prueba Trigger', 'Aventura', 60, 100.00;

-- Caso 1: Justo después del alta (esperado: 0 filas en HistoricoPrecio)
SELECT h.PrecioAnterior, h.PrecioNuevo
FROM HistoricoPrecio h
INNER JOIN JuegoMesa j ON j.IdJuegoMesa = h.IdJuegoMesa
WHERE j.NombreJuego = 'Juego de Prueba Trigger';

-- Caso 2: Cambio de precio a 125.00 con usp_actualizarPrecioJuegoMesa (esperado: 1 fila 100.00 -> 125.00)
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Trigger', 125.00;
SELECT h.PrecioAnterior, h.PrecioNuevo
FROM HistoricoPrecio h
INNER JOIN JuegoMesa j ON j.IdJuegoMesa = h.IdJuegoMesa
WHERE j.NombreJuego = 'Juego de Prueba Trigger';

-- Caso 3: Cambio solo de Tema (esperado: sigue teniendo 1 fila)
UPDATE <TuTablaDeJuegos>
SET <ColumnaTema> = 'Estrategia'
WHERE <ColumnaNombre> = 'Juego de Prueba Trigger';
SELECT h.PrecioAnterior, h.PrecioNuevo
FROM HistoricoPrecio h
INNER JOIN JuegoMesa j ON j.IdJuegoMesa = h.IdJuegoMesa
WHERE j.NombreJuego = 'Juego de Prueba Trigger';

-- Caso 4: Intento de actualizar al mismo precio 125.00 -> ErrCodigo 000005 (esperado: sigue teniendo 1 fila)
EXEC usp_actualizarPrecioJuegoMesa 'Juego de Prueba Trigger', 125.00;
SELECT h.PrecioAnterior, h.PrecioNuevo
FROM HistoricoPrecio h
INNER JOIN JuegoMesa j ON j.IdJuegoMesa = h.IdJuegoMesa
WHERE j.NombreJuego = 'Juego de Prueba Trigger';

```

| Caso | Resultado esperado |
| --- | --- |
| Preparación. Alta de `Juego de Prueba Trigger` | Éxito (`ErrCodigo = '000000'`). |
| 1. Histórico justo después del alta | 0 filas. |
| 2. Tras `usp_actualizarPrecioJuegoMesa` a `125.00` | `ErrCodigo = '000000'`; 1 fila con `PrecioAnterior = 100.00` y `PrecioNuevo = 125.00`. |
| 3. Tras actualizar solo el tema a `'Estrategia'` | Sigue teniendo 1 fila (`100.00` -> `125.00`). |
| 4. Tras intentar poner el mismo precio `125.00` | `ErrCodigo = '000005'` (`'El precio nuevo es igual al precio actual.'`); sigue teniendo 1 fila (`100.00` -> `125.00`). |
