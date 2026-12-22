# Organización del entregable — PIA Base de Datos II (`DadoDoradoDB`)

## 1. ENTREGABLES

Debes preparar **3 archivos** para tu entrega final:

1. **`PIA_PerezMoralesJohanValente_2254047.pdf`**
   - Documento técnico formal con la estructura solicitada (Portada, modelo relacional, descripción, planes de instalación y reversa, decisiones de diseño y documentación de los 11 objetos programados).
2. **`Instalacion_PerezMoralesJohanValente_2254047.zip`**
   - Paquete comprimido (sin carpetas internas) con todos los scripts `.sql` numerados para crear la base de datos, las 5 tablas, los datos iniciales correspondientes y los 11 objetos programados en orden.
3. **`Reversa_PerezMoralesJohanValente_2254047.zip`**
   - Paquete comprimido (sin carpetas internas) con los scripts `.sql` para revertir la instalación de forma limpia y segura.

---

## 2. PAQUETE DE INSTALACIÓN

Ejecuta los scripts en este orden estricto de dependencia (son 5 tablas; la tabla del histórico de precios **no** lleva script de `INSERT` porque arranca vacía, por lo que solo van 4 scripts de carga inicial):

1. `01-create-database.sql`
2. `02-create-table-...sql`
3. `03-create-table-...sql`
4. `04-create-table-...sql`
5. `05-create-table-...sql`
6. `06-create-table-...sql`
7. `07-insert-...sql`
8. `08-insert-...sql`
9. `09-insert-...sql`
10. `10-insert-...sql`
11. `11-usp_insertarCliente.sql`
12. `12-usp_darDeBajaCliente.sql`
13. `13-usp_insertarJuegoMesa.sql`
14. `14-usp_actualizarPrecioJuegoMesa.sql`
15. `15-usp_registrarRenta.sql`
16. `16-usp_obtenerRentasPorFecha.sql`
17. `17-ufn_totalCobradoJuegoMesa.sql`
18. `18-ufn_nivelCliente.sql`
19. `19-vw_DetalleRenta.sql`
20. `20-vw_ResumenJuegoMesa.sql`
21. `21-trg_registrarHistoricoPrecio.sql`

> **Regla de los scripts de objetos (11 a 21):** Cada archivo debe contener **únicamente la cabecera y el `CREATE` del objeto**. **No** incluyas `USE`, **no** incluyas `GO` y **no** incluyas casos de prueba dentro de esos archivos.

### Ejemplo de cabecera para scripts de objetos

```text
-- Tema:        PIA - DadoDoradoDB
-- Descripción: Procedimiento usp_insertarCliente
-- Autor:       Perez Morales Johan Valente (2254047)
```

---

## 3. PAQUETE DE REVERSA

1. **`01-drop-tables.sql`**
   - Elimina las 5 tablas de `DadoDoradoDB` en **orden inverso de llaves foráneas** (primero tablas dependientes/hecho/histórico, al final catálogos o tablas base) para evitar conflictos de integridad referencial.
2. **`02-drop-database.sql`**
   - Elimina por completo la base de datos `DadoDoradoDB` una vez que ya no está en uso.

> **Nota importante en SSMS:** Antes de ejecutar `02-drop-database.sql` (o borrar `DadoDoradoDB`), **selecciona otra base de datos** (por ejemplo `master`) en SQL Server Management Studio; de lo contrario, SSMS bloqueará o fallará al intentar eliminar la base activa.

---

## 4. ORGANIZACIÓN DEL PDF

Usa exactamente estos títulos y este orden en `PIA_PerezMoralesJohanValente_2254047.pdf`:

### Portada
- Qué escribir: Datos de la institución, materia (Base de Datos II), proyecto (PIA — *El Dado Dorado* / `DadoDoradoDB`), nombre completo, matrícula, grupo, tutor/profesor y fecha.
- Plantilla:
  - **Institución / Materia:** [Completar]
  - **Proyecto:** PIA — El Dado Dorado (`DadoDoradoDB`)
  - **Alumno:** Perez Morales Johan Valente | **Matrícula:** 2254047
  - **Fecha:** [AAAA-MM-DD]

### 1. Modelo relacional
- Qué escribir: Diagrama limpio de tu modelo deducido (entidades, relaciones, cardinalidades y llaves), sin pegarlo como código crudo ilegible.
- Plantilla: `[Insertar diagrama del modelo relacional de DadoDoradoDB]` + leyenda breve de cardinalidades.

### 2. Descripción del negocio y de la base de datos
- Qué escribir: Resumen operativo de *El Dado Dorado*, alcance de `DadoDoradoDB`, reglas de baja lógica, manejo de precios vigentes vs. cobrados y cumplimiento de restricciones de datos iniciales.
- Plantilla: Párrafo de contexto (máx. 10 líneas) + viñetas de alcances y exclusiones.

### 3. Plan de instalación
- Qué escribir: Tabla con el orden exacto de ejecución del paquete de instalación.

| Orden | Script | Qué hace |
| :---: | :--- | :--- |
| 1 | `01-create-database.sql` | [Describir] |
| 2 | `02-create-table-...sql` | [Describir] |
| 3 | `03-create-table-...sql` | [Describir] |
| 4 | `04-create-table-...sql` | [Describir] |
| 5 | `05-create-table-...sql` | [Describir] |
| 6 | `06-create-table-...sql` | [Describir] |
| 7 | `07-insert-...sql` | [Describir] |
| 8 | `08-insert-...sql` | [Describir] |
| 9 | `09-insert-...sql` | [Describir] |
| 10 | `10-insert-...sql` | [Describir] |
| 11 | `11-usp_insertarCliente.sql` | [Describir] |
| 12 | `12-usp_darDeBajaCliente.sql` | [Describir] |
| 13 | `13-usp_insertarJuegoMesa.sql` | [Describir] |
| 14 | `14-usp_actualizarPrecioJuegoMesa.sql` | [Describir] |
| 15 | `15-usp_registrarRenta.sql` | [Describir] |
| 16 | `16-usp_obtenerRentasPorFecha.sql` | [Describir] |
| 17 | `17-ufn_totalCobradoJuegoMesa.sql` | [Describir] |
| 18 | `18-ufn_nivelCliente.sql` | [Describir] |
| 19 | `19-vw_DetalleRenta.sql` | [Describir] |
| 20 | `20-vw_ResumenJuegoMesa.sql` | [Describir] |
| 21 | `21-trg_registrarHistoricoPrecio.sql` | [Describir] |

### 4. Plan de reversa
- Qué escribir: Tabla con los scripts de reversa y la advertencia de contexto en SSMS.

| Orden | Script | Qué hace |
| :---: | :--- | :--- |
| 1 | `01-drop-tables.sql` | [Describir] |
| 2 | `02-drop-database.sql` | [Describir] |

### 5. Decisiones de diseño
- Qué escribir: Justificación técnica **por cada tabla** que hayas deducido.
- Preguntas que debes responder por cada tabla:
  - ¿Por qué existe esta tabla y qué representa en el negocio?
  - ¿Cuál es su llave primaria y por qué se eligió ese tipo?
  - ¿Qué llaves foráneas tiene y qué regla de integridad protege?
  - ¿Qué restricciones (`UNIQUE`, `CHECK`, `DEFAULT`) evitan datos inválidos?
  - ¿Cómo se maneja su baja lógica (`Activo`) o su carácter histórico?

### 6. Objetos programados
- Qué escribir: Ficha documental **por cada uno de los 11 objetos** en el orden oficial.
- Preguntas que debes responder por cada objeto:
  - ¿Cuál es su propósito exacto dentro de `DadoDoradoDB`?
  - ¿Qué parámetros recibe (si aplica) y de qué tipo?
  - ¿Qué validaciones o guard clauses ejecuta y qué códigos/mensajes devuelve?
  - ¿Qué tablas lee o modifica y qué columnas/valores regresa?
  - ¿Qué criterios de aceptación cumple y qué evidencia arrojó su prueba en instalación limpia?

---

## 5. RÚBRICA

| Criterio | Evidencia completa | Evidencia suficiente | Evidencia débil | Sin evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **Conocimientos** (3/2/1/0) | **3 pts:** Explica qué hace **y por qué** cada tabla y cada objeto. | **2 pts:** Explica qué hace, pero no por qué. | **1 pt:** Explicación escasa o que no coincide con el código. | **0 pts:** No entregó. |
| **Habilidades** (5/4/3/0) | **5 pts:** La instalación se ejecuta tal cual y los 11 objetos cumplen todos sus criterios de aceptación. | **4 pts:** La instalación se ejecuta tal cual, pero algún objeto no cumple todos sus criterios o no se crea. | **3 pts:** Se crean menos de 6 de los 11 objetos, o la instalación no se ejecuta tal cual. | **0 pts:** No entregó. |
| **Actitudes/Valores** (2/1/0/0) | **2 pts:** Entrega a tiempo y con la forma pedida. | **1 pt:** Cumple la forma solo en parte. | **0 pts:** No cumple la forma pedida. | **0 pts:** No entregó. |

- **Aclaración clave en Habilidades:** Basta que **un solo criterio de aceptación de un solo objeto falle** para bajar de **Evidencia completa (5 pts)** a **Evidencia suficiente (4 pts)**, no a evidencia débil.
- **Qué te baja puntos en palabras simples:**
  - *Conocimientos:* Limitarse a describir el `CREATE` o las columnas sin justificar el porqué de las decisiones, o dar explicaciones que no coinciden con lo programado.
  - *Habilidades:* Que falle un criterio en algún objeto, que falte crear algún objeto o que el paquete no corra tal cual en instalación limpia.
  - *Actitudes/Valores:* Entregar tarde, usar nombres de archivos incorrectos, incluir carpetas dentro del ZIP o poner `USE`/`GO`/pruebas dentro de los scripts de objetos.

---

## 6. CONVENCIONES Y FORMA

### Checklist de convenciones
- [ ] Palabras reservadas en **MAYÚSCULAS**
- [ ] Tablas y columnas en **PascalCase** y en **singular**
- [ ] Identificadores con prefijo `id`
- [ ] Nombres con prefijos `usp_`, `ufn_`, `vw_` y `trg_` según corresponda
- [ ] `SELECT` y `FROM` en líneas separadas
- [ ] Máximo 5 campos por renglón
- [ ] `INSERT` siempre con lista explícita de columnas
- [ ] Vistas **sin** `ORDER BY`
- [ ] Sin `GO` en los scripts de objetos

### Checklist antes de entregar
- [ ] Archivos guardados en **UTF-8**
- [ ] Instalación limpia ejecutada de principio a fin sin errores
- [ ] Casos de prueba corridos y documentados
- [ ] Reversa ejecutada y confirmado que `DadoDoradoDB` desaparece
- [ ] `Instalacion_PerezMoralesJohanValente_2254047.zip` y `Reversa_PerezMoralesJohanValente_2254047.zip` creados **sin carpetas** internas
- [ ] Nombres exactos: `PIA_PerezMoralesJohanValente_2254047.pdf`, `Instalacion_PerezMoralesJohanValente_2254047.zip` y `Reversa_PerezMoralesJohanValente_2254047.zip`

---

## 7. ORDEN DE TRABAJO RECOMENDADO

1. Leer el caso y fijar las reglas de negocio (incluido el cálculo dinámico del total de `Renta`).
2. Deducir las 5 tablas, relaciones, llaves y restricciones del modelo relacional.
3. Validar el diseño con tu tutor antes de escribir scripts masivos.
4. Preparar `01-create-database.sql` y los 5 scripts `NN-create-table-...sql` en orden de dependencia.
5. Preparar los 4 scripts `NN-insert-...sql` (sin insertar en la tabla histórica, que arranca vacía).
6. Redactar los 11 objetos programados (cabecera sin `=====` + `CREATE`, sin `USE`, `GO` ni pruebas).
7. Armar el paquete de reversa y probar el ciclo completo: instalar -> probar -> revertir -> verificar borrado.
8. Redactar `PIA_PerezMoralesJohanValente_2254047.pdf` siguiendo exactamente Portada y apartados 1 a 6, y revisar checklists.
9. Empaquetar los dos ZIP sin carpetas y verificar los nombres finales.
