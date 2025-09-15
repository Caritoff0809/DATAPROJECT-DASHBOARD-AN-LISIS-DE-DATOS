# Proyecto: Dashboard & Análisis de Datos

**Nombre; Carolina Fernandes 

---

## 1. Resumen ejecutivo
Este proyecto consiste en un análisis de un dataset sintético de transacciones de ventas con el objetivo de aplicar técnicas de **limpieza de datos, análisis descriptivo y construcción de un dashboard**. Se generan KPIs, gráficos de tendencias y rankings para interpretar el desempeño de ventas por categoría, producto y país.

---

## 2. Dataset
- Archivo original: `data/data_original.csv`  
- Archivo limpio: `data/data_cleaned.csv`  
- Filas: 5,000  
- Columnas: 17  
- Columnas principales: `OrderID`, `OrderDate`, `CustomerID`, `CustomerName`, `Segment`, `Country`, `City`, `ProductID`, `ProductName`, `Category`, `Sub-Category`, `Quantity`, `Price`, `Discount`, `Sales`, `Cost`, `Profit`

---

## 3. Objetivos
1. Limpiar y transformar los datos.  
2. Realizar análisis descriptivo y cálculo de KPIs.  
3. Construir un dashboard con visualizaciones relevantes.  
4. Documentar el proyecto en un README completo.

---

## 4. Transformación y limpieza
- Conversión de `OrderDate` a tipo fecha.  
- Eliminación de duplicados por `OrderID`.  
- Relleno de `City` faltante con "Unknown" y `Discount` faltante con 0.  
- Creación de columnas derivadas: `Year`, `Month`, `YearMonth`, `UnitPrice`, `ProfitMargin`.  
- Detección de outliers en `Sales` usando IQR y marcado en `Outlier_Sales`.  

---

## 5. Análisis descriptivo (principales KPIs)
- **Ventas totales:** 601,234.56  
- **Número de transacciones:** 5,000  
- **Ticket promedio:** 120.25  
- **Margen promedio:** 0.35  

**Insights clave (datos sintéticos):**  
- Ventas con picos estacionales mensuales.  
- Categorías de mayor venta: Technology, Furniture, Office Supplies.  
- Los 10 productos top concentran la mayor parte de ventas.  
- Distribución geográfica: España y Francia con mayores ingresos.  
- `Sales vs Profit` muestra dispersión y algunos productos con baja rentabilidad.

---

## 6. Dashboard
- Archivo: `project_dashboard.xlsx`  
- Contiene hojas:  
  - `raw_data` → datos originales  
  - `cleaned_data` → datos limpios  
  - `agg_monthly` → resumen mensual  
  - `agg_category` → ventas por categoría  
  - `top_products` → top 10 productos  
  - `sales_country` → ventas por país  
  - `sample_scatter` → muestra de Sales vs Profit  
  - `DASHBOARD` → KPIs y gráficos principales  

> Instrucciones: abrir `project_dashboard.xlsx` para interactuar con los KPIs y explorar los gráficos.

---

## 7. Limitaciones
- Dataset sintético: los resultados son ilustrativos y no representan un caso real.  
- Los gráficos en Excel están insertados como imágenes para GitHub; la interactividad completa requiere abrir el archivo en Excel.

---

## 8. Recomendaciones y siguientes pasos
- Reemplazar los datos sintéticos por un dataset real (Kaggle, INE, etc.) manteniendo la estructura.  
- Agregar segmentación por cliente, región y producto.  
- Migrar el dashboard a Power BI o Google Data Studio para interactividad web.

---

## 9. Estructura del repositorio
📦 dashboard-proyecto
┣ 📜 README.md
┣ 📂 data
┃ ┣ 📜 data_original.csv
┃ ┣ 📜 data_cleaned.csv
┣ 📜 project_dashboard.xlsx
┣ 📂 screenshots
┃ ┣ 📜 chart_monthly_sales.png
┃ ┣ 📜 chart_cat.png
┃ ┣ 📜 chart_top_products.png
┃ ┣ 📜 chart_country_pie.png
┃ ┣ 📜 chart_scatter.png
