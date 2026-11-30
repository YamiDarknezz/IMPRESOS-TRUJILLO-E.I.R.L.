# Resumen General — Clase del 21/11 y Brechas Actuales del Informe EF

**Fuente analizada:** [Clase_21-11_transcripcion.txt](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/Clase_21-11_transcripcion.txt) (`58:59`, Semanas 14–16 Capstone Project UPN)  
**Documento contrastado:** [2026-2_ISC-Informe_Proyecto Final_CAPST_EF.docx](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/2026-2_ISC-Informe_Proyecto%20Final_CAPST_EF.docx)

---

## 1. Dinámica de Semanas 15 y 16 (Evaluación Final)

* **Semana 15 (`[00:00:02–00:06:18]`):** concentra **4 puntos** combinados (descarga de evidencias de las semanas 14–15 para no saturar la sesión final) y evalúa mediante **Juego de Roles**:
  * **Comunicación**
  * **Indagación**
  * **Investigación**
  * Competencias que quedaron sin evidenciar en la **T2** (en T2 solo se cubrieron dos competencias).
* **Semana 16 (Evaluación Final — EF):** entrega del **portafolio completo** (incluyendo evidencias nuevas no medidas en T2), presentación/sustentación final e **Informe Final** completo (con revisión previa de **Turnitin: similitud + reporte IA**).

---

## 2. Mapa rápido de brechas: Qué pidió el docente el 21/11 vs. qué tiene hoy nuestro `EF.docx`

| Sección | Qué exige el docente (Clase 21/11) | Qué tiene hoy `EF.docx` | Estado / Acción requerida |
|---|---|---|---|
| **7.1 Viabilidad Técnica y Tecnológica** | Descripción de los **3 escenarios** (`Pesimista`, `Probable`, `Optimista`) de la **plantilla oficial de Flujo de Caja a 5 años**, explicando el cálculo técnico y sostenibilidad tecnológica a 5 años. | Solo describe VPS, 6 PCs, PostgreSQL y CI/CD (`774`/`824` pruebas). **No incluye** los 3 escenarios ni el flujo a 5 años. | **Completar / Alinear:** Conseguir/llenar la plantilla Excel del profesor y describir en `7.1` cómo se armaron los 3 escenarios. |
| **7.2 Beneficio Económico y ROI** | **Interpretación económica por cada uno de los 3 escenarios** (`Pesimista`, `Probable`, `Optimista`), analizando **VAN** (recuperación real, no solo `> 0` teórico), **TIR** vs. tasa de préstamo bancario a 5 años, y **B/C** con margen holgado frente a error. | Reporta ejecución EVM (`PV S/ 5,100 / AC S/ 4,815`) e impactos BD reales, y afirma explícitamente *«no fabricar VAN o TIR sobre flujos futuros»*. | **Ajustar:** El docente **sí pide** simular `VAN`, `TIR` y `B/C` con su plantilla de flujo de caja a 5 años (manteniendo transparencia de que son escenarios proyectados sobre costos reales). |
| **7.3 Indicadores y Ratios** | Tabla comparativa con: **Antes (Pretest)**, **Meta** (trazada al Business Case), **Después (Postest)** y **Diferencia porcentual (%)**. | **`Tabla 20-B` casi lista y bien estructurada** (`Línea base`, `Meta comprometida`, `Resultado`, `Variación %`). **Ojo adicional:** en `Tabla 20-A` (`6.4`), filas `VI-3` y `VI-4` aún muestran textos cruzados de candado/caja en columnas 2, 3 y 5. | **Verificación + Microajuste:** Confirmar coincidencia 100 % de metas con `Business Case` (`VD-1..4`, `VI-5`) y corregir texto desfasado en `Tabla 20-A` (`VI-3`/`VI-4`). |
| **7.4 Sostenibilidad** | **Reflexión crítica** nacida del presupuesto y los 3 escenarios: detectar excesos o faltantes (materiales, equipos, tecnologías más baratas, personal) y qué puede **manejarse, reducirse o controlarse** para sostener el proyecto. | Tiene 4 puntos generales (técnica, operativa, financiera, ambiental), sin autocrítica de excesos/faltantes ni por qué los escenarios tienden a pesimista/probable/optimista. | **Enriquecer:** Agregar análisis autocrítico directo ligado al presupuesto (`S/ 5,100 / AC S/ 4,815`) y tendencia de los 3 escenarios. |
| **9.1 Matriz Ética (`Tabla 24`)** | Columna 1 basada en responsabilidades reales del **Código de Ética del CIP** (Colegio de Ingenieros del Perú); col. 2 = riesgo posible en el proyecto; col. 3 = efecto; col. 4 = control/remedio. | Tiene 5 filas útiles, pero redactadas como responsabilidades generales **sin citar principios/artículos del Código de Ética del CIP**. | **Actualizar `Tabla 24`:** Anclar la columna 1 al Código de Ética del CIP. |
| **9.2 Compromiso Ético Personal** | **Declaración jurada INDIVIDUAL y FIRMADA** (las 3 distintas), en **3 partes**: (1) Presentación, (2) Principios éticos y cómo los cumplirá, (3) A qué reglamento se somete. Se redacta, firma, escanea y coloca (o firma directa en el doc). | Tiene 3 párrafos distintos (`P[524]–P[526]`), pero **sin cláusula explícita de sometimiento a reglamento** ni **espacio/escaneo de firma individual**. | **Completar:** Reestructurar los 3 textos en las 3 partes exactas e incorporar firma individual de Gerardo, Estibb y Diego. |
| **9.3 Importancia Ética Profesional** | **Individual** (1 por integrante), **sin firma**, explicando **en qué consecuencias** incurriría el futuro ingeniero si no ejerce éticamente. | Tiene 3 reflexiones distintas sin firma (`P[529]–P[531]`). | **Ajuste menor:** Reforzar explícitamente en cada una las consecuencias concretas (disciplinarias, legales, civiles/penales, reputacionales) de no actuar éticamente. |
| **9.4 Uso Responsable de IA** | Declaración bajo reglamento UPN para **cruce con Turnitin** (*Reporte de Similitud* + *Reporte de IA*): declarar claramente qué se hizo con IA (y prompts) para sustentar originalidad. | Declara código/pruebas/auditoría Python con 4 prompts, pero aún **no explicita apoyo de redacción/edición documental** ni posibles anexos de evidencia. | **Ampliar con honestidad:** Declarar todo uso supervisado (tanto código/pruebas como apoyo de estilo, tablas y coherencia documental) alineado al informe Turnitin. |

---

## 3. Guías detalladas en esta carpeta

1. [01_GUIA_7_1_VIABILIDAD_FLUJO_CAJA_3_ESCENARIOS.md](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/01_GUIA_7_1_VIABILIDAD_FLUJO_CAJA_3_ESCENARIOS.md) — Plantilla de Flujo de Caja a 5 años, 3 escenarios, precio por competencia, oportunidades y cálculo de mantenimiento vs. nuevas funcionalidades.
2. [02_GUIA_7_2_BENEFICIO_ECONOMICO_VAN_TIR_BC.md](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/02_GUIA_7_2_BENEFICIO_ECONOMICO_VAN_TIR_BC.md) — Interpretación real de VAN, TIR vs. tasa bancaria y Beneficio/Costo por escenario.
3. [03_GUIA_7_3_INDICADORES_RATIOS_Y_7_4_SOSTENIBILIDAD.md](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/03_GUIA_7_3_INDICADORES_RATIOS_Y_7_4_SOSTENIBILIDAD.md) — Reglas de comparación en `7.3`, error detectado en `Tabla 20-A` y reflexión presupuestal para `7.4`.
4. [04_GUIA_CAP_IX_ETICA_CIP_DECLARACION_FIRMA.md](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/04_GUIA_CAP_IX_ETICA_CIP_DECLARACION_FIRMA.md) — Cómo armar `9.1` (Código CIP), `9.2` (declaración jurada firmada en 3 partes) y `9.3` (consecuencias profesionales).
5. [05_GUIA_9_4_DECLARACION_IA_Y_TURNITIN.md](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/05_politicas/05_GUIA_9_4_DECLARACION_IA_Y_TURNITIN.md) — Declaración de IA para el cruce obligatorio con Turnitin (Similitud + IA) y modelo listo para adaptar.
