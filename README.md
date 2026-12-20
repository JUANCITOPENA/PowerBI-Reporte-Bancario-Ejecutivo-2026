# 🏦 Reporte Ejecutivo Bancario 360° — Créditos, Cartera, Riesgo NIIF 9 y NPS (2025–2026)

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

```mermaid
erDiagram
    Dim_Tiempo ||--o{ Fact_Cartera_Creditos : "ID_Fecha (1:*)"
    Dim_Tiempo ||--o{ Fact_Encuestas_NPS : "ID_Fecha (1:*)"
    Dim_Sucursales ||--o{ Fact_Cartera_Creditos : "ID_Sucursal (1:*)"
    Dim_Sucursales ||--o{ Fact_Encuestas_NPS : "ID_Sucursal (1:*)"
    Dim_Productos ||--o{ Fact_Cartera_Creditos : "ID_Producto (1:*)"
    Dim_Productos ||--o{ Fact_Encuestas_NPS : "ID_Producto (1:*)"
    Dim_Clientes ||--o{ Fact_Cartera_Creditos : "ID_Cliente (1:*)"
    Dim_Clientes ||--o{ Fact_Encuestas_NPS : "ID_Cliente (1:*)"
    Dim_Riesgo_Mora ||--o{ Fact_Cartera_Creditos : "ID_Riesgo (1:*)"
    Dim_Canales ||--o{ Fact_Encuestas_NPS : "ID_Canal (1:*)"
```

---

## 🖼️ 4. Recorrido Visual del Dashboard (4 Páginas + Menú Lateral Vertical)

### Página 1 — 📊 Resumen Ejecutivo
![Resumen Ejecutivo](assets/screenshots/01_resumen_ejecutivo.png)
- **Banner KPI 1×5 (`HTML_KPI_Banner_P1`):** Cartera Total, Créditos Activos, Índice de Morosidad, Deuda Vencida y Score NPS con variaciones YoY/MoM y color semafórico.
- **Gráficos Nativos:** Combo *Desembolsos vs. Recuperación Mensual*, **Donut Chart nativo con `Valor central` (`$485.2M Total`)**, Barras *Antigüedad de Deuda Vencida* (`ID_Riesgo > 1`), *Gauge NPS* y *Desglose NPS %*.
- **Tabla Pixel-Perfect (`HTML_Tabla_Sucursales_P1`):** Barras de progreso proporcionales y píldoras de estado (`Óptimo` / `Estable` / `Alerta`).

### Página 2 — 🛡️ Riesgo Crediticio y Morosidad NIIF 9
![Riesgo Crediticio](assets/screenshots/02_riesgo_crediticio.png)
- **Banner KPI 1×5 (`HTML_KPI_Banner_P2`):** Deuda Vencida, Morosidad, Provisiones NIIF 9, Cobertura de Riesgo y Cartera Castigada.
- **Gráficos Nativos + HTML:** Combo apilado mensual por tramo, *Morosidad por Tipo de Crédito*, **Matriz Mapa de Calor (`HTML_Matriz_Riesgo_P2`)**, **Tabla Mora Crítica +90 días (`HTML_Tabla_Mora_Critica_P2`)** y *Embudo de Cobranza*.

### Página 3 — 💚 Experiencia del Cliente (NPS)
![Experiencia NPS](assets/screenshots/03_experiencia_nps.png)
- **Banner KPI 1×5 (`HTML_KPI_Banner_P3`):** Score NPS Global, % Promotores, % Pasivos, % Detractores y Encuestas Respondidas.
- **Gráficos Nativos + HTML:** Combo *Evolución NPS y Volumen*, Barras 100% apiladas por Canal, *Motivos de Detracción*, **Tabla Ranking Sucursales (`HTML_Tabla_Ranking_NPS_P3`)**, *Gauge NPS* y *NPS por Producto*.

### Página 4 — 👨‍💻 Autor & Canales Oficiales
![Página Autor](assets/screenshots/04_pagina_autor.png)
- Tarjeta oficial de **Ing. Juancito Peña Vizcaíno** (`HTML_Pagina_Autor_JPV`) con iconos reales Devicon del stack tecnológico y 5 botones nativos de redes sociales con navegación `WebUrl`.

---

## 💬 5. Los 5 Tooltips Narrativos (Storytelling Contextual)

Cada gráfico clave cuenta con una **página Tooltip dedicada (`360×220`, fondo blanco `#FFFFFF`, oculta en navegación)** que aporta métricas complementarias que no se muestran en el visual principal:

| TT1 — Desembolsos vs. Recup (P1) | TT2 — Cartera Producto (P1) | TT3 — Antigüedad Mora (P1) |
| :---: | :---: | :---: |
| ![TT1](assets/screenshots/tt1_desembolsos.png) | ![TT2](assets/screenshots/tt2_productos.png) | ![TT3](assets/screenshots/tt3_antiguedad.png) |

| TT4 — Mora por Crédito (P2) | TT5 — NPS por Canal (P3) |
| :---: | :---: |
| ![TT4](assets/screenshots/tt4_mora_productos.png) | ![TT5](assets/screenshots/tt5_canales_nps.png) |

---

## 🧮 6. Catálogo de Medidas DAX y Visuales HTML Content

Todas las **60 medidas** residen en `_Medidas_DAX` ([_Medidas_DAX.tmdl](Reporte_Bancario_Ejecutivo_2026.SemanticModel/definition/tables/_Medidas_DAX.tmdl)) organizadas en 6 carpetas:

- **`01. Cartera y Ejecutivas`:** `Cartera Total`, `Créditos Activos`, `Total Desembolsos`, `Total Recuperación`, `Tendencia Recuperación`, `Cartera Año Anterior`, `Var Cartera YoY %`, `Créditos Año Anterior`, `Var Créditos YoY %`.
- **`02. Riesgo Crediticio y Morosidad`:** `Deuda Vencida`, `Índice de Morosidad`, `Var Morosidad pp`, `Var Deuda Vencida MoM %`, `Provisiones NIIF 9`, `Cobertura de Riesgo`, `Cartera Castigada`, `Días Mora Promedio`.
- **`03. Experiencia del Cliente (NPS)`:** `Total Encuestas`, `Score NPS`, `% Promotores`, `% Pasivos`, `% Detractores`, `Meta NPS Global`, `Var NPS vs Meta`.
- **`04. Storytelling, Etiquetas y Formato Condicional`:** `Estado Sucursal` + 12 etiquetas dinámicas con flechas UNICODE (`▲`/`▼`).
- **`05. Visuales HTML Content`:** `HTML_KPI_Banner_P1/P2/P3`, `HTML_Tabla_Sucursales_P1`, `HTML_Matriz_Riesgo_P2`, `HTML_Tabla_Mora_Critica_P2`, `HTML_Tabla_Ranking_NPS_P3` (todos con `position:fixed;inset:0;width:100%;height:100%;` full-bleed e `INT(ROUND(..., 0))` inmune a configuración regional).
- **`06. Tooltips Narrativos y Autor`:** `HTML_TT_1_Desembolsos` a `HTML_TT_5_Canales_NPS` y `HTML_Pagina_Autor_JPV`.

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
