# ⚙️ Smart ABC Costing Suite

> **Estado del Proyecto:** Fase 1 - Arquitectura de Datos e Ingeniería (Activo)

## 📌 Visión General de la Arquitectura
El *Smart ABC (Activity-Based Costing) Suite* no es un dashboard a medida; es una solución financiera de arquitectura rígida. 

La mayoría de los proyectos de Business Intelligence financiero fracasan por intentar adaptar el software al caos de los datos del cliente. Esta suite opera bajo un **"Modelo Dictador"**: la aplicación no se adapta al cliente, el cliente estandariza sus datos de entrada para encajar en la arquitectura de la suite. Esto garantiza una implementación rápida, elimina el mantenimiento ad-hoc y asegura una precisión matemática en la imputación de costes.

## 🏗️ Lógica de Negocio y Flujo de Datos

El motor de la suite resuelve el problema tradicional de la asignación de costes indirectos mediante un pipeline estructurado:

1.  **Ingesta Estricta (ETL):** Los datos en bruto (ERPs, Excels financieros) pasan por scripts de validación en Python. Cualquier registro que no cumpla con la taxonomía predefinida es rechazado hacia un *log de errores* para su corrección manual.
2.  **Esquema de Base de Datos Estandarizado (SQL):** Un modelo de estrella blindado con tablas de hechos inmutables.
    *   *Dim_CostCenters:* Centros de coste normalizados.
    *   *Dim_CostDrivers:* Inductores de coste predefinidos (horas máquina, headcount, m2).
    *   *Fact_Expenses:* Transacciones financieras puras.
3.  **Capa Semántica y Motor Analítico:** Modelado tabular optimizado para el cálculo en memoria.

## 📊 Core Analítico (Power BI / DAX)
Como herramienta orientada a la rentabilidad operativa, la capa de visualización elude las métricas vanidosas y se centra en el control de márgenes. El modelo incluye medidas DAX complejas para:

*   **Coste Real por Actividad:** `[Total Overhead] * [Activity Driver Percentage]`
*   **Desviación de Presupuesto (Variances):** Identificación automatizada de sobrecostes operativos mediante formateo condicional severo.
*   **Análisis de Rentabilidad por Entidad:** Asignación en cascada de costes fijos y variables.

## 🛠️ Stack Tecnológico Proyectado
*   **Data Engineering:** Python (Pandas/NumPy) para la estandarización de ingesta.
*   **Almacenamiento:** SQL Server / PostgreSQL.
*   **Data Modeling & BI:** Power BI, DAX Avanzado, Power Query (M).

---
*Este repositorio se actualizará progresivamente con los scripts de validación de datos (Python), los esquemas de creación de tablas (SQL) y los templates del modelo tabular.*
