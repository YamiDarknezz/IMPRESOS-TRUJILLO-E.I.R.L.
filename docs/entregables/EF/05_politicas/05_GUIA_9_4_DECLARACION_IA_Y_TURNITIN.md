# Guía 9.4 — Uso Responsable de Inteligencia Artificial y Cruce con Turnitin

**Referencia en clase (`21/11`):** `[00:52:20–00:58:59]`

---

## 1. Por qué es crítico este apartado (Cruce con Turnitin)

El docente explicó exactamente cómo auditará la UPN la originalidad del Informe Final:
1. El documento final pasa por el sistema **Turnitin**, el cual emite **dos reportes independientes**:
   * **Reporte de Similitud:** evalúa coincidencia textual frente a otras fuentes, citas y bibliografía (regulado por correcta citación APA 7).
   * **Reporte de Inteligencia Artificial (IA):** estima qué proporción de texto del informe muestra patrones de redacción generados por agentes/asistentes de IA.
2. Existe un **Reglamento UPN de uso ético y responsable de IA** en actividades académicas (`SILABO.pdf`, Sem. 7). Ese reglamento **SÍ permite** utilizar herramientas de IA en determinadas tareas académicas, siempre que exista **declaración transparente**.
3. **Cómo evalúa el profesor la originalidad (`[00:56:xx–00:58:59]`):**
   * El docente realiza un **cruce** entre lo que **el sistema Turnitin reporta** y lo que **el equipo declara en la Sección `9.4`** (herramientas usadas, propósito, alcance, prompts empleados y validación humana).
   * Cuando existe **correspondencia** entre ambos, el trabajo se valida como original y éticamente íntegro; si Turnitin detecta asistencia en redacción o tablas y en `9.4` se ocultó o solo se habló de código, se pierde coherencia en el cruce.

---

## 2. Qué debe quedar cubierto en `9.4` (Separando Software vs. Informe)

Para evitar cualquier confusión ante el jurado y el filtro Turnitin, la declaración debe cubrir con transparencia dos frentes:

1. **Asistencia de IA durante el desarrollo del software y analítica (`Prompts técnicos`):**
   * Apoyo supervisado en generación de boilerplate/esquemas Pydantic, refactorización, pruebas unitarias (`pytest` en FastAPI y `Vitest` en Angular 21), scripts de consulta read-only sobre `impresos-db` y scripts de evaluación cronológica sin fuga del modelo `HistGradientBoostingRegressor`.
   * *Aclaración clave:* distinguir el uso de **asistentes generativos externos** durante el desarrollo frente al **módulo predictivo `HistGradientBoostingRegressor` (`VI-5`)** que forma parte del software entregado en producción.
2. **Asistencia de IA aplicada sobre el documento / informe final (`Prompts documentales`):**
   * Declarar transparentemente si se emplearon asistentes de IA bajo el reglamento UPN para:
     * **Revisión de estilo académico, ortotipografía y síntesis ejecutiva** (Resumen/Abstract y redacción formal en prosa), manteniendo **autoría intelectual plena**, lectura crítica y validación línea por línea de los autores.
     * **Verificación de consistencia matemática y normalización de tablas/anexos** mediante scripts en Python (`31` paquetes EDT = `S/ 5,100.00`, `1,032` órdenes, `52` cierres de caja, pruebas estadísticas en `SciPy`).
     * **Control de formato bibliográfico APA 7.ª edición** sobre fuentes primarias reales verificadas directamente por el equipo (tesis en repositorios y artículos DOI verificados).
3. **Qué NO se delegó ni se generó con IA (Regla de Oro de Autoría):**
   * Ninguna cifra de negocio, registro contable, monto en soles, captura de producción, acta de aceptación ni prueba estadística proviene de generación sintética: todo proviene de los archivos reales de la imprenta (`Ago–Sep`), `impresos-db` y ejecuciones verificables en `GitHub` / `VPS`.
   * Toda interpretación técnica, económica, decisiones de diseño arquitectónico y conclusiones finales son responsabilidad intelectual exclusiva de los tres autores.

---

## 3. Cómo ajustar `9.4` en nuestro `EF.docx` antes de pasar por Turnitin

* **Qué tenemos hoy (`P[532]–P[538]`):**
  * Ya declara código, pruebas, backtest IA y un prompt de *"auditoría documental y normalización de tablas"*, pero **todavía no explicita** el apoyo supervisado en **revisión/estructuración de redacción del documento y formato APA**, ni especifica qué herramientas concretas se utilizaron ni el procedimiento de revisión humana sobre el texto del informe.
* **Recomendación práctica para antes del envío final:**
  1. Agregar en `9.4` el detalle explícito de **herramientas declaradas**, **secciones/tareas asistidas en el propio informe** (mejora de cohesión textual, estructuración de tablas, verificación aritmética cruzada y revisión APA 7) y el **protocolo de validación humana** previo al envío a Turnitin.
  2. Si además cuentan con métricas reales exportadas (sesiones, fechas o bitácora de prompts usados), se pueden sintetizar en una mini tabla dentro de `9.4` (o conservar el respaldo en esta carpeta `05_politicas/`).
  3. **Antes de subir a Blackboard:** si tienen acceso a una pre-revisión de Turnitin o reescritura humana de párrafos muy estructurados, asegúrense de que la redacción propia (especialmente en Capítulos `I`, `II`, `VII`, `VIII` y `IX`) refleje voz auténtica del equipo y coincida plenamente con lo declarado en `9.4`.
