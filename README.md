# Business_Intelligence

# Análisis de desempeño comercial y optimización de operaciones en e-commerce

Proyecto de **Business Intelligence** desarrollado para **Datawise Consulting** (Comisión 26227, diciembre de 2026) sobre un dataset consolidado de **3.000 operaciones** del período **31/01/2024 – 30/12/2024**.

---

## Tabla de contenidos

- [Resumen ejecutivo](#resumen-ejecutivo)
- [Arquitectura y recursos del proyecto](#arquitectura-y-recursos-del-proyecto)
- [Hallazgos principales](#hallazgos-principales)
- [Recomendaciones estratégicas](#recomendaciones-estratégicas)
- [Acceso a resumen online](#Pagina-web)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Autoría](#autoría)

---

## Resumen ejecutivo

El análisis evalúa la operación comercial de un e-commerce contrastando el volumen bruto total (**$103.144,19** en 3.000 órdenes; ticket promedio global de **$34,38**) frente a los ingresos efectivos generados por ventas completadas (**$87.729,89** en 2.523 órdenes, equivalentes al **84,1%** de conversión; ticket efectivo de **$34,77**).

A su vez, se cuantifican **$14.985,96** retenidos en **467 operaciones pendientes (15,6%)** y una tasa marginal de cancelaciones del **0,33% (10 órdenes)**, sobre una base activa de **326 clientes** (frecuencia media de **7,74 compras/año**, **100% de recurrencia** con al menos 2 compras anuales y **LTV de $269,11**).

---

## Arquitectura y recursos del proyecto

* **Normalización y modelado:** Limpieza, estandarización y consolidación de tablas en Google Sheets.
* **Tablero interactivo (Looker Studio):** Visualización segmentada por fecha, categoría, región y estado de venta, con paleta cromática estandarizada (`#155f82`, `#447f9b`, `#5b8ea7`, `#b3cbd6`, `#46bdc6`, `#842adf` y acentos `#f2cc8f`, `#f4a28c`, `#e06d53`, `#f7f5f2`).
  * [Abrir Dashboard Interactivo en Looker Studio](https://lookerstudio.google.com/reporting/960e6e3f-353b-4804-a1f7-204b86418357)
* **Informe ejecutivo anexo:** Documento con contexto de negocio, guía de lectura de franjas del tablero, hallazgos cuantitativos y matriz de acción.
* **Reporte visual HTML:** Versión web autocontenida con tarjetas de KPIs, gráficos y tabla de categorías.

---

## Hallazgos principales

### 1. Panorama operativo y ventas pendientes
* **Conversión efectiva:** 2.523 órdenes completadas (**84,1%**) aportan **$87.729,89** en ingresos efectivos.
* **Cartera por conciliar:** 467 órdenes pendientes (**15,6%**) mantienen **$14.985,96** sin liquidar, mientras que las cancelaciones representan solo **0,33%** (10 órdenes).
* **Fidelidad de clientes:** Los 326 clientes activos realizan al menos 2 compras al año, con un promedio de 7,74 órdenes y un LTV de **$269,11**.

### 2. Desempeño geográfico
* **Concentración territorial:** **Buenos Aires** lidera con el **36,5%** de los ingresos efectivos (**$32.039,01** y 111 clientes activos). Junto con **Centro** y **Patagonia**, concentra el **73,5%** de la facturación efectiva.
* **Ticket y fricción regional:** **NOA** exhibe el ticket promedio más alto (**$40,49** con 7 clientes activos), mientras que **Patagonia** presenta una fricción del **18,1%** en órdenes pendientes.

### 3. Estacionalidad y medios de pago
* **Comportamiento mensual:** Enero registra únicamente 7 operaciones el día 31 (muestra no representativa del mes completo). A partir de febrero, los ingresos efectivos mensuales se estabilizan entre **$7.000 y $8.870**, con picos en **diciembre ($8.868,51)**, **marzo ($8.837,72)** y **junio ($8.605,66)**.
* **Canales de cobro:** **Mercado Pago** (**30,0%**; **$26.326,25**) y **Transferencia bancaria** (**25,1%**; **$22.053,22**) concentran el **55,1%** de los ingresos efectivos. **Transferencia** registra la mayor fricción con **18,9% de órdenes pendientes ($5.276,34)**, seguida por **Mercado Pago (15,8%)**. **Tarjeta de débito** encabeza la efectividad de cierre (**86,9%**), mientras que **Tarjeta de crédito** tiene baja participación (**8,8%**).

### 4. Mix comercial y categorías
* **Categorías motor:** **Carnicería** encabeza la facturación con **$23.482,51** (**26,8%**) y un ticket promedio de **$62,12** (impulsada por **Asado**, **Milanesa** y **Pollo**). El Top 3 —**Carnicería**, **Lácteos** ($13.374,94; **15,2%**) y **Congelados** ($12.808,33; **14,6%**)— reúne el **56,6%** de los ingresos efectivos, seguido por **Panadería** (**12,7%**) y **Bebidas** (**11,6%**).
* **Tráfico y rotación:** **Frutas y verduras** (**7,4%**; ticket de **$17,68**) aporta alta recurrencia de compra, junto a **Galletitas y snacks** (**6,8%**) y **Conservas** (**4,9%**). Entre los productos tractores destacan **Pizza congelada**, **Queso rallado**, **Queso cremoso** y **Cerveza**, mientras que ítems de menor facturación como **Lentejas**, **Zanahorias**, **Medialunas**, **Garbanzos** y **Cebolla** ofrecen oportunidades de venta cruzada.

| Categoría | Órdenes | Unidades | Ingresos efectivos | Ticket promedio | Participación |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Carnicería | 378 | 974 | $23.482,51 | $62,12 | 26,8% |
| Lácteos | 371 | 967 | $13.374,94 | $36,05 | 15,2% |
| Congelados | 353 | 893 | $12.808,33 | $36,28 | 14,6% |
| Panadería | 370 | 960 | $11.161,28 | $30,17 | 12,7% |
| Bebidas | 367 | 954 | $10.155,30 | $27,67 | 11,6% |
| Frutas y verduras | 366 | 922 | $6.471,06 | $17,68 | 7,4% |
| Galletitas y snacks | 360 | 925 | $5.986,22 | $16,63 | 6,8% |
| Conservas | 361 | 936 | $4.290,25 | $11,88 | 4,9% |

---

## Recomendaciones estratégicas

1. **Recuperación de cartera pendiente ($14.985,96):** Automatizar recordatorios y validación ágil en **Transferencia** (18,9% pendiente; $5.276,34) y **Mercado Pago** (15,8%) dentro de las primeras 24–48 horas.
2. **Venta cruzada sobre productos tractor:** Combinar **Carnicería** (**Asado**, **Milanesa**, **Pollo**) con **Bebidas** (**Cerveza**), **Panadería** y artículos de menor rotación (**Lentejas**, **Zanahorias**, **Medialunas**, **Garbanzos**, **Cebolla**) para elevar el ticket y cuidar el stock.
3. **Expansión en NOA y logística en Patagonia:** Impulsar acciones comerciales en **NOA** (ticket de **$40,49**) y optimizar el seguimiento de órdenes en **Patagonia** (18,1% pendiente).
4. **Planificación estacional y financiación:** Anticipar compras de inventario 30 días antes de los picos de **marzo**, **junio** y **diciembre**, y fomentar cuotas con **Tarjeta de crédito** (8,8%) en compras de mayor monto.
5. **Fidelización de clientes recurrentes:** Aprovechar el **100% de recurrencia** y el LTV de **$269,11** con beneficios exclusivos o reposición programada.

---

## Página web
Se habilitó una página web con el resumen visual de este informe para que el cliente pueda consultar los indicadores, gráficos y hallazgos clave de forma rápida y accesible.

[Resumen online](https://alexa-2k.github.io/Business_Intelligence/)



## Estructura del repositorio

```text
├── README.md                              # Documentación general del proyecto
├── index.html                             # Reporte visual interactivo con gráficos y KPIs
├── docs/                                  # Archivos de apoyo del proyecto
