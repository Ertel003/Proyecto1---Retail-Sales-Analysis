# 🛍️ Análisis de Ventas Retail

## 📌 Descripción del proyecto

Este proyecto consiste en un Análisis Exploratorio de Datos (EDA) realizado sobre un conjunto de datos de ventas minoristas utilizando Python y Power BI.

El objetivo fue limpiar y validar los datos, analizar el comportamiento de las ventas, obtener información de valor para el negocio y construir un dashboard interactivo que facilite la toma de decisiones.

---

# 🎯 Objetivos

- Analizar el rendimiento general de las ventas.
- Identificar las categorías con mayor facturación.
- Analizar la evolución de los ingresos a lo largo del año.
- Comparar el comportamiento de compra según el género.
- Construir un dashboard ejecutivo en Power BI.

---

# 🛠️ Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Power BI
- Git
- GitHub

---

# 📊 Dataset

El conjunto de datos contiene **1.000 transacciones de ventas** correspondientes al año **2023**.

Las principales variables analizadas fueron:

- ID de transacción
- Fecha
- ID de cliente
- Género
- Edad
- Categoría de producto
- Cantidad
- Precio por unidad
- Importe total

---

# 🧹 Limpieza y preparación de datos

Durante el proceso de limpieza se realizaron las siguientes tareas:

- Verificación de valores faltantes.
- Búsqueda de registros duplicados.
- Conversión de la columna Fecha al tipo datetime.
- Creación de columnas de Año, Mes y Trimestre.
- Validación de variables numéricas.
- Verificación de categorías y género.
- Validación del cálculo del importe total.

---

# 📈 Análisis realizado

Durante el análisis se respondieron las siguientes preguntas de negocio:

- ¿Cuál fue la facturación total?
- ¿Cuál fue el ticket promedio?
- ¿Qué categoría generó mayores ingresos?
- ¿Qué meses registraron mayores ventas?
- ¿Existe relación entre la edad y el importe gastado?
- ¿Existen diferencias de compra entre hombres y mujeres?

---

# 💡 Principales hallazgos

- Electrónica fue la categoría con mayor facturación.
- Belleza obtuvo menores ingresos debido a una menor cantidad de ventas.
- Mayo fue el mes con mayores ingresos.
- Septiembre registró la menor facturación.
- Las mujeres generaron una mayor facturación debido a un mayor volumen de compras.
- No se encontró una relación significativa entre la edad y el gasto realizado.

---

# 📊 Dashboard

El dashboard fue desarrollado en Power BI e incluye:

- Indicadores KPI.
- Evolución mensual de ingresos.
- Facturación por categoría.
- Facturación por género.
- Productos vendidos por categoría.
- Participación de cada categoría en la facturación total.

### Vista previa

![Dashboard](images/dashboard.png)

---

# 📂 Estructura del proyecto

```text
retail-sales-analysis/

├── data/
│   ├── retail_sales_dataset.csv
│   └── retail_sales_clean.csv
│
├── notebooks/
│   └── retail_sales_eda.ipynb
│
├── dashboard/
│   └── Retail_Sales_Dashboard.pbix
│
├── images/
│   └── dashboard.png
│
├── README.md
└── requirements.txt
```

---

# ▶️ Cómo ejecutar el proyecto

1. Clonar el repositorio.
2. Instalar las dependencias del archivo requirements.txt.
3. Abrir el notebook.
4. Ejecutar todas las celdas.
5. Abrir el dashboard de Power BI.

---

# 📌 Conclusiones del análisis

El análisis mostró que la facturación estuvo distribuida de forma relativamente equilibrada entre las tres categorías de productos, aunque Electrónica lideró los ingresos totales. La menor facturación de Belleza se explicó principalmente por un menor volumen de ventas y no por diferencias significativas en el precio promedio. Además, no se observó una relación entre la edad de los clientes y el importe gastado, mientras que las mujeres generaron una mayor facturación debido a una mayor cantidad de compras. Estos hallazgos podrían servir como punto de partida para diseñar estrategias comerciales enfocadas en mejorar el rendimiento de las categorías con menor volumen de ventas.

# 👨‍💻 Autor

**Facundo Ertel**

Data Analyst Jr. | Python | SQL | Power BI | Excel