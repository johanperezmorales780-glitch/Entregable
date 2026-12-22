# Organización del entregable — PIA Base de Datos II (`DadoDoradoDB`)

## 1. ENTREGABLES

Debes preparar **3 archivos** para tu entrega final (usando como ejemplo `ApellidoNombre` y `Matricula`, por ejemplo `PerezMoralesJohan_20260001`):

1. **`PerezMoralesJohan_20260001_Reporte_DadoDoradoDB.pdf`**
   - Documento técnico formal con la estructura solicitada (Portada, modelo relacional, descripción, planes de instalación y reversa, decisiones de diseño y documentación de los 11 objetos programados).
2. **`PerezMoralesJohan_20260001_Instalacion_DadoDoradoDB.zip`**
   - Paquete comprimido (sin carpetas internas) con todos los scripts `.sql` numerados para crear la base de datos, tablas, datos iniciales y objetos programados en orden.
3. **`PerezMoralesJohan_20260001_Reversa_DadoDoradoDB.zip`**
   - Paquete comprimido (sin carpetas internas) con los scripts `.sql` para revertir la instalación de forma limpia y segura.

---

## 2. PAQUETE DE INSTALACIÓN

Ejecuta los scripts en este orden estricto de dependencia:

1. `01-create-database.sql`
2. `02-create-table-catalogo.sql` *(nombre genérico según tu deducción)*
3. `03-create-table-entidad-base.sql` *(nombre genérico según tu deducción)*
4. `04-create-table-hecho.sql` *(nombre genérico según tu deducción)*
5. `05-create-table-historico.sql` *(nombre genérico según tu deducción)*
6. `06-insert-catalogo.sql`
7. `07-insert-entidad-base.sql`
8. `08-insert-hecho.sql`
9. `09-usp_insertarCliente.sql`
10. `10-usp_darDeBajaCliente.sql`
11. `11-usp_insertarJuegoMesa.sql`
12. `12-usp_actualizarPrecioJuegoMesa.sql`
13. `13-usp_registrarRenta.sql`
14. `14-usp_obtenerRentasPorFecha.sql`
15. `15-ufn_totalCobradoJuegoMesa.sql`
16. `16-ufn_nivelCliente.sql`
17. `17-vw_DetalleRenta.sql`
18. `18-vw_ResumenJuegoMesa.sql`
19. `19-trg_registrarHistoricoPrecio.sql`

> **Regla de los scripts de objetos (09 a 19):** Cada archivo debe contener **únicamente la cabecera y el `CREATE` del objeto**. **No** incluyas `USE`, **no** incluyas `GO` y **no** incluyas casos de prueba dentro de esos archivos.

### Ejemplo de cabecera para scripts de objetos

```text
-- =============================================
-- Tema:        [Nombre del módulo o regla, ej. Gestión de clientes]
-- Descripción: [Qué hace el objeto en una o dos líneas]
-- Autor:       [ApellidoNombre - Matricula]
-- =============================================
```

---

## 3. PAQUETE DE REVERSA

1. **`01-drop-tables.sql`**
   - Elimina las tablas de `DadoDoradoDB` en **orden inverso de llaves foráneas** (primero tablas dependientes/hecho/histórico, al final catálogos o tablas base) para evitar conflictos de integridad referencial.
2. **`02-drop-database.sql`**
   - Elimina por completo la base de datos `DadoDoradoDB` una vez que ya no está en uso.

> **Nota importante en SSMS:** Antes de ejecutar `02-drop-database.sql` (o borrar `DadoDoradoDB`), **selecciona otra base de datos** (por ejemplo `master`) en la barra/contexto de SQL Server Management Studio; de lo contrario, SSMS bloqueará o fallará al intentar eliminar la base activa.

---

## 4. ORGANIZACIÓN DEL PDF

Usa exactamente estos títulos y este orden:

### Portada
- Qué escribir: Datos de la institución, materia (Base de Datos II), proyecto (PIA — *El Dado Dorado* / `DadoDoradoDB`), nombre completo, matrícula, grupo, tutor/profesor y fecha.
- Plantilla:
  - **Institución / Materia:** [Completar]
  - **Proyecto:** PIA — El Dado Dorado (`DadoDoradoDB`)
  - **Alumno:** [ApellidoNombre] | **Matrícula:** [Matricula]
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
| ... | ... | [Describir] |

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
| **Conocimientos** (3/2/1/0) | **3 pts:** Domina reglas de integridad, normalización, alcance de objetos y convenciones sin contradicciones. | **2 pts:** Comprende la base del modelo y objetos, con imprecisiones menores en justificaciones. | **1 pt:** Muestra confusiones conceptuales relevantes en diseño o reglas de negocio. | **0 pts:** No demuestra comprensión del caso ni del modelo. |
| **Habilidades** (5/4/3/0) | **5 pts:** Instalación limpia sin errores, todos los 11 objetos cumplen sus criterios de aceptación y reversa completa. | **4 pts:** Instalación funcional; algún detalle menor de forma o documentación no afecta la ejecución core. | **3 pts:** Errores de ejecución, orden o **al menos un criterio de aceptación que falla** en algún objeto. | **0 pts:** No instala, no ejecuta o carece de scripts funcionales. |
| **Actitudes/Valores** (2/1/0/0) | **2 pts:** Entrega puntual, respeta restricciones de datos, nombres exactos y estructura de archivos. | **1 pt:** Cumple la entrega con descuidos menores en empaquetado o nomenclatura. | **0 pts:** Ignora restricciones solicitadas o entrega incompleta/desordenada. | **0 pts:** No entrega. |

- **Qué te baja puntos en palabras simples:**
  - *Conocimientos:* Inventar reglas que contradicen el caso (por ejemplo, permitir descuentos de membresía o borrar clientes en vez de darlos de baja).
  - *Habilidades:* Que un script falle en orden, que falte el histórico automático o que **un solo criterio de aceptación falle en cualquiera de los 11 objetos** (eso ya te baja de nivel en Habilidades).
  - *Actitudes/Valores:* Usar nombres de archivo incorrectos, meter carpetas dentro del ZIP o incluir `USE`/`GO`/pruebas dentro de los scripts de objetos.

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
- [ ] ZIP creados **sin carpetas** internas (archivos directo en la raíz del ZIP)
- [ ] Nombres de archivo exactos con `ApellidoNombre` y `Matricula`

---

## 7. ORDEN DE TRABAJO RECOMENDADO

1. Leer el caso y fijar las reglas de negocio (incluido el cálculo dinámico del total de `Renta`).
2. Deducir entidades, relaciones, llaves y restricciones del modelo relacional.
3. Validar el diseño con tu tutor antes de escribir scripts masivos.
4. Preparar los scripts de creación de base de datos y tablas en orden de dependencia.
5. Preparar los scripts de inserción respetando todas las restricciones de datos iniciales.
6. Redactar los 11 objetos programados (cabecera + `CREATE`, sin `USE`, `GO` ni pruebas).
7. Armar el paquete de reversa y probar el ciclo completo: instalar -> probar -> revertir -> verificar borrado.
8. Redactar el PDF siguiendo exactamente los 7 apartados (Portada a 6) y revisar checklists.
9. Empaquetar los dos ZIP sin carpetas y verificar nombres finales.
