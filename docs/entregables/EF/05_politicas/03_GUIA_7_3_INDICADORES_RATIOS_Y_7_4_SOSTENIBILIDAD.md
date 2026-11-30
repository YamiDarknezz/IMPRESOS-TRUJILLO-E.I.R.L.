# Guía 7.3 y 7.4 — Indicadores/Ratios vs. Business Case y Reflexión de Sostenibilidad

**Referencia en clase (`21/11`):** `[00:37:50–00:44:25]`

---

## 1. Sección `7.3`: Uso de Indicadores y Ratios (Comparación con Línea Base)

### Qué pidió el docente (`[00:38:00–00:39:40]`):
La tabla comparativa de `7.3` debe presentar lado a lado, por cada indicador definido desde el origen del proyecto:
1. **Antes (`Pretest`):** valor de línea base medido antes del sistema.
2. **Meta:** el valor comprometido originalmente en el **Business Case** (el profe enfatizó revisar que **coincida exactamente** con el Business Case, no metas inventadas a última hora).
3. **Después (`Postest`):** el valor real logrado con el sistema en operación.
4. **Diferencia porcentual (`%`):** variación cuantitativa entre el *Antes* y el *Después*.

### Diagnóstico actual en nuestro `EF.docx`:
* **Lo que SÍ cumple muy bien:** nuestra **`Tabla 20-B` en `7.3`** ya tiene exactamente esas columnas (`Indicador / Ratio | Línea base (Antes) | Meta comprometida | Resultado en producción (Después) | Variación / Ratio`) con datos reales auditados (`VD-1`, `VD-2`, `VD-3`, `VD-4`, `VI-5`, `SUS` y `EVM`).
* **Verificación obligatoria antes de entregar:** confirmar 1 a 1 que la columna `Meta comprometida` en `Tabla 20-B` coincida al 100 % con la tabla de metas del [business_case.pdf](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/02_Portafolio_Capstone_S1_a_S13/SEM01/business_case.pdf) (`< 5.00 min`, `>= 85.0%`, `0.0%`, `>= 90.0%`, `MAE <= 6.0`, `SUS >= 80.0`).
* **OJO — Error detectado en `Tabla 20-A` (Sección `6.4`, no en `7.3`, pero urgente corregir):**
  * Al auditar `EF.docx` (`T[27]`), las filas **`VI-3` (*Cobertura analítica BI*)** y **`VI-4` (*Cobertura predictiva IA*)** todavía conservan textos antiguos de candado/descuadres en las columnas *Estado Inicial*, *Estado Final* e *Interpretación* (`0.0% de candados...` y `35.5% de días con descuadres...`), mientras que su columna de *Métrica Cuantitativa* ya habla de `/bi`, `/finanzas` e `/ia`. Conviene alinear esas dos filas de `Tabla 20-A` antes del envío final.

---

## 2. Sección `7.4`: Análisis de Sostenibilidad (Reflexión sobre Presupuesto y Escenarios)

### Qué pidió el docente (`[00:39:45–00:44:25]`):
El profesor dio un giro clave sobre cómo redactar **`7.4`**: no debe ser solo un listado optimista ("todo está en código abierto y funciona"), sino una **reflexión autocrítica derivada directamente del presupuesto y de los 3 escenarios del flujo de caja**:

1. **Autoevaluación de recursos y costos:**
   * Preguntarse honestamente después de haber cerrado todo el proyecto:
     * ¿Se sobrestimaron horas, materiales, equipamiento o gastos en el presupuesto (`S/ 5,100.00` planificados vs. `S/ 4,815.00` reales, diferencia `CV = +S/ 285.00`)?
     * ¿Alguna tecnología, hosting o enfoque pudo haberse resuelto de manera aún más económica sin perder calidad, o al contrario, faltó asignar presupuesto a algún rubro crítico (p. ej. capacitación continua, soporte post-cierre o registro en campo de insumos/rollos)?
     * ¿Hubo recursos/horas del equipo subutilizados o sobrecargados en ciertas fases EDT?
2. **Qué se puede manejar, reducir o controlar para garantizar sostenibilidad:**
   * Explicar concretamente qué partidas de costo recurrente (mantenimiento, VPS, tiempo técnico, actualizaciones funcionales) pueden **optimizarse o mantenerse bajo control** para que la operación no dependa de inyecciones de dinero impropias.
3. **Por qué los números predisponen hacia uno u otro escenario (`[00:42:33–00:44:19]`):**
   * Analizar cómo el presupuesto de Año 0 y los costos de mantenimiento/funcionalidades construidos en la plantilla de `7.1` **marcan una predisposición** hacia el escenario *Pesimista*, *Probable* u *Optimista* (por ejemplo, mantener CapEx de hardware en `S/ 0.00` reutilizando las 6 PCs existentes y usar stack open-source reduce el umbral de inversión y evita caer en un escenario pesimista por sobrecostos de licencias, mientras que concentrar las mejoras futuras en módulos específicos evita inflar gastos administrativos).

### Cómo complementar nuestra `7.4` actual:
* Mantener las 4 dimensiones actuales (técnica, operativa, financiera, ambiental) y **agregar una subsección/análisis central de reflexión económica-presupuestal**: explicando las eficiencias logradas (`-5.59%` bajo presupuesto en `AC = S/ 4,815.00`, amortización de `3` laptops y VPS propio Oracle Cloud) y qué variables operativas/comerciales deben controlarse en 2027–2028 para permanecer en el escenario **Probable/Optimista** y no derivar al **Pesimista**.
