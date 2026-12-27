# DadoDorado — Objeto 09 de 11: `vw_DetalleRenta`

**Alumno:** Francis
**Objeto a crear:** Vista `vw_DetalleRenta`

---

## Historia de usuario

**Como** administrador de la ludoteca *El Dado Dorado*, **quiero** consultar una vista consolidada de las rentas con los datos del cliente, su membresía y el juego rentado, **para** revisar el historial completo y el total calculado sin repetir `JOIN` ni perder registros por bajas lógicas.

## Contexto

En *El Dado Dorado*, `vw_DetalleRenta` expone una fila por cada renta registrada reuniendo información de cliente, membresía y juego sin necesidad de armar los `JOIN` manualmente. Es un historial de solo lectura que no filtra por `Activo`—por lo que incluye rentas de clientes o juegos inactivos—, calcula `TotalCalculado` como `Cantidad * PrecioCobrado` (nunca almacenado en tabla) y muestra el nombre de la membresía únicamente como clasificación sin aplicar descuentos ni modificar datos.

## Tu tarea

Crea una vista llamada exactamente `vw_DetalleRenta` que reúna las reglas de arriba y devuelva el detalle completo de cada renta.

## Columnas de la vista

| Columna | Origen | Descripción |
| --- | --- | --- |
| `IdRenta` | `Renta` | Identificador único de la renta. |
| `NombreCliente` | `Cliente` | Nombre del cliente que realizó la renta. |
| `CorreoCliente` | `Cliente` | Correo electrónico del cliente. |
| `NombreMembresia` | `Membresia` | Nombre de la membresía asignada al cliente (solo clasificación, sin descuento). |
| `NombreJuego` | `JuegoMesa` | Nombre del juego de mesa rentado. |
| `Tema` | `JuegoMesa` | Temática o categoría del juego de mesa. |
| `Cantidad` | `Renta` | Cantidad de unidades rentadas. |
| `PrecioCobrado` | `Renta` | Precio unitario cobrado al momento de registrar la renta. |
| `TotalCalculado` | Calculado (`Renta`) | Importe calculado como `Cantidad * PrecioCobrado`, sin descuentos ni ajustes. |
| `FechaRenta` | `Renta` | Fecha y hora de registro de la renta. |

## Criterios de aceptación

* [ ] La vista se llama exactamente `vw_DetalleRenta`.
* [ ] Regresa las 10 columnas exactas en el orden indicado (`IdRenta`, `NombreCliente`, `CorreoCliente`, `NombreMembresia`, `NombreJuego`, `Tema`, `Cantidad`, `PrecioCobrado`, `TotalCalculado`, `FechaRenta`).
* [ ] Devuelve una fila por cada renta registrada mediante la unión de `Renta` con `Cliente`, `Membresia` y `JuegoMesa`.
* [ ] No filtra por `Activo`, conservando en el historial las rentas de clientes o juegos dados de baja lógica.
* [ ] `TotalCalculado` se calcula como `Cantidad * PrecioCobrado` sin aplicar descuentos por membresía ni almacenarse en tabla.
* [ ] Es de solo lectura: no inserta, no actualiza ni elimina filas en ninguna tabla.

**Sugerencia** (no se califica): Parte de `Renta` y une con `INNER JOIN` a `Cliente`, de `Cliente` a `Membresia`, y a `JuegoMesa`. No pongas `WHERE`.

## Casos de prueba

Parten de una instalación limpia con los datos iniciales ya cargados (sin afirmar totales globales de filas). Ejecútalos en orden.

```sql
-- Preparación: Alta de cliente, juego y renta de prueba (000000)
EXEC usp_insertarCliente 'Cliente Detalle', 'detalle.renta@correo.com', 'Estratega';
EXEC usp_insertarJuegoMesa 'Juego de Prueba Detalle', 'Misterio', 90, 120.00;
EXEC usp_registrarRenta 'detalle.renta@correo.com', 'Juego de Prueba Detalle', 3;

-- Caso 1: Consulta inicial filtrando por correo (esperado: 1 fila con TotalCalculado 360.00)
SELECT *
FROM vw_DetalleRenta
WHERE CorreoCliente = 'detalle.renta@correo.com';

-- Caso 2: Baja lógica del cliente y reconsulta (esperado: la misma fila sigue apareciendo igual)
EXEC usp_darDeBajaCliente @CorreoCliente = 'detalle.renta@correo.com';
SELECT *
FROM vw_DetalleRenta
WHERE CorreoCliente = 'detalle.renta@correo.com';

```

| Caso | Resultado esperado |
| --- | --- |
| Preparación. Alta de cliente, juego y renta de prueba | Éxito (`ErrCodigo = '000000'`) en cada `EXEC` previo. |
| 1. Consulta inicial (`detalle.renta@correo.com`) | 1 fila con `NombreMembresia = 'Estratega'`, `NombreJuego = 'Juego de Prueba Detalle'`, `Tema = 'Misterio'`, `Cantidad = 3`, `PrecioCobrado = 120.00` y `TotalCalculado = 360.00`. |
| 2. Tras baja lógica con `usp_darDeBajaCliente` | Misma 1 fila intacta (mismos datos, `PrecioCobrado = 120.00` y `TotalCalculado = 360.00`). |
