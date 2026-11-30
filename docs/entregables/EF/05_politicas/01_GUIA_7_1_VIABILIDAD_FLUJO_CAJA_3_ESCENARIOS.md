# Guía 7.1 — Análisis de Viabilidad Técnica y Tecnológica (Flujo de Caja y 3 Escenarios)

**Referencia en clase (`21/11`):** `[00:07:12–00:26:50]` y `[00:36:49–00:37:25]`  
**¿Qué va exactamente en `7.1` según el profesor?**  
En `7.1` no basta listar hardware y pruebas: debe presentarse la **descripción de los tres escenarios (`Pesimista`, `Probable` y `Optimista`)** construidos en la **plantilla oficial de Flujo de Caja**, justificando:
* **Viabilidad técnica:** cómo se construyeron técnicamente los flujos de cálculo (inversiones, ingresos, gastos operativos y administrativos a horizonte máximo de `5 años`).
* **Viabilidad tecnológica:** cómo la solución propuesta se sostiene, mantiene y actualiza tecnológicamente a lo largo de esos 5 años sin quedar obsoleta.

---

## 1. Reglas obligatorias de la Plantilla de Flujo de Caja del profesor

1. **Tres tablas separadas (obligatorio `[00:34:xx]`):**
   * No se acepta un solo flujo. Debes construir la tabla del flujo de caja **tres veces**:
     1. **Escenario Pesimista**
     2. **Escenario Probable**
     3. **Escenario Optimista**
2. **Horizonte temporal (`[00:10:36]`):**
   * Máximo permitido de recuperación: **`5 años`** (`Año 1` a `Año 5`), partiendo de **`Año 0`** (año de inversión). No extender a 6+ años.
3. **Año 0 — Inversión inicial (`[00:08:57–00:10:25]`):**
   * Es el **total presupuestado corregido y conciliado** (en nuestro proyecto, la celda amarilla consolidada de [Plantilla Costeo x Paq Trabajo_v3.xlsx](file:///c:/Users/Erick/Documents/Proyectos/Proyectos/CAP/docs/entregables/EF/02_Portafolio_Capstone_S1_a_S13/SEM05/Plantilla%20Costeo%20x%20Paq%20Trabajo_v3.xlsx) = **`S/ 5,100.00`** planificados — `RRHH S/ 3,384 + Equipos S/ 940 + Consumibles S/ 776`).
4. **Concepto correcto de «Oportunidades», no «Clientes» (`[00:11:45]` y `[00:14:59–00:17:32]`):**
   * En proyección comercial a 5 años **no se llama «clientes»**, sino **«oportunidades»** (potenciales imprentas/MYPE gráficas que aún no compran).
   * La cantidad de oportunidades anuales debe ser **realista y justificada por el esfuerzo comercial** (`[00:16:41]`): *"si a las justas consiguieron uno para el proyecto, no puedes poner que el próximo año consigues 100 clientes"*.
   * Sugerencia realista para MYPE gráfica local:
     * *Pesimista:* `1`–`2` oportunidades/año (renovación mínima o solo Impresos Trujillo + 1 taller cercano).
     * *Probable:* crecimiento gradual moderado (ej. `2, 3, 4, 5, 6` oportunidades o licencias/implementaciones acumuladas).
     * *Optimista:* expansión controlada en el sector gráfico regional (ej. `3, 5, 7, 9, 12`), manteniendo coherencia con la capacidad del equipo de 3 personas.
5. **Cómo fijar el «Precio del producto» (`[00:12:13–00:14:23]`):**
   * El precio **no se inventa ni se elige al azar**: debe salir de **comparar software equivalentes de la competencia** que ya evalúan en el mercado (p. ej. ERP/sistemas comerciales de imprenta/publicidad en Perú/Latam con suscripción anual o licencia equivalente).
   * Regla del profe: si un competidor equivalente cuesta ~$100 USD (~S/ 375–400), no puedes fijar tu precio en $1,000 porque ninguna oportunidad elegirá un producto diez veces más caro sin respaldo de marca. Debe ubicarse en un rango competitivo cercano al mercado.
6. **Depreciación vs. Revalorización anual del precio (`[00:18:33–00:26:00]`):**
   * El precio **no puede quedarse congelado los 5 años**.
   * Si en un escenario **no hay inversión en mejoras/actualizaciones**, la competencia renueva sus sistemas y tu software **se deprecia** (su precio de venta/valor debe bajar o no sostenerse, típico del **Escenario Pesimista**).
   * Si hay **gastos de actualización/nuevas funcionalidades**, el software **se revaloriza** y permite sostener o ajustar al alza el precio en años siguientes (**Escenarios Probable y Optimista**).
7. **De dónde salen los Gastos Operativos (Mantenimiento) y Administrativos (Nuevas Funcionalidades) (`[00:19:56–00:23:09]`):**
   * **Gastos de Mantenimiento (Operativos):** provienen de las **actividades rutinarias ya costeadas** en el proyecto (soporte VPS, backups, monitoreo, control de calidad/actualizaciones menores). En nuestro costeo EDT de `31` paquetes ya tenemos referencias reales (`EDT 5.2 SQA/CI S/ 120`, `EDT 6.1 Despliegue/VPS S/ 380`, mantenimiento VPS/dominio prorrateado `~S/ 60–150/mes` según dedicación).
   * **Gastos Administrativos / Nuevas Funcionalidades:** provienen de promediar el **costo de desarrollar nuevas funcionalidades/procesos** tomados de nuestro propio costeo EDT (`EDT 4.1 Módulo Transaccional = S/ 360.00`, `EDT 4.2 Cobros/Caja/BI = S/ 380.00`, `EDT 4.3 Módulo IA = S/ 120.00` → promedio aproximado **`S/ 286.67` por módulo/funcionalidad**).
   * En el **Escenario Pesimista**, el profesor admite una revalorización mínima o nula (entregar el sistema y casi no invertir en nuevas funcionalidades), lo cual explica justamente por qué su precio cae con los años.
8. **Utilidad bruta antes de impuestos (`[00:26:20]`):**
   * `Ingresos (Precio × Oportunidades) − (Gastos Operativos de Mantenimiento + Gastos Administrativos de Funcionalidades) = Flujo / Utilidad Bruta` (la plantilla no exige cálculo de impuestos porque el proyecto es tesis/académico, no empresa formal constituida para vender ERP).

---

## 2. Qué le falta hoy a nuestra sección `7.1` y qué necesito de ti para cerrarla

* **Estado actual en `EF.docx`:** `7.1` (`P[436]–P[439]`) solo sustenta arquitectura VPS/Docker, 6 PCs y `774`/`824` pruebas, pero **no menciona** la plantilla de flujo de caja a 5 años ni describe los **3 escenarios (`Pesimista`, `Probable`, `Optimista`)**.
* **Qué nos falta para implementarlo en `EF.docx` (sin inventar datos):**
  1. **La plantilla Excel del profesor** que mostró en la clase del `21/11` (para respetar exactamente sus fórmulas de `VAN`, `TIR`, `B/C` y filas `12–13`).
  2. **Precios referenciales de 2 a 3 softwares comerciales competidores** del rubro gráfico / MYPE (y confirmar cómo plantearían vender/valorizar su software: licencia única anual o suscripción SaaS mensual/anual para talleres gráficos).
  3. **La tasa bancaria de referencia a 5 años** que el profesor pidió averiguar en entidades financieras (`[00:34:xx]`, por ejemplo TEA de préstamo MYPE/libre disponibilidad en bancos/cajas peruanas para contrastar la TIR).
  4. **Confirmar cómo distribuir las oportunidades** en `Pesimista`, `Probable` y `Optimista` (aún con nuestro presupuesto base `Año 0 = S/ 5,100.00`).
