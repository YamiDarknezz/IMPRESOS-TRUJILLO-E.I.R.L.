# Guía 7.2 — Beneficio Económico y Retorno de Inversión (Interpretación de VAN, TIR y B/C)

**Referencia en clase (`21/11`):** `[00:26:20–00:37:50]`  
**¿Qué va exactamente en `7.2` según el profesor?**  
En `7.2` se redacta la **interpretación económica detallada de cada uno de los tres escenarios** (`Pesimista`, `Probable` y `Optimista`) calculados en la plantilla de flujo de caja de `7.1`. No basta copiar el número de Excel: el docente evalúa que sepamos **interpretar críticamente** los tres indicadores financieros (`VAN`, `TIR` y `B/C`).

---

## 1. Cómo interpretar cada indicador sin caer en errores teóricos

### A. Valor Actual Neto (`VAN`) (`[00:27:10–00:29:10]`)
* **Error que el profesor advierte:** decir mecánicamente *"como el VAN es mayor a cero, entonces el proyecto es viable"*.
* **Cómo debe interpretarse en `7.2`:**
  * El `VAN` trae los flujos futuros de ganancia al **valor de hoy (Año 0)** comparándolo contra la inversión (`S/ 5,100.00`).
  * Ejemplo del profe: si invertiste `S/ 1,000` (o `S/ 5,100`) y la suma descontada solo cubre una fracción o apenas supera `0` (por ejemplo un VAN positivo pero menor al monto que realmente compensa el esfuerzo/riesgo), **en teoría dice viable pero en la práctica la recuperación es débil o insuficiente**.
  * Por tanto, en cada escenario hay que explicar **cuánto dinero neto real en soles actuales** queda después de recuperar íntegramente los `S/ 5,100.00` invertidos en Año 0.

### B. Tasa Interna de Retorno (`TIR`) vs. Préstamo Bancario (`[00:29:17–00:30:35]`)
* **Regla práctica del profesor:** en lugar de complicarse con el cálculo abstracto de costo de capital (WACC/COK), se compara la **`TIR` del escenario contra la tasa de interés efectiva anual (`TEA`) que cobraría un banco o entidad financiera por prestar la inversión (`S/ 5,100.00`) a 5 años**.
* **Qué decir en cada escenario:**
  * Si **`TIR > tasa bancaria`**, el retorno del software supera al costo del financiamiento bancario y genera rentabilidad propia por encima de pedir un préstamo.
  * Si **`TIR < tasa bancaria`** (típico si ocurriera en un escenario **Pesimista**), financiar el desarrollo con deuda bancaria sería inviable porque el banco cobraría más interés del que el sistema rinde.
* **Dato necesario:** consultar la tasa referencial vigente de préstamo MYPE / capital de trabajo a 5 años de 1 o 2 entidades financieras en Perú (con fuente real verificable) para respaldar el umbral.

### C. Relación Beneficio / Costo (`B/C`) y «Colchón ante el Error» (`[00:30:35–00:33:15]`)
* **Error que el profesor advierte:** aceptar cualquier `B/C > 1` (o ganancia neta `> 0.1` sobre la inversión).
* **Regla crítica del docente:**
  * Como el flujo a 5 años usa **estimaciones** (precio frente a competencia y número de oportunidades futuras), un margen demasiado pequeño (ej. `B/C = 1.05` o margen `0.1`) **es sumamente frágil**: basta un pequeño error en las oportunidades conseguidas o una ligera baja de precio aceptada por el mercado para que el proyecto entre en pérdida.
  * Un proyecto financieramente defendible debe mostrar en los escenarios **Probable y Optimista** un **`B/C` suficientemente holgado** que otorgue **"colchón o margen de error"** ante desviaciones comerciales.
  * Y en el **Escenario Pesimista**, reconocer honestamente cuán estrecho o negativo queda el margen y qué lo provoca.

---

## 2. Alerta crítica sobre lo que dice hoy `7.2` en `EF.docx`

* Actualmente, nuestra sección `7.2` (`P[440]–P[444]`) contiene:
  1. Ejecución presupuestal EVM real (`PV = S/ 5,100.00`, `AC = S/ 4,815.00`, `CPI = 1.059`).
  2. Impactos operativos reales medidos en PostgreSQL hasta el `24/11/2026` (`S/ 35,593.20` protegidos en `VD-3`, `S/ 69,495.98` arqueados sin descuadres y `S/ 572.00` bloqueados en `VD-4`, `~269.8 h` liberadas en `VD-1`).
  3. Una postura de *"no fabricar indicadores sintéticos VAN o TIR sobre flujos futuros"*.
* **Por qué hay que ajustarlo antes de la entrega final:**
  * En la clase del `21/11` el docente **explicitamente exigió** que `7.1` y `7.2` usen su plantilla de Flujo de Caja a 5 años con **3 escenarios (`Pesimista`, `Probable`, `Optimista`)** e interpreten **`VAN`, `TIR` y `B/C`**.
  * **Solución recomendada (rigurosa y honesta):** **mantener intactos** nuestros logros reales auditados en `impresos-db` (como sustento del beneficio operativo interno en Impresos Trujillo) **y añadir** la evaluación formal de la plantilla del docente a 5 años (`Escenario Pesimista`, `Escenario Probable`, `Escenario Optimista` con `VAN`, `TIR` vs. tasa bancaria y `B/C`), dejando claramente explicado que se trata de una **simulación prospectiva de sostenibilidad comercial/replicabilidad** sobre la inversión real `S/ 5,100.00`. Así cumples 100 % la rúbrica del profe sin falsear datos reales de la imprenta.
