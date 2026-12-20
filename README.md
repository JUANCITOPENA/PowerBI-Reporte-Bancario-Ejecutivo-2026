![Portada Reporte Ejecutivo Bancario 360°](PORTADA_BANCO_POWERBI_2026.png)

# 🏦 Reporte Ejecutivo Bancario 360° — Créditos, Cartera, Riesgo NIIF 9 y NPS (2025–2026)

[![Ver Dashboard Interactivo en Power BI](https://img.shields.io/badge/🌐_VER_DASHBOARD_EN_VIVO-Power_BI_Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=000000)](https://app.powerbi.com/view?r=eyJrIjoiMjI1NGQyNjQtNDZmMC00NTYwLTg3ZTItMzk5OWM5MTNlZGI5IiwidCI6IjMwOTE4NjllLTFiNWMtNDlhNy1iZWQwLTA1ODJiMjBlYzg0NSIsImMiOjJ9)

> **🔗 Dashboard Interactivo en Vivo:** [Abrir Reporte Bancario Ejecutivo 2026 en Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiMjI1NGQyNjQtNDZmMC00NTYwLTg3ZTItMzk5OWM5MTNlZGI5IiwidCI6IjMwOTE4NjllLTFiNWMtNDlhNy1iZWQwLTA1ODJiMjBlYzg0NSIsImMiOjJ9)  
> **Caso de Uso de Prueba Técnica Senior BI & Storytelling Financiero**  
> **Arquitectura:** Power BI Desktop (**PBIP + PBIR + TMDL**) • Esquema Constelación (Kimball) • 60 Medidas DAX • Visuales Nativos + HTML Content Full-Bleed • 5 Tooltips Narrativos • Menú Lateral Vertical  
> **Autor:** **Ing. Juancito Peña Vizcaíno** (`@JuancitoDevV`)

---

## 🎯 1. Planteamiento del Problema (Caso de Uso Empresarial)

La Alta Dirección de **Banco Corporativo** necesitaba consolidar en una **única plataforma ejecutiva sin scroll (1280×720)** tres frentes críticos que históricamente vivían en reportes desconectados en Excel:

1. **Crecimiento Comercial y Liquidez:** ¿Cuánto crece la cartera activa YoY y qué proporción de los desembolsos mensuales se está recuperando?
2. **Riesgo Crediticio y Prudencia NIIF 9:** ¿En qué productos, sucursales y tramos de envejecimiento (`1-30d`, `31-60d`, `61-90d`, `+90d`) se concentra la mora crítica y si las provisiones NIIF 9 alcanzan una cobertura saludable?
3. **Experiencia del Cliente (Voz del Cliente / NPS):** ¿Cómo impacta la fricción operativa (tiempos de aprobación, atención en ventanilla, soporte digital) en la lealtad por canal y sucursal?

### ⚖️ Alternativas Evaluadas vs. Solución Elegida

| Enfoque Evaluado | Ventajas | Limitaciones | Decisión |
| :--- | :--- | :--- | :--- |
| **A. Reportes Excel + Tablas Dinámicas** | Rápido para ad-hoc | Sin gobierno, sin inteligencia de tiempo dinámica, propenso a errores manuales | ❌ Descartado |
| **B. Power BI Monolítico (`.pbix` clásico)** | Fácil de compartir | Binario opaco, difícil versionado en Git, tablas nativas sin píldoras de estado | ❌ Descartado |
| **C. Power BI Modular (`PBIP + PBIR + TMDL`) + Híbrido (Nativos + HTML Content)** | **100% versionable en Git**, modelo semántico TMDL auditado, gráficos nativos interactivos (`centerValue` en Donut) + **HTML Content** para KPIs 1×5, tablas con barras/píldoras y Tooltips narrativos | Requiere disciplina estricta de validación TMDL/PBIR | ✅ **ELEGIDA** |

---

## 📊 2. Análisis Exploratorio de Datos (EDA) — Cifras Reales 2025 vs. 2026

El origen de datos ([Modelo_Estrella_Bancario_2025_2026.xlsx](Modelo_Estrella_Bancario_2025_2026.xlsx)) abarca del **1 de enero de 2025 al 19 de diciembre de 2026** (718 días continuos):

### Resumen de Tablas y Volumetría

| Tabla | Rol | Registros | Granularidad / Descripción |
| :--- | :--- | ---: | :--- |
| `Fact_Cartera_Creditos` | **Hechos** | **12,000** | Créditos, desembolsos, recuperaciones, saldo activo, deuda vencida, mora, NIIF 9 y castigos |
| `Fact_Encuestas_NPS` | **Hechos** | **15,000** | Encuestas de satisfacción (0–10), clasificación NPS, valor NPS (-100/0/+100), motivo y tiempo de respuesta |
| `Dim_Tiempo` | **Dimensión** | **718** | Calendario diario oficial (`Fecha` marcada como clave de tiempo; `Mes_Corto`/`Mes_Nombre` ordenados por `Num_Mes`) |
| `Dim_Clientes` | **Dimensión** | **2,000** | Clientes de Banca Personal y PyME con Score Crediticio, Ingreso Mensual y Antigüedad |
| `Dim_Sucursales` | **Dimensión** | **5** | Sucursal Centro, Norte, Sur, Este y Oeste con metas de cartera y NPS |
| `Dim_Productos` | **Dimensión** | **4** | Hipotecario, Consumo, PyME y Tarjetas con tasas anuales y plazos promedio |
| `Dim_Riesgo_Mora` | **Dimensión** | **5** | Tramos (`Al Día`, `1-30 días`, `31-60 días`, `61-90 días`, `+90 días`), Calificación A–E y Etapa de Cobranza |
| `Dim_Canales` | **Dimensión** | **4** | App Móvil, Banca Web, Sucursales y Call Center con metas de NPS |
| `_Medidas_DAX` | **Medidas** | **60 medidas** | Organizadas en 6 carpetas de visualización (*Display Folders*) |

### Comparativa Ejecutiva Real (2025 vs. 2026)

| KPI Ejecutivo | 2025 | 2026 | Variación YoY | Lectura de Negocio |
| :--- | ---: | ---: | :---: | :--- |
| **🏦 Cartera Total Activa** | $447.6M | **$485.2M** | **+8.4% ▲** | Expansión sólida liderada por Hipotecario (42%) |
| **💳 Créditos Activos** | 5,600 | **6,400** | **+14.3% ▲** | Mayor penetración de cartera en ambos segmentos |
| **📉 Índice de Morosidad** | 3.69% | **3.17%** | **-0.52 pp ▼** | Mejora sustancial en calidad crediticia |
| **⏰ Deuda Vencida Total** | $16.5M | **$15.4M** | **-6.8% ▼** | Reducción efectiva de cartera vencida |
| **🏦 Provisiones NIIF 9** | $7.7M | **$11.2M** | **+45.7% ▲** | Refuerzo prudencial ante escenarios de riesgo |
| **🛡️ Cobertura de Riesgo** | 46.5% | **72.7%** | **+26.2 pp ▲** | Cobertura robusta sobre la deuda vencida |
| **✂️ Cartera Castigada** | $2.37M | **$2.1M** | **-11.4% ▼** | Menor pérdida definitiva de capital |
| **💚 Score NPS Global** | 64.0 pts | **68.4 pts** | **+4.4 pts ▲** | Supera la meta corporativa de 65 pts (+3.4 pts) |
| **📋 Encuestas Respondidas** | 6,550 | **8,450** | **+29.0% ▲** | Mayor representatividad de la Voz del Cliente |

---

## ⭐ 3. Arquitectura del Modelo de Datos (Esquema Constelación 1:*)

![Diagrama del Modelo Estrella — Power BI Desktop](DIAGRAMA.png)

> **10 relaciones 1:\* unidireccionales** desde las 6 dimensiones (`Dim_Tiempo`, `Dim_Sucursales`, `Dim_Productos`, `Dim_Clientes`, `Dim_Riesgo_Mora`, `Dim_Canales`) hacia las 2 tablas de hechos (`Fact_Cartera_Creditos` y `Fact_Encuestas_NPS`).

---

## 🖼️ 4. Recorrido Visual del Dashboard Real — Hallazgos y Decisiones por Pantalla

### Página 1 — 📊 Resumen Ejecutivo
![Resumen Ejecutivo — Captura Real Power BI Desktop](assets/screenshots/01_resumen_ejecutivo.png)

- **🔎 Hallazgos Clave de esta Pantalla:**
  - En el acumulado histórico (2025–2026 sin filtro de año) la cartera suma **$932.8M** con **12,000 créditos activos**; al filtrar **Año = 2026**, la cartera activa alcanza **$485.2M (+8.4% YoY)** y el índice de morosidad mejora a **3.17% (-0.52 pp)**.
  - **Hipotecario** domina la distribución de cartera (**54.1%** histórico / **42%** en 2026), seguido de Consumo y PyME.
  - **Sucursal Centro** y **Sucursal Norte** concentran más del 54% de la cartera total, pero **Sucursal Norte (3.85%)** y **Sucursal Oeste (4.28%)** aparecen en estado **Alerta** por superar el umbral de morosidad.
- **🎯 Decisiones Ejecutivas que Permite Tomar:**
  - Reasignar cupos comerciales hacia **Hipotecario y PyME** donde la relación rentabilidad/riesgo es óptima.
  - Activar mesas de seguimiento inmediato en **Sucursal Norte y Oeste** para contener la morosidad por debajo del 3.5%.

---

### Página 2 — 🛡️ Riesgo Crediticio y Morosidad NIIF 9
![Riesgo Crediticio — Captura Real Power BI Desktop](assets/screenshots/02_riesgo_crediticio.png)

- **🔎 Hallazgos Clave de esta Pantalla:**
  - La **Deuda Vencida** en 2026 se redujo a **$15.4M (-6.8% YoY)** mientras las **Provisiones NIIF 9** subieron a **$11.2M**, elevando la **Cobertura de Riesgo al 72.7%** (+26.2 pp vs. 2025).
  - La **Cartera Castigada** cayó **-11.4%** hasta **$2.1M**.
  - **Tarjetas de Crédito** concentra la tasa de morosidad más alta, y el tramo **1–30 días** concentra el mayor volumen recuperable en gestión preventiva.
- **🎯 Decisiones Ejecutivas que Permite Tomar:**
  - Focalizar campañas de **cobranza preventiva temprana (1–30 días)** antes de que los créditos migren a tramos >60 días y exijan mayores provisiones NIIF 9.
  - Endurecer políticas de originación y límites de crédito en **Tarjetas** para segmentos con score crediticio bajo.

---

### Página 3 — 💚 Experiencia del Cliente (NPS)
![Experiencia NPS — Captura Real Power BI Desktop](assets/screenshots/03_experiencia_nps.png)

- **🔎 Hallazgos Clave de esta Pantalla:**
  - El **Score NPS Global** alcanzó **68.4 pts** en 2026 (superando la meta de **65 pts** en +3.4 pts), con **74.3% Promotores**, **19.8% Pasivos** y **5.9% Detractores** sobre **8,450 encuestas (+29% YoY)**.
  - **App Móvil** y **Banca Web** lideran la lealtad digital, mientras **Call Center** registra la mayor proporción de detractores.
  - El principal motivo de fricción reportado por clientes detractores es el **Tiempo de Aprobación de Crédito**, seguido de **Tasas y Comisiones**.
- **🎯 Decisiones Ejecutivas que Permite Tomar:**
  - Automatizar el flujo de evaluación crediticia para recortar el **tiempo de aprobación** (atacando la causa #1 de detracción).
  - Replicar las mejores prácticas de las sucursales en estado **Óptimo** y capacitar al equipo de **Call Center** para reducir el tiempo de respuesta promedio (`15.3 hrs`).

---

### Página 4 — 👨‍💻 Autor & Canales Oficiales
![Página Autor — Captura Real Power BI Desktop](assets/screenshots/04_pagina_autor.png)

- Tarjeta oficial de **Ing. Juancito Peña Vizcaíno** (`HTML_Pagina_Autor_JPV`) con iconos reales Devicon del stack tecnológico y 5 botones nativos de redes sociales con navegación `WebUrl` (LinkedIn, GitHub, YouTube, Instagram y Facebook).

---

## 💬 5. Los 5 Tooltips Narrativos Reales (Storytelling Contextual)

Cada gráfico clave cuenta con una **página Tooltip dedicada (`360×220`, fondo blanco `#FFFFFF`, oculta en navegación)** que aporta métricas complementarias que no se muestran en el visual principal:

| TT1 — Desembolsos vs. Recup (P1) | TT2 — Cartera Producto (P1) | TT3 — Antigüedad Mora (P1) |
| :---: | :---: | :---: |
| ![TT1](assets/screenshots/tt1_desembolsos.png) | ![TT2](assets/screenshots/tt2_productos.png) | ![TT3](assets/screenshots/tt3_antiguedad.png) |

| TT4 — Mora por Crédito (P2) | TT5 — NPS por Canal (P3) |
| :---: | :---: |
| ![TT4](assets/screenshots/tt4_mora_productos.png) | ![TT5](assets/screenshots/tt5_canales_nps.png) |

---

## 🧮 6. Catálogo Completo de Medidas DAX y Visuales HTML Content

Todas las **60 medidas** residen en la tabla dedicada `_Medidas_DAX` ([_Medidas_DAX.tmdl](Reporte_Bancario_Ejecutivo_2026.SemanticModel/definition/tables/_Medidas_DAX.tmdl)), organizadas en **6 Carpetas de Visualización (*Display Folders*)**.

### 📁 01. Cartera y Ejecutivas (9 medidas)

| Medida DAX | Descripción | Dónde se Usa | Fórmula DAX |
| :--- | :--- | :--- | :--- |
| **`Cartera Total`** | Saldo total de la cartera activa de créditos. | KPI principal en P1, Donut de Productos, Tabla de Sucursales y Matriz de Riesgo. | `COALESCE(SUM(Fact_Cartera_Creditos[Saldo_Cartera_Activa]), 0)` |
| **`Créditos Activos`** | Conteo único de créditos vigentes (`DISTINCTCOUNT`). | Banner KPI P1, Matriz de Riesgo P2 y Tooltips TT1/TT2. | `COALESCE(DISTINCTCOUNT(Fact_Cartera_Creditos[ID_Credito]), 0)` |
| **`Total Desembolsos`** | Monto total colocado en nuevos créditos. | Combo 'Desembolsos vs. Recuperación Mensual' en P1. | `COALESCE(SUM(Fact_Cartera_Creditos[Monto_Desembolsado]), 0)` |
| **`Total Recuperación`** | Monto total recuperado de clientes en el período. | Combo 'Desembolsos vs. Recuperación Mensual' en P1. | `COALESCE(SUM(Fact_Cartera_Creditos[Monto_Recuperado]), 0)` |
| **`Tendencia Recuperación`** | Alias dedicado para el eje de línea (`Y2`) sin colisión de `queryRef`. | Línea teal de tendencia en Combo P1. | `[Total Recuperación]` |
| **`Cartera Año Anterior`** | Cartera del mismo período del año anterior (`SAMEPERIODLASTYEAR`). | Base de comparación para `[Var Cartera YoY %]`. | `COALESCE(CALCULATE([Cartera Total], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Var Cartera YoY %`** | Crecimiento porcentual interanual de la cartera. | Etiqueta dinámica y color semafórico en KPI Cartera Total P1. | `DIVIDE([Cartera Total] - [Cartera Año Anterior], [Cartera Año Anterior], 0)` |
| **`Créditos Año Anterior`** | Créditos activos del mismo período del año anterior. | Base para `[Var Créditos YoY %]`. | `COALESCE(CALCULATE([Créditos Activos], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Var Créditos YoY %`** | Variación porcentual interanual de créditos activos. | Etiqueta dinámica en KPI Créditos Activos P1. | `DIVIDE([Créditos Activos] - [Créditos Año Anterior], [Créditos Año Anterior], 0)` |

### 📁 02. Riesgo Crediticio y Morosidad (13 medidas)

| Medida DAX | Descripción | Dónde se Usa | Fórmula DAX |
| :--- | :--- | :--- | :--- |
| **`Deuda Vencida`** | Saldo total con atraso mayor a 0 días. | Banner KPI P1/P2, Antigüedad de Mora, Evolución Mensual, Mora Crítica y Embudo. | `COALESCE(SUM(Fact_Cartera_Creditos[Deuda_Vencida]), 0)` |
| **`Índice de Morosidad`** | Proporción de deuda vencida sobre la cartera activa. | Banner KPI P1/P2, Morosidad por Producto, Tabla Sucursales y Matriz Riesgo. | `DIVIDE([Deuda Vencida], [Cartera Total], 0)` |
| **`Morosidad Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Índice de Morosidad], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Var Morosidad pp`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `[Índice de Morosidad] - [Morosidad Año Anterior]` |
| **`Deuda Vencida Mes Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Deuda Vencida], DATEADD(Dim_Tiempo[Fecha], -1, MONTH)), 0)` |
| **`Var Deuda Vencida MoM %`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `DIVIDE([Deuda Vencida] - [Deuda Vencida Mes Anterior], [Deuda Vencida Mes Anterior], 0)` |
| **`Provisiones NIIF 9`** | Reservas prudenciales constituidas según normativa NIIF 9. | Banner KPI P2, Tabla Mora Crítica +90d y Tooltips TT3/TT4. | `COALESCE(SUM(Fact_Cartera_Creditos[Provision_NIIF9]), 0)` |
| **`Provisiones Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Provisiones NIIF 9], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Cobertura de Riesgo`** | Porcentaje de la deuda vencida cubierto por provisiones NIIF 9. | Banner KPI P2 y Tooltips TT3/TT4. | `DIVIDE([Provisiones NIIF 9], [Deuda Vencida], 0)` |
| **`Cobertura Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Cobertura de Riesgo], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Cartera Castigada`** | Monto de créditos dados de baja contable por incobrabilidad. | Banner KPI P2 y Tooltip TT4. | `COALESCE(SUM(Fact_Cartera_Creditos[Monto_Castigado]), 0)` |
| **`Castigada Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Cartera Castigada], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Días Mora Promedio`** | Promedio de días de atraso de los créditos filtrados. | Tabla Mora Crítica +90d en P2 y Tooltip TT3. | `COALESCE(AVERAGE(Fact_Cartera_Creditos[Dias_Mora]), 0)` |

### 📁 03. Experiencia del Cliente (NPS) (11 medidas)

| Medida DAX | Descripción | Dónde se Usa | Fórmula DAX |
| :--- | :--- | :--- | :--- |
| **`Total Encuestas`** | Volumen total de encuestas NPS respondidas. | Banner KPI P3, Combo Evolución NPS, Barras 100% Canal, Motivos y Ranking. | `COALESCE(COUNTROWS(Fact_Encuestas_NPS), 0)` |
| **`Encuestas Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([Total Encuestas], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Score NPS`** | Puntaje Net Promoter Score promedio (-100 a +100). | Banner KPI P1/P3, Gauges, Evolución NPS, Ranking Sucursales y NPS por Producto. | `COALESCE(AVERAGE(Fact_Encuestas_NPS[Valor_NPS]), 0)` |
| **`% Promotores`** | Porcentaje de clientes calificadores 9–10 (leales). | Banner KPI P3, Desglose NPS P1, Ranking Sucursales y Tooltip TT5. | `DIVIDE(CALCULATE([Total Encuestas], Fact_Encuestas_NPS[Clasificacion_NPS] = "Promotor"), [Total Encuestas], 0)` |
| **`% Promotores Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([% Promotores], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`% Pasivos`** | Porcentaje de clientes calificadores 7–8 (neutros). | Banner KPI P3 y Desglose NPS P1. | `DIVIDE(CALCULATE([Total Encuestas], Fact_Encuestas_NPS[Clasificacion_NPS] = "Pasivo"), [Total Encuestas], 0)` |
| **`% Pasivos Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([% Pasivos], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`% Detractores`** | Porcentaje de clientes calificadores 0–6 (en riesgo de fuga). | Banner KPI P3, Desglose NPS P1, Ranking Sucursales y Tooltip TT5. | `DIVIDE(CALCULATE([Total Encuestas], Fact_Encuestas_NPS[Clasificacion_NPS] = "Detractor"), [Total Encuestas], 0)` |
| **`% Detractores Año Anterior`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `COALESCE(CALCULATE([% Detractores], SAMEPERIODLASTYEAR(Dim_Tiempo[Fecha])), 0)` |
| **`Meta NPS Global`** | Meta corporativa de NPS (65 pts) tomada de `Dim_Sucursales`. | Línea objetivo (Target) en Gauges de P1 y P3. | `COALESCE(AVERAGE(Dim_Sucursales[Meta_NPS]), 65)` |
| **`Var NPS vs Meta`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `[Score NPS] - [Meta NPS Global]` |

### 📁 04. Storytelling, Etiquetas y Formato Condicional (13 medidas)

| Medida DAX | Descripción | Dónde se Usa | Fórmula DAX |
| :--- | :--- | :--- | :--- |
| **`Estado Sucursal`** | Clasificación semafórica (`Óptimo`, `Estable`, `Alerta`) por mora y NPS. | Píldoras de estado en Tablas HTML de P1 y P3. | `SWITCH(TRUE(), [Índice de Morosidad] <= 0.0315 && [Score NPS] >= 67, "Óptimo", [Índice de Morosidad] <= 0.0360, "Esta...` |
| **`Label Var Cartera`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Var Cartera YoY %] RETURN IF(v >= 0, FORMAT(v, "+0.0%") & " ▲ vs año ant.", FORMAT(v, "0.0%") & " ▼ vs año a...` |
| **`Label Var Creditos`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Var Créditos YoY %] RETURN IF(v >= 0, FORMAT(v, "+0.0%") & " ▲ vs año ant.", FORMAT(v, "0.0%") & " ▼ vs año ...` |
| **`Label Var Morosidad`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Var Morosidad pp] RETURN IF(v <= 0, FORMAT(v, "0.00%") & " ▼ Mejora", FORMAT(v, "+0.00%") & " ▲ Alerta")` |
| **`Label Var Deuda Vencida`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Var Deuda Vencida MoM %] RETURN IF(v <= 0, FORMAT(v, "0.0%") & " ▼ vs mes ant.", FORMAT(v, "+0.0%") & " ▲ vs...` |
| **`Label Var NPS Meta`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Var NPS vs Meta] RETURN IF(v >= 0, FORMAT(v, "+0") & " pts ▲ vs meta", FORMAT(v, "0") & " pts ▼ vs meta")` |
| **`Label Var Provisiones`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = DIVIDE([Provisiones NIIF 9] - [Provisiones Año Anterior], [Provisiones Año Anterior], 0) RETURN IF(v >= 0, FO...` |
| **`Label Var Cobertura`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [Cobertura de Riesgo] - [Cobertura Año Anterior] RETURN IF(v >= 0, FORMAT(v, "+0.0%") & " ▲ Mejora", FORMAT(v...` |
| **`Label Var Castigada`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = DIVIDE([Cartera Castigada] - [Castigada Año Anterior], [Castigada Año Anterior], 0) RETURN IF(v <= 0, FORMAT(...` |
| **`Label Var Promotores`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [% Promotores] - [% Promotores Año Anterior] RETURN IF(v >= 0, FORMAT(v, "+0.0%") & " ▲ vs año ant.", FORMAT(...` |
| **`Label Var Pasivos`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [% Pasivos] - [% Pasivos Año Anterior] RETURN FORMAT(v, "+0.0%;-0.0%;0.0%") & " vs año ant."` |
| **`Label Var Detractores`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = [% Detractores] - [% Detractores Año Anterior] RETURN IF(v <= 0, FORMAT(v, "0.0%") & " ▼ Mejora", FORMAT(v, "...` |
| **`Label Var Encuestas`** | Medida auxiliar de cálculo / etiqueta dinámica con flechas UNICODE (`▲`/`▼`). | Banners KPI HTML y formato condicional. | `VAR v = DIVIDE([Total Encuestas] - [Encuestas Año Anterior], [Encuestas Año Anterior], 0) RETURN IF(v >= 0, FORMAT(v,...` |

### 📁 05. Visuales HTML Content (8 medidas)

#### ⚡ `HTML_KPI_Banner_P1`
- **Descripción:** Banner horizontal 1×5 con iconos emoji, medida principal grande y variación semafórica para Resumen Ejecutivo.
- **Ubicación / Uso:** Página 1 — Parte superior (`p1_kpi_banner`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_KPI_Banner_P1 =
VAR v1 = "$" & FORMAT([Cartera Total] / 1000000, "#,##0.0") & "M"
VAR v1 = "$" & FORMAT([Cartera Total] / 1000000, "#,##0.0") & "M"
VAR s1 = [Label Var Cartera]
VAR c1 = IF([Var Cartera YoY %] >= 0, "#0D9488", "#DC2626")
VAR v2 = FORMAT([Créditos Activos], "#,##0")
VAR s2 = [Label Var Creditos]
VAR c2 = IF([Var Créditos YoY %] >= 0, "#0D9488", "#DC2626")
VAR v3 = FORMAT([Índice de Morosidad], "0.00%")
VAR s3 = [Label Var Morosidad]
VAR c3 = IF([Var Morosidad pp] <= 0, "#0D9488", "#DC2626")
VAR v4 = "$" & FORMAT([Deuda Vencida] / 1000000, "#,##0.0") & "M"
VAR s4 = [Label Var Deuda Vencida]
VAR c4 = IF([Var Deuda Vencida MoM %] <= 0, "#0D9488", "#DC2626")
VAR v5 = FORMAT([Score NPS], "0") & " pts"
VAR s5 = [Label Var NPS Meta]
VAR c5 = IF([Var NPS vs Meta] >= 0, "#0D9488", "#DC2626")
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.wrap{position:fixed;inset:0;width:100%;height:100%;display:grid;grid-template-columns:repeat(5,1fr);gap:10px;padding:2px;}.card{background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:9px 12px;display:flex;flex-direction:column;justify-content:space-between;box-shadow:0 2px 5px rgba(15,44,89,0.06);border-top:3px solid var(--acc);}.top{display:flex;justify-content:space-between;align-items:center;}.ttl{font-size:10.5px;font-weight:600;color:#4B5563;}.ico{font-size:15px;}.val{font-size:22px;font-weight:800;color:#0F2C59;line-height:1.1;margin:2px 0;}.sub{font-size:10.5px;font-weight:600;}</style>"
RETURN css & "<div class='wrap'>" &
    "<div class='card' style='--acc:#0F2C59'><div class='top'><span class='ttl'>Cartera Total</span><span class='ico'>🏦</span></div><div class='val'>" & v1 & "</div><div class='sub' style='color:" & c1 & "'>" & s1 & "</div></div>" &
    "<div class='card' style='--acc:#1D4ED8'><div class='top'><span class='ttl'>Créditos Activos</span><span class='ico'>💳</span></div><div class='val'>" & v2 & "</div><div class='sub' style='color:" & c2 & "'>" & s2 & "</div></div>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Índice de Morosidad</span><span class='ico'>📉</span></div><div class='val'>" & v3 & "</div><div class='sub' style='color:" & c3 & "'>" & s3 & "</div></div>" &
    "<div class='card' style='--acc:#D97706'><div class='top'><span class='ttl'>Deuda Vencida</span><span class='ico'>⏰</span></div><div class='val'>" & v4 & "</div><div class='sub' style='color:" & c4 & "'>" & s4 & "</div></div>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Score NPS</span><span class='ico'>💚</span></div><div class='val'>" & v5 & "</div><div class='sub' style='color:" & c5 & "'>" & s5 & "</div></div>" &
"</div>"
```
</details>

![Captura Real — HTML_KPI_Banner_P1](assets/screenshots/01_resumen_ejecutivo.png)

#### ⚡ `HTML_KPI_Banner_P2`
- **Descripción:** Banner horizontal 1×5 de Riesgo Crediticio y Provisiones NIIF 9.
- **Ubicación / Uso:** Página 2 — Parte superior (`p2_kpi_banner`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_KPI_Banner_P2 =
VAR v1 = "$" & FORMAT([Deuda Vencida] / 1000000, "#,##0.0") & "M"
VAR v1 = "$" & FORMAT([Deuda Vencida] / 1000000, "#,##0.0") & "M"
VAR s1 = [Label Var Deuda Vencida]
VAR c1 = IF([Var Deuda Vencida MoM %] <= 0, "#0D9488", "#DC2626")
VAR v2 = FORMAT([Índice de Morosidad], "0.00%")
VAR s2 = [Label Var Morosidad]
VAR c2 = IF([Var Morosidad pp] <= 0, "#0D9488", "#DC2626")
VAR v3 = "$" & FORMAT([Provisiones NIIF 9] / 1000000, "#,##0.0") & "M"
VAR s3 = [Label Var Provisiones]
VAR v4 = FORMAT([Cobertura de Riesgo], "0.0%")
VAR s4 = [Label Var Cobertura]
VAR v5 = "$" & FORMAT([Cartera Castigada] / 1000000, "#,##0.0") & "M"
VAR s5 = [Label Var Castigada]
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.wrap{position:fixed;inset:0;width:100%;height:100%;display:grid;grid-template-columns:repeat(5,1fr);gap:10px;padding:2px;}.card{background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:9px 12px;display:flex;flex-direction:column;justify-content:space-between;box-shadow:0 2px 5px rgba(15,44,89,0.06);border-top:3px solid var(--acc);}.top{display:flex;justify-content:space-between;align-items:center;}.ttl{font-size:10.5px;font-weight:600;color:#4B5563;}.ico{font-size:15px;}.val{font-size:22px;font-weight:800;color:#0F2C59;line-height:1.1;margin:2px 0;}.sub{font-size:10.5px;font-weight:600;}</style>"
RETURN css & "<div class='wrap'>" &
    "<div class='card' style='--acc:#D97706'><div class='top'><span class='ttl'>Deuda Vencida Total</span><span class='ico'>⚠️</span></div><div class='val'>" & v1 & "</div><div class='sub' style='color:" & c1 & "'>" & s1 & "</div></div>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Índice Morosidad</span><span class='ico'>📉</span></div><div class='val'>" & v2 & "</div><div class='sub' style='color:" & c2 & "'>" & s2 & "</div></div>" &
    "<div class='card' style='--acc:#1D4ED8'><div class='top'><span class='ttl'>Provisiones (NIIF 9)</span><span class='ico'>🏦</span></div><div class='val'>" & v3 & "</div><div class='sub' style='color:#1D4ED8'>" & s3 & "</div></div>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Cobertura de Riesgo</span><span class='ico'>🛡️</span></div><div class='val'>" & v4 & "</div><div class='sub' style='color:#0D9488'>" & s4 & "</div></div>" &
    "<div class='card' style='--acc:#DC2626'><div class='top'><span class='ttl'>Cartera Castigada</span><span class='ico'>✂️</span></div><div class='val'>" & v5 & "</div><div class='sub' style='color:#0D9488'>" & s5 & "</div></div>" &
"</div>"
```
</details>

![Captura Real — HTML_KPI_Banner_P2](assets/screenshots/02_riesgo_crediticio.png)

#### ⚡ `HTML_KPI_Banner_P3`
- **Descripción:** Banner horizontal 1×5 de Experiencia del Cliente y Voz del Cliente (NPS).
- **Ubicación / Uso:** Página 3 — Parte superior (`p3_kpi_banner`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_KPI_Banner_P3 =
VAR v1 = FORMAT([Score NPS], "0") & " pts"
VAR v1 = FORMAT([Score NPS], "0") & " pts"
VAR s1 = [Label Var NPS Meta]
VAR c1 = IF([Var NPS vs Meta] >= 0, "#0D9488", "#DC2626")
VAR v2 = FORMAT([% Promotores], "0.0%")
VAR s2 = [Label Var Promotores]
VAR v3 = FORMAT([% Pasivos], "0.0%")
VAR s3 = [Label Var Pasivos]
VAR v4 = FORMAT([% Detractores], "0.0%")
VAR s4 = [Label Var Detractores]
VAR v5 = FORMAT([Total Encuestas], "#,##0")
VAR s5 = [Label Var Encuestas]
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.wrap{position:fixed;inset:0;width:100%;height:100%;display:grid;grid-template-columns:repeat(5,1fr);gap:10px;padding:2px;}.card{background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:9px 12px;display:flex;flex-direction:column;justify-content:space-between;box-shadow:0 2px 5px rgba(15,44,89,0.06);border-top:3px solid var(--acc);}.top{display:flex;justify-content:space-between;align-items:center;}.ttl{font-size:10.5px;font-weight:600;color:#4B5563;}.ico{font-size:15px;}.val{font-size:22px;font-weight:800;color:#0F2C59;line-height:1.1;margin:2px 0;}.sub{font-size:10.5px;font-weight:600;}</style>"
RETURN css & "<div class='wrap'>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Score NPS Global</span><span class='ico'>💚</span></div><div class='val'>" & v1 & "</div><div class='sub' style='color:" & c1 & "'>" & s1 & "</div></div>" &
    "<div class='card' style='--acc:#0D9488'><div class='top'><span class='ttl'>Promotores (9-10)</span><span class='ico'>👍</span></div><div class='val'>" & v2 & "</div><div class='sub' style='color:#0D9488'>" & s2 & "</div></div>" &
    "<div class='card' style='--acc:#D97706'><div class='top'><span class='ttl'>Pasivos (7-8)</span><span class='ico'>😐</span></div><div class='val'>" & v3 & "</div><div class='sub' style='color:#6B7280'>" & s3 & "</div></div>" &
    "<div class='card' style='--acc:#DC2626'><div class='top'><span class='ttl'>Detractores (0-6)</span><span class='ico'>⚠️</span></div><div class='val'>" & v4 & "</div><div class='sub' style='color:#0D9488'>" & s4 & "</div></div>" &
    "<div class='card' style='--acc:#1D4ED8'><div class='top'><span class='ttl'>Encuestas Respondidas</span><span class='ico'>📋</span></div><div class='val'>" & v5 & "</div><div class='sub' style='color:#0D9488'>" & s5 & "</div></div>" &
"</div>"
```
</details>

![Captura Real — HTML_KPI_Banner_P3](assets/screenshots/03_experiencia_nps.png)

#### ⚡ `HTML_Tabla_Sucursales_P1`
- **Descripción:** Tabla HTML reactiva (`CONCATENATEX`) con barras proporcionales CSS y píldoras redondeadas de Estado.
- **Ubicación / Uso:** Página 1 — Inferior izquierda (`p1_tbl_sucursales_html`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_Tabla_Sucursales_P1 =
VAR maxC = MAXX(ALLSELECTED(Dim_Sucursales[Sucursal]), [Cartera Total])
VAR maxC = MAXX(ALLSELECTED(Dim_Sucursales[Sucursal]), [Cartera Total])
VAR maxM = MAXX(ALLSELECTED(Dim_Sucursales[Sucursal]), [Índice de Morosidad])
VAR rowsHtml = CONCATENATEX(
    VALUES(Dim_Sucursales[Sucursal]),
    VAR c = [Cartera Total]
    VAR m = [Índice de Morosidad]
    VAR n = [Score NPS]
    VAR est = [Estado Sucursal]
    VAR wC = INT(ROUND(DIVIDE(c, maxC, 0) * 100, 0))
    VAR wM = INT(ROUND(DIVIDE(m, maxM, 0) * 100, 0))
    VAR colM = IF(m <= 0.0315, "#0D9488", IF(m <= 0.0360, "#D97706", "#DC2626"))
    VAR bgE = SWITCH(est, "Óptimo", "#D1FAE5", "Estable", "#FEF3C7", "#FEE2E2")
    VAR fgE = SWITCH(est, "Óptimo", "#065F46", "Estable", "#92400E", "#991B1B")
    RETURN "<tr>" &
        "<td class='lbl'>" & Dim_Sucursales[Sucursal] & "</td>" &
        "<td><div class='bar-cell'><div class='bar-bg'><div class='bar-fill' style='width:" & wC & "%;background:#1D4ED8'></div></div><span class='num'>$" & FORMAT(c/1000000, "#,##0.0") & "M</span></div></td>" &
        "<td><div class='bar-cell'><div class='bar-bg'><div class='bar-fill' style='width:" & wM & "%;background:" & colM & "'></div></div><span class='num'>" & FORMAT(m, "0.00%") & "</span></div></td>" &
        "<td class='ctr'>" & FORMAT(n, "0") & "</td>" &
        "<td class='ctr'><span class='pill' style='background:" & bgE & ";color:" & fgE & "'>" & est & "</span></td>" &
    "</tr>",
    "", [Cartera Total], DESC
)
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.box{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:10px 14px;display:flex;flex-direction:column;box-shadow:0 2px 5px rgba(15,44,89,0.05);}.hdr{font-size:12px;font-weight:700;color:#0F2C59;margin-bottom:8px;}table{width:100%;border-collapse:collapse;font-size:11px;}th{text-align:left;color:#374151;font-weight:700;padding:5px 6px;border-bottom:1.5px solid #CBD5E1;font-size:10.5px;}td{padding:6px 6px;border-bottom:1px solid #F1F5F9;color:#1F2937;}.lbl{font-weight:600;color:#0F2C59;}.ctr{text-align:center;font-weight:600;}.bar-cell{display:flex;align-items:center;gap:6px;}.bar-bg{flex:1;height:10px;background:#F1F5F9;border-radius:3px;overflow:hidden;}.bar-fill{height:100%;border-radius:3px;}.num{min-width:48px;text-align:right;font-weight:600;color:#0F2C59;font-size:10.5px;}.pill{display:inline-block;padding:2px 10px;border-radius:12px;font-size:10px;font-weight:700;}tfoot td{border-top:1.5px solid #94A3B8;border-bottom:none;font-weight:700;color:#0F2C59;padding-top:7px;}</style>"
RETURN css & "<div class='box'><div class='hdr'>Detalle por Sucursal y Riesgo</div><table><thead><tr><th>Sucursal</th><th>Cartera ($M)</th><th>Morosidad %</th><th style='text-align:center'>NPS</th><th style='text-align:center'>Estado</th></tr></thead><tbody>" & rowsHtml & "</tbody><tfoot><tr><td>Total</td><td style='text-align:right'>$ " & FORMAT([Cartera Total]/1000000, "#,##0.0") & "M</td><td style='text-align:right'>" & FORMAT([Índice de Morosidad], "0.00%") & "</td><td class='ctr'>" & FORMAT([Score NPS], "0") & "</td><td></td></tr></tfoot></table></div>"
```
</details>

![Captura Real — HTML_Tabla_Sucursales_P1](assets/screenshots/01_resumen_ejecutivo.png)

#### ⚡ `HTML_Matriz_Riesgo_P2`
- **Descripción:** Matriz Mapa de Calor 4×4 por Nivel de Riesgo (Verde → Amarillo → Naranja → Rojo).
- **Ubicación / Uso:** Página 2 — Derecha fila central (`p2_mtx_riesgo_html`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_Matriz_Riesgo_P2 =
VAR rowsHtml = CONCATENATEX(
VAR rowsHtml = CONCATENATEX(
    VALUES(Dim_Riesgo_Mora[Nivel_Riesgo]),
    VAR nr = Dim_Riesgo_Mora[Nivel_Riesgo]
    VAR mnt = [Cartera Total]
    VAR cli = [Créditos Activos]
    VAR mor = [Índice de Morosidad]
    VAR bg = SWITCH(nr, "Bajo", "#86EFAC", "Medio", "#FDE047", "Alto", "#FB923C", "#DC2626")
    VAR fg = IF(nr = "Crítico", "#FFFFFF", "#0F2C59")
    RETURN "<tr>" &
        "<td class='lbl'>" & nr & "</td>" &
        "<td class='hm' style='background:" & bg & ";color:" & fg & "'>$" & FORMAT(mnt/1000000, "#,##0.0") & "M</td>" &
        "<td class='hm' style='background:" & bg & ";color:" & fg & "'>" & FORMAT(cli, "#,##0") & "</td>" &
        "<td class='hm' style='background:" & bg & ";color:" & fg & "'>" & FORMAT(mor, "0.0%") & "</td>" &
        "<td class='hm' style='background:" & bg & ";color:" & fg & "'>" & nr & "</td>" &
    "</tr>",
    "", CALCULATE(MIN(Dim_Riesgo_Mora[ID_Riesgo])), ASC
)
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.box{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:10px 12px;display:flex;flex-direction:column;box-shadow:0 2px 5px rgba(15,44,89,0.05);}.hdr{font-size:11.5px;font-weight:700;color:#0F2C59;margin-bottom:8px;}table{width:100%;border-collapse:separate;border-spacing:3px;font-size:10.5px;}th{color:#374151;font-weight:700;padding:4px;text-align:center;font-size:10px;}.lbl{font-weight:600;color:#0F2C59;text-align:left;padding:6px 4px;}.hm{text-align:center;font-weight:700;padding:7px 4px;border-radius:4px;}</style>"
RETURN css & "<div class='box'><div class='hdr'>Matriz de Riesgo por Score Crediticio</div><table><thead><tr><th style='text-align:left'>Nivel</th><th>Monto ($M)</th><th>Créditos</th><th>Mora %</th><th>Severidad</th></tr></thead><tbody>" & rowsHtml & "</tbody></table></div>"
```
</details>

![Captura Real — HTML_Matriz_Riesgo_P2](assets/screenshots/02_riesgo_crediticio.png)

#### ⚡ `HTML_Tabla_Mora_Critica_P2`
- **Descripción:** Tabla HTML filtrada a mora crítica (+90 días) con barras coral y badges sólidos de severidad.
- **Ubicación / Uso:** Página 2 — Inferior izquierda (`p2_tbl_mora_html`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_Tabla_Mora_Critica_P2 =
VAR maxD = MAXX(ALLSELECTED(Dim_Productos[Descripcion]), CALCULATE([Deuda Vencida], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días"))
VAR maxD = MAXX(ALLSELECTED(Dim_Productos[Descripcion]), CALCULATE([Deuda Vencida], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días"))
VAR rowsHtml = CONCATENATEX(
    VALUES(Dim_Productos[Descripcion]),
    VAR dv = CALCULATE([Deuda Vencida], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días")
    VAR dm = CALCULATE([Días Mora Promedio], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días")
    VAR pr = CALCULATE([Provisiones NIIF 9], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días")
    VAR wD = INT(ROUND(DIVIDE(dv, maxD, 0) * 100, 0))
    VAR badge = IF(dv >= maxD * 0.65, "Crítico", IF(dv >= maxD * 0.35, "Alto", "Medio"))
    VAR bgB = SWITCH(badge, "Crítico", "#DC2626", "Alto", "#EA580C", "#EAB308")
    RETURN IF(dv > 0, "<tr>" &
        "<td class='lbl'>" & Dim_Productos[Descripcion] & "</td>" &
        "<td><div class='bar-cell'><div class='bar-bg'><div class='bar-fill' style='width:" & wD & "%;background:#EF4444'></div></div><span class='num'>$" & FORMAT(dv/1000000, "#,##0.0") & "M</span></div></td>" &
        "<td class='ctr'>" & FORMAT(dm, "0") & " d</td>" &
        "<td class='ctr'>$" & FORMAT(pr/1000000, "#,##0.0") & "M</td>" &
        "<td class='ctr'><span class='pill' style='background:" & bgB & ";color:#FFFFFF'>" & badge & "</span></td>" &
    "</tr>", ""),
    "", CALCULATE([Deuda Vencida], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días"), DESC
)
VAR totDV = CALCULATE([Deuda Vencida], Dim_Riesgo_Mora[Tramo_Mora] = "+90 días")
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.box{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:10px 14px;display:flex;flex-direction:column;box-shadow:0 2px 5px rgba(15,44,89,0.05);}.hdr{font-size:12px;font-weight:700;color:#0F2C59;margin-bottom:8px;}table{width:100%;border-collapse:collapse;font-size:11px;}th{text-align:left;color:#374151;font-weight:700;padding:5px 6px;border-bottom:1.5px solid #CBD5E1;font-size:10.5px;}td{padding:6px 6px;border-bottom:1px solid #F1F5F9;color:#1F2937;}.lbl{font-weight:600;color:#0F2C59;}.ctr{text-align:center;font-weight:600;}.bar-cell{display:flex;align-items:center;gap:6px;}.bar-bg{flex:1;height:10px;background:#FEE2E2;border-radius:3px;overflow:hidden;}.bar-fill{height:100%;border-radius:3px;}.num{min-width:46px;text-align:right;font-weight:700;color:#991B1B;font-size:10.5px;}.pill{display:inline-block;padding:2px 10px;border-radius:12px;font-size:10px;font-weight:700;}tfoot td{border-top:1.5px solid #94A3B8;border-bottom:none;font-weight:700;color:#0F2C59;padding-top:7px;}</style>"
RETURN css & "<div class='box'><div class='hdr'>Top Clientes / Segmentos en Mora Crítica (+90 días)</div><table><thead><tr><th>Segmento / Producto</th><th>Saldo Vencido</th><th style='text-align:center'>Días Mora</th><th style='text-align:center'>Provisión</th><th style='text-align:center'>Nivel Riesgo</th></tr></thead><tbody>" & rowsHtml & "</tbody><tfoot><tr><td>Total Mora +90d</td><td style='text-align:right'>$" & FORMAT(totDV/1000000, "#,##0.0") & "M</td><td></td><td></td><td></td></tr></tfoot></table></div>"
```
</details>

![Captura Real — HTML_Tabla_Mora_Critica_P2](assets/screenshots/02_riesgo_crediticio.png)

#### ⚡ `HTML_Tabla_Ranking_NPS_P3`
- **Descripción:** Tabla Ranking de Sucursales con barras de Promotores/Detractores y píldora de Estado.
- **Ubicación / Uso:** Página 3 — Inferior izquierda (`p3_tbl_ranking_html`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_Tabla_Ranking_NPS_P3 =
VAR rowsHtml = CONCATENATEX(
VAR rowsHtml = CONCATENATEX(
    VALUES(Dim_Sucursales[Sucursal]),
    VAR enc = [Total Encuestas]
    VAR prom = [% Promotores]
    VAR det = [% Detractores]
    VAR nps = [Score NPS]
    VAR est = [Estado Sucursal]
    VAR wP = INT(ROUND(prom * 100, 0))
    VAR wD = INT(ROUND(MIN(det * 400, 100), 0))
    VAR colN = IF(nps >= 68, "#0D9488", IF(nps >= 62, "#D97706", "#DC2626"))
    VAR bgE = SWITCH(est, "Óptimo", "#D1FAE5", "Estable", "#FEF3C7", "#FEE2E2")
    VAR fgE = SWITCH(est, "Óptimo", "#065F46", "Estable", "#92400E", "#991B1B")
    RETURN "<tr>" &
        "<td class='lbl'>" & Dim_Sucursales[Sucursal] & "</td>" &
        "<td class='ctr'>" & FORMAT(enc, "#,##0") & "</td>" &
        "<td><div class='bar-cell'><div class='bar-bg'><div class='bar-fill' style='width:" & wP & "%;background:#1D4ED8'></div></div><span class='num'>" & FORMAT(prom, "0.0%") & "</span></div></td>" &
        "<td><div class='bar-cell'><div class='bar-bg'><div class='bar-fill' style='width:" & wD & "%;background:#DC2626'></div></div><span class='num'>" & FORMAT(det, "0.0%") & "</span></div></td>" &
        "<td class='ctr' style='color:" & colN & ";font-weight:800'>" & FORMAT(nps, "0") & " pts</td>" &
        "<td class='ctr'><span class='pill' style='background:" & bgE & ";color:" & fgE & "'>" & est & "</span></td>" &
    "</tr>",
    "", [Score NPS], DESC
)
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.box{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #E5E7EB;border-radius:8px;padding:10px 14px;display:flex;flex-direction:column;box-shadow:0 2px 5px rgba(15,44,89,0.05);}.hdr{font-size:12px;font-weight:700;color:#0F2C59;margin-bottom:8px;}table{width:100%;border-collapse:collapse;font-size:11px;}th{text-align:left;color:#374151;font-weight:700;padding:5px 5px;border-bottom:1.5px solid #CBD5E1;font-size:10px;}td{padding:6px 5px;border-bottom:1px solid #F1F5F9;color:#1F2937;}.lbl{font-weight:600;color:#0F2C59;}.ctr{text-align:center;font-weight:600;}.bar-cell{display:flex;align-items:center;gap:5px;}.bar-bg{flex:1;height:10px;background:#F1F5F9;border-radius:3px;overflow:hidden;}.bar-fill{height:100%;border-radius:3px;}.num{min-width:38px;text-align:right;font-weight:600;color:#0F2C59;font-size:10px;}.pill{display:inline-block;padding:2px 9px;border-radius:12px;font-size:10px;font-weight:700;}tfoot td{border-top:1.5px solid #94A3B8;border-bottom:none;font-weight:700;color:#0F2C59;padding-top:7px;}</style>"
RETURN css & "<div class='box'><div class='hdr'>Ranking de NPS y Satisfacción por Sucursal</div><table><thead><tr><th>Sucursal</th><th style='text-align:center'>Encuestas</th><th>% Promotores</th><th>% Detractores</th><th style='text-align:center'>Score NPS</th><th style='text-align:center'>Estado</th></tr></thead><tbody>" & rowsHtml & "</tbody><tfoot><tr><td>Total General</td><td class='ctr'>" & FORMAT([Total Encuestas], "#,##0") & "</td><td style='text-align:right'>" & FORMAT([% Promotores], "0.0%") & "</td><td style='text-align:right'>" & FORMAT([% Detractores], "0.0%") & "</td><td class='ctr'>" & FORMAT([Score NPS], "0") & " pts</td><td></td></tr></tfoot></table></div>"
```
</details>

![Captura Real — HTML_Tabla_Ranking_NPS_P3](assets/screenshots/03_experiencia_nps.png)

### 📁 06. Tooltips Narrativos y Autor (6 medidas)

#### ⚡ `HTML_TT_1_Desembolsos`
- **Descripción:** Tooltip narrativo con Ratio Recuperación/Desembolso, Cartera Activa, Créditos y diagnóstico de flujo.
- **Ubicación / Uso:** Tooltip enlazado a `p1_chart_desembolsos` (Página 1).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_TT_1_Desembolsos =
VAR mes = COALESCE(SELECTEDVALUE(Dim_Tiempo[Mes_Nombre]), "Período Seleccionado")
VAR mes = COALESCE(SELECTEDVALUE(Dim_Tiempo[Mes_Nombre]), "Período Seleccionado")
VAR ratio = DIVIDE([Total Recuperación], [Total Desembolsos], 0)
VAR cart = "$" & FORMAT([Cartera Total] / 1000000, "#,##0.0") & "M"
VAR cred = FORMAT([Créditos Activos], "#,##0")
VAR mora = FORMAT([Índice de Morosidad], "0.00%")
VAR insight = IF(ratio >= 0.65, "✅ Flujo saludable: la recuperación cubre el " & FORMAT(ratio, "0.0%") & " de los desembolsos del mes.", "⚠️ Atención: los desembolsos superan ampliamente la recuperación (" & FORMAT(ratio, "0.0%") & ").")
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.card{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #CBD5E1;border-top:4px solid var(--acc);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;justify-content:space-between;}.hdr{display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #F1F5F9;padding-bottom:6px;}.ttl{font-size:13px;font-weight:800;color:#0F2C59;}.tag{font-size:10px;font-weight:700;padding:2px 8px;border-radius:10px;background:#EFF6FF;color:#1D4ED8;}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:8px 0;}.kpi{background:#F8FAFC;border:1px solid #E2E8F0;border-radius:7px;padding:6px 8px;}.kl{font-size:10px;color:#475569;font-weight:600;}.kv{font-size:15px;font-weight:800;color:#0F2C59;margin-top:2px;}.story{background:#F0FDFA;border-left:3px solid #0D9488;padding:7px 9px;border-radius:4px;font-size:10.5px;color:#134E4A;line-height:1.35;}</style>"
RETURN css & "<div class='card' style='--acc:#1D4ED8'><div class='hdr'><span class='ttl'>📅 " & mes & "</span><span class='tag'>Flujo de Cartera</span></div><div class='grid'>" &
    "<div class='kpi'><div class='kl'>🔄 Ratio Recup./Desemb.</div><div class='kv'>" & FORMAT(ratio, "0.0%") & "</div></div>" &
    "<div class='kpi'><div class='kl'>🏦 Cartera Activa</div><div class='kv'>" & cart & "</div></div>" &
    "<div class='kpi'><div class='kl'>💳 Créditos Activos</div><div class='kv'>" & cred & "</div></div>" &
    "<div class='kpi'><div class='kl'>📉 Morosidad Mes</div><div class='kv'>" & mora & "</div></div>" &
"</div><div class='story'>" & insight & "</div></div>"
```
</details>

![Captura Real — HTML_TT_1_Desembolsos](assets/screenshots/tt1_desembolsos.png)

#### ⚡ `HTML_TT_2_Productos`
- **Descripción:** Tooltip narrativo con Tasa de Interés Anual, Plazo Promedio, Morosidad y Créditos del producto.
- **Ubicación / Uso:** Tooltip enlazado a `p1_donut_productos` (Página 1).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_TT_2_Productos =
VAR prod = COALESCE(SELECTEDVALUE(Dim_Productos[Producto]), "Portafolio Global")
VAR prod = COALESCE(SELECTEDVALUE(Dim_Productos[Producto]), "Portafolio Global")
VAR tasa = COALESCE(AVERAGE(Dim_Productos[Tasa_Interes_Anual]), 0)
VAR plazo = COALESCE(AVERAGE(Dim_Productos[Plazo_Meses_Prom]), 0)
VAR mora = [Índice de Morosidad]
VAR cred = FORMAT([Créditos Activos], "#,##0")
VAR insight = "💡 " & prod & " opera con tasa prom. de " & FORMAT(tasa, "0.0%") & " a " & FORMAT(plazo, "0") & " meses y morosidad de " & FORMAT(mora, "0.00%") & "."
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.card{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #CBD5E1;border-top:4px solid var(--acc);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;justify-content:space-between;}.hdr{display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #F1F5F9;padding-bottom:6px;}.ttl{font-size:13px;font-weight:800;color:#0F2C59;}.tag{font-size:10px;font-weight:700;padding:2px 8px;border-radius:10px;background:#EFF6FF;color:#1D4ED8;}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:8px 0;}.kpi{background:#F8FAFC;border:1px solid #E2E8F0;border-radius:7px;padding:6px 8px;}.kl{font-size:10px;color:#475569;font-weight:600;}.kv{font-size:15px;font-weight:800;color:#0F2C59;margin-top:2px;}.story{background:#F0FDFA;border-left:3px solid #0D9488;padding:7px 9px;border-radius:4px;font-size:10.5px;color:#134E4A;line-height:1.35;}</style>"
RETURN css & "<div class='card' style='--acc:#0F2C59'><div class='hdr'><span class='ttl'>📦 " & prod & "</span><span class='tag'>Perfil Financiero</span></div><div class='grid'>" &
    "<div class='kpi'><div class='kl'>📈 Tasa Interés Anual</div><div class='kv'>" & FORMAT(tasa, "0.0%") & "</div></div>" &
    "<div class='kpi'><div class='kl'>⏳ Plazo Promedio</div><div class='kv'>" & FORMAT(plazo, "0") & " meses</div></div>" &
    "<div class='kpi'><div class='kl'>📉 Morosidad Producto</div><div class='kv'>" & FORMAT(mora, "0.00%") & "</div></div>" &
    "<div class='kpi'><div class='kl'>👥 Créditos Activos</div><div class='kv'>" & cred & "</div></div>" &
"</div><div class='story'>" & insight & "</div></div>"
```
</details>

![Captura Real — HTML_TT_2_Productos](assets/screenshots/tt2_productos.png)

#### ⚡ `HTML_TT_3_Antiguedad`
- **Descripción:** Tooltip narrativo NIIF 9 con Días Mora Promedio, Provisiones, Cobertura y Calificación.
- **Ubicación / Uso:** Tooltip enlazado a `p1_bar_antiguedad` (Página 1).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_TT_3_Antiguedad =
VAR tramo = COALESCE(SELECTEDVALUE(Dim_Riesgo_Mora[Tramo_Mora]), "Tramo Vencido")
VAR tramo = COALESCE(SELECTEDVALUE(Dim_Riesgo_Mora[Tramo_Mora]), "Tramo Vencido")
VAR dias = FORMAT([Días Mora Promedio], "0") & " días"
VAR prov = "$" & FORMAT([Provisiones NIIF 9] / 1000000, "#,##0.0") & "M"
VAR cob = FORMAT([Cobertura de Riesgo], "0.0%")
VAR calif = COALESCE(SELECTEDVALUE(Dim_Riesgo_Mora[Calificacion_Riesgo]), "B-E")
VAR insight = "🛡️ Tramo " & tramo & " (Calificación " & calif & "): cobertura prudencial NIIF 9 de " & cob & " sobre la deuda vencida."
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.card{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #CBD5E1;border-top:4px solid var(--acc);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;justify-content:space-between;}.hdr{display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #F1F5F9;padding-bottom:6px;}.ttl{font-size:13px;font-weight:800;color:#0F2C59;}.tag{font-size:10px;font-weight:700;padding:2px 8px;border-radius:10px;background:#EFF6FF;color:#1D4ED8;}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:8px 0;}.kpi{background:#F8FAFC;border:1px solid #E2E8F0;border-radius:7px;padding:6px 8px;}.kl{font-size:10px;color:#475569;font-weight:600;}.kv{font-size:15px;font-weight:800;color:#0F2C59;margin-top:2px;}.story{background:#F0FDFA;border-left:3px solid #0D9488;padding:7px 9px;border-radius:4px;font-size:10.5px;color:#134E4A;line-height:1.35;}</style>"
RETURN css & "<div class='card' style='--acc:#EA580C'><div class='hdr'><span class='ttl'>⏰ Mora: " & tramo & "</span><span class='tag'>Riesgo NIIF 9</span></div><div class='grid'>" &
    "<div class='kpi'><div class='kl'>📆 Días Mora Prom.</div><div class='kv'>" & dias & "</div></div>" &
    "<div class='kpi'><div class='kl'>🏦 Provisiones NIIF 9</div><div class='kv'>" & prov & "</div></div>" &
    "<div class='kpi'><div class='kl'>🛡️ Cobertura Riesgo</div><div class='kv'>" & cob & "</div></div>" &
    "<div class='kpi'><div class='kl'>🏷️ Calificación</div><div class='kv'>" & calif & "</div></div>" &
"</div><div class='story'>" & insight & "</div></div>"
```
</details>

![Captura Real — HTML_TT_3_Antiguedad](assets/screenshots/tt3_antiguedad.png)

#### ⚡ `HTML_TT_4_Mora_Productos`
- **Descripción:** Tooltip narrativo de severidad por crédito: Deuda Vencida, Provisiones, Castigada y Cobertura.
- **Ubicación / Uso:** Tooltip enlazado a `p2_bar_mora_prod` (Página 2).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_TT_4_Mora_Productos =
VAR prod = COALESCE(SELECTEDVALUE(Dim_Productos[Producto]), "Todos los Créditos")
VAR prod = COALESCE(SELECTEDVALUE(Dim_Productos[Producto]), "Todos los Créditos")
VAR dv = "$" & FORMAT([Deuda Vencida] / 1000000, "#,##0.0") & "M"
VAR prov = "$" & FORMAT([Provisiones NIIF 9] / 1000000, "#,##0.0") & "M"
VAR cast = "$" & FORMAT([Cartera Castigada] / 1000000, "#,##0.0") & "M"
VAR cob = FORMAT([Cobertura de Riesgo], "0.0%")
VAR insight = "🔍 En " & prod & ", las provisiones NIIF 9 (" & prov & ") respaldan el " & cob & " de la deuda vencida (" & dv & ")."
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.card{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #CBD5E1;border-top:4px solid var(--acc);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;justify-content:space-between;}.hdr{display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #F1F5F9;padding-bottom:6px;}.ttl{font-size:13px;font-weight:800;color:#0F2C59;}.tag{font-size:10px;font-weight:700;padding:2px 8px;border-radius:10px;background:#EFF6FF;color:#1D4ED8;}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:8px 0;}.kpi{background:#F8FAFC;border:1px solid #E2E8F0;border-radius:7px;padding:6px 8px;}.kl{font-size:10px;color:#475569;font-weight:600;}.kv{font-size:15px;font-weight:800;color:#0F2C59;margin-top:2px;}.story{background:#F0FDFA;border-left:3px solid #0D9488;padding:7px 9px;border-radius:4px;font-size:10.5px;color:#134E4A;line-height:1.35;}</style>"
RETURN css & "<div class='card' style='--acc:#DC2626'><div class='hdr'><span class='ttl'>⚠️ Riesgo: " & prod & "</span><span class='tag'>Severidad</span></div><div class='grid'>" &
    "<div class='kpi'><div class='kl'>💸 Deuda Vencida</div><div class='kv'>" & dv & "</div></div>" &
    "<div class='kpi'><div class='kl'>🏦 Provisiones NIIF 9</div><div class='kv'>" & prov & "</div></div>" &
    "<div class='kpi'><div class='kl'>✂️ Cartera Castigada</div><div class='kv'>" & cast & "</div></div>" &
    "<div class='kpi'><div class='kl'>🛡️ Cobertura</div><div class='kv'>" & cob & "</div></div>" &
"</div><div class='story'>" & insight & "</div></div>"
```
</details>

![Captura Real — HTML_TT_4_Mora_Productos](assets/screenshots/tt4_mora_productos.png)

#### ⚡ `HTML_TT_5_Canales_NPS`
- **Descripción:** Tooltip narrativo de Voz del Cliente: Tiempo de Respuesta (hrs), Score vs Meta, Promotores y Detractores.
- **Ubicación / Uso:** Tooltip enlazado a `p3_bar_canal` (Página 3).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_TT_5_Canales_NPS =
VAR canal = COALESCE(SELECTEDVALUE(Dim_Canales[Canal]), "Todos los Canales")
VAR canal = COALESCE(SELECTEDVALUE(Dim_Canales[Canal]), "Todos los Canales")
VAR nps = [Score NPS]
VAR meta = COALESCE(AVERAGE(Dim_Canales[Meta_NPS]), 65)
VAR hrs = COALESCE(AVERAGE(Fact_Encuestas_NPS[Tiempo_Respuesta_Hrs]), 0)
VAR prom = FORMAT([% Promotores], "0.0%")
VAR det = FORMAT([% Detractores], "0.0%")
VAR insight = IF(nps >= meta, "🌟 " & canal & " supera su meta de " & FORMAT(meta, "0") & " pts con respuesta promedio de " & FORMAT(hrs, "0.0") & " hrs.", "📌 " & canal & " está por debajo de su meta (" & FORMAT(meta, "0") & " pts); priorizar reducción de tiempos (" & FORMAT(hrs, "0.0") & " hrs).")
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.card{position:fixed;inset:0;width:100%;height:100%;background:#FFFFFF;border:1px solid #CBD5E1;border-top:4px solid var(--acc);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;justify-content:space-between;}.hdr{display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #F1F5F9;padding-bottom:6px;}.ttl{font-size:13px;font-weight:800;color:#0F2C59;}.tag{font-size:10px;font-weight:700;padding:2px 8px;border-radius:10px;background:#EFF6FF;color:#1D4ED8;}.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:8px 0;}.kpi{background:#F8FAFC;border:1px solid #E2E8F0;border-radius:7px;padding:6px 8px;}.kl{font-size:10px;color:#475569;font-weight:600;}.kv{font-size:15px;font-weight:800;color:#0F2C59;margin-top:2px;}.story{background:#F0FDFA;border-left:3px solid #0D9488;padding:7px 9px;border-radius:4px;font-size:10.5px;color:#134E4A;line-height:1.35;}</style>"
RETURN css & "<div class='card' style='--acc:#0D9488'><div class='hdr'><span class='ttl'>📱 Canal: " & canal & "</span><span class='tag'>Voz del Cliente</span></div><div class='grid'>" &
    "<div class='kpi'><div class='kl'>⏱️ Tiempo Respuesta</div><div class='kv'>" & FORMAT(hrs, "0.0") & " hrs</div></div>" &
    "<div class='kpi'><div class='kl'>🎯 Score vs Meta</div><div class='kv'>" & FORMAT(nps, "0") & " / " & FORMAT(meta, "0") & "</div></div>" &
    "<div class='kpi'><div class='kl'>👍 Promotores</div><div class='kv'>" & prom & "</div></div>" &
    "<div class='kpi'><div class='kl'>⚠️ Detractores</div><div class='kv'>" & det & "</div></div>" &
"</div><div class='story'>" & insight & "</div></div>"
```
</details>

![Captura Real — HTML_TT_5_Canales_NPS](assets/screenshots/tt5_canales_nps.png)

#### ⚡ `HTML_Pagina_Autor_JPV`
- **Descripción:** Tarjeta oficial del Autor (Ing. Juancito Peña Vizcaíno) con avatar, badges, biografía y stack con iconos reales Devicon.
- **Ubicación / Uso:** Página 4 (`page_autor` / `pa_autor_card`).
- **Técnica:** Visual `HTML Content` full-bleed (`position:fixed;inset:0;width:100%;height:100%`) con `INT(ROUND(..., 0))` inmune a coma decimal regional.
<details><summary>📜 Ver código DAX + HTML/CSS completo</summary>

```dax
HTML_Pagina_Autor_JPV =
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.wrap{position:fixed;inset:0;width:100%;height:100%;background:#F3F4F6;padding:12px;display:flex;flex-direction:column;}.card{background:#FFFFFF;border:2px solid #0F2C59;border-radius:12px;padding:22px 26px;box-shadow:6px 6px 0px #0F2C59;flex:1;display:flex;flex-direction:column;justify-content:space-between;}.top{display:flex;align-items:center;gap:18px;border-bottom:2px solid #E5E7EB;padding-bottom:14px;}.av{width:88px;height:88px;border-radius:50%;border:3px solid #0F2C59;box-shadow:4px 4px 0px #0D9488;object-fit:cover;}.name{font-size:25px;font-weight:800;color:#0F2C59;margin-bottom:6px;}.badges{display:flex;flex-wrap:wrap;gap:6px;}.b{font-size:11.5px;font-weight:700;padding:3px 10px;border-radius:6px;}.b1{background:#0F172A;color:#FFFFFF;}.b2{background:#DC2626;color:#FFFFFF;}.b3{background:#1D4ED8;color:#FFFFFF;}.b4{background:#FACC15;color:#0F172A;}.bio{font-size:15.5px;color:#0F172A;line-height:1.65;margin:14px 0 12px 0;font-weight:500;}.bio p{margin-bottom:10px;}.stack-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px 18px;margin-top:6px;}.sg-ttl{font-size:11.5px;font-weight:800;color:#0F2C59;margin-bottom:5px;}.pills{display:flex;flex-wrap:wrap;gap:6px;}.tp{display:inline-flex;align-items:center;gap:5px;background:#F8FAFC;border:1.5px solid #CBD5E1;color:#0F172A;font-size:11.5px;font-weight:700;padding:4px 9px;border-radius:6px;}.tp img{width:15px;height:15px;object-fit:contain;}.bottom{display:grid;grid-template-columns:1.15fr 1fr;gap:18px;border-top:2px solid #E5E7EB;padding-top:14px;align-items:center;}.contact{font-size:13px;color:#1E293B;line-height:1.7;}.social-slot{height:84px;width:100%;}</style>"
VAR css = "<style>*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',sans-serif;}.wrap{position:fixed;inset:0;width:100%;height:100%;background:#F3F4F6;padding:12px;display:flex;flex-direction:column;}.card{background:#FFFFFF;border:2px solid #0F2C59;border-radius:12px;padding:22px 26px;box-shadow:6px 6px 0px #0F2C59;flex:1;display:flex;flex-direction:column;justify-content:space-between;}.top{display:flex;align-items:center;gap:18px;border-bottom:2px solid #E5E7EB;padding-bottom:14px;}.av{width:88px;height:88px;border-radius:50%;border:3px solid #0F2C59;box-shadow:4px 4px 0px #0D9488;object-fit:cover;}.name{font-size:25px;font-weight:800;color:#0F2C59;margin-bottom:6px;}.badges{display:flex;flex-wrap:wrap;gap:6px;}.b{font-size:11.5px;font-weight:700;padding:3px 10px;border-radius:6px;}.b1{background:#0F172A;color:#FFFFFF;}.b2{background:#DC2626;color:#FFFFFF;}.b3{background:#1D4ED8;color:#FFFFFF;}.b4{background:#FACC15;color:#0F172A;}.bio{font-size:15.5px;color:#0F172A;line-height:1.65;margin:14px 0 12px 0;font-weight:500;}.bio p{margin-bottom:10px;}.stack-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px 18px;margin-top:6px;}.sg-ttl{font-size:11.5px;font-weight:800;color:#0F2C59;margin-bottom:5px;}.pills{display:flex;flex-wrap:wrap;gap:6px;}.tp{display:inline-flex;align-items:center;gap:5px;background:#F8FAFC;border:1.5px solid #CBD5E1;color:#0F172A;font-size:11.5px;font-weight:700;padding:4px 9px;border-radius:6px;}.tp img{width:15px;height:15px;object-fit:contain;}.bottom{display:grid;grid-template-columns:1.15fr 1fr;gap:18px;border-top:2px solid #E5E7EB;padding-top:14px;align-items:center;}.contact{font-size:13px;color:#1E293B;line-height:1.7;}.social-slot{height:84px;width:100%;}</style>"
RETURN css & "<div class='wrap'><div class='card'><div>" &
    "<div class='top'><img class='av' src='https://avatars.githubusercontent.com/u/38921558?v=4' alt='Ing. Juancito Peña Vizcaíno'/><div><div class='name'>Ing. Juancito Peña Vizcaíno</div><div class='badges'><span class='b b1'>Data Analyst</span><span class='b b2'>Full Stack Dev</span><span class='b b3'>AI &amp; API Expert</span><span class='b b4'>Líder I+D+i</span></div></div></div>" &
    "<div class='bio'><p><strong>Ingeniero en Sistemas y Computación</strong> con Postgrado en <strong>Ingeniería de Software</strong> y Maestría en <strong>Sistemas Mención Gerencial</strong> (<em>Universidad Dominicana O&amp;M</em>). Con más de <strong>15 años de trayectoria</strong>, transformo problemas de alta complejidad en soluciones escalables de Business Intelligence, Arquitectura de Datos e <strong>I+D+i en IA Generativa (RAG / LLMs / Agentes Autónomos)</strong>.</p><p>🔬 <strong>Mi motor es el aprendizaje a través de los retos:</strong> me apasionan los casos de uso reales, las pruebas técnicas rigurosas y el diseño de soluciones directas de ingeniería. 🎓 Como <strong>docente universitario</strong> y creador del canal educativo <strong>@JuancitoDevV</strong>, comparto conocimiento práctico para acercar la tecnología a problemas reales. 🚀</p></div>" &
    "<div class='stack-grid'>" &
        "<div><div class='sg-ttl'>🖥️ Frontend &amp; Web:</div><div class='pills'><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg'/>HTML5</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg'/>CSS3</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg'/>JavaScript</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg'/>React</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg'/>Next.js</span></div></div>" &
        "<div><div class='sg-ttl'>⚙️ Backend &amp; Multiplataforma:</div><div class='pills'><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg'/>C#</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dot-net/dot-net-original.svg'/>.NET / MAUI</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg'/>Python</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg'/>PHP</span></div></div>" &
        "<div><div class='sg-ttl'>📊 Data Analytics &amp; Bases de Datos:</div><div class='pills'><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg'/>SQL Server</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg'/>PostgreSQL</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg'/>MySQL</span><span class='tp'>📊 Power BI / DAX</span></div></div>" &
        "<div><div class='sg-ttl'>🤖 IA + APIs &amp; Despliegue (I+D+i):</div><div class='pills'><span class='tp'>🔌 APIs REST</span><span class='tp'>🧠 IA + LLMs (RAG)</span><span class='tp'>🤖 Agentes IA</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg'/>Git</span><span class='tp'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg'/>GitHub</span></div></div>" &
    "</div>" &
"</div><div class='bottom'><div class='contact'><strong>🏛️ Proyecto:</strong> Reporte Ejecutivo Bancario 2025–2026<br/><strong>📧 Correo:</strong> juancito.pena@gmail.com &nbsp;•&nbsp; <strong>🎓 YouTube:</strong> @JuancitoDevV<br/><strong>© 2026 Ing. Juancito Peña Vizcaíno</strong> — Todos los derechos reservados.</div><div class='social-slot'></div></div></div></div>"
	let
	    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i45WMlSKjQUA", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [_Dummy = _t]),
	    Tipos = Table.TransformColumnTypes(Origen,{{"_Dummy", Int64.Type}})
	in
	    Tipos
```
</details>

![Captura Real — HTML_Pagina_Autor_JPV](assets/screenshots/04_pagina_autor.png)

---

## 🧠 7. Toma de Decisiones & Cuestionario de Prueba Técnica (20 Preguntas)

Este repositorio incluye un **Cuestionario de Evaluación Técnica (20 Preguntas + Respuestas Exactas verificadas con los datos, filtros y medidas del dashboard)** en formatos editables y listos para imprimir:
- 📄 Word editable: [Cuestionario_Prueba_Tecnica_Bancario_20_Preguntas.docx](Cuestionario_Prueba_Tecnica_Bancario_20_Preguntas.docx)
- 📕 PDF ejecutivo: [Cuestionario_Prueba_Tecnica_Bancario_20_Preguntas.pdf](Cuestionario_Prueba_Tecnica_Bancario_20_Preguntas.pdf)

### 🚀 Cómo Ejecutar el Proyecto Localmente
1. Clona este repositorio.
2. Abre `Reporte_Bancario_Ejecutivo_2026.pbip` en **Power BI Desktop** (versión 2025/2026+).
3. Si cambiaste la ruta de la carpeta, ve a **Transformar datos → Editar parámetros → `RutaCarpeta`** y pega la ruta local terminada en `\`.
4. Haz clic en **Actualizar (Refresh)**.

---

## 👨‍💻 Autor

**Ing. Juancito Peña Vizcaíno** — *Ingeniero en Sistemas y Computación | Postgrado en Ingeniería de Software | Maestría en Sistemas Mención Gerencial (O&M)*  
- 🔗 [LinkedIn](https://www.linkedin.com/in/juancitope%C3%B1a/) • 💻 [GitHub](https://github.com/JUANCITOPENA) • ▶️ [YouTube @JuancitoDevV](https://www.youtube.com/@JuancitoDevV) • 📸 [Instagram](https://www.instagram.com/juancito.pena.v/) • 📘 [Facebook](https://www.facebook.com/juancito.p.v) • 📧 `juancito.pena@gmail.com`
