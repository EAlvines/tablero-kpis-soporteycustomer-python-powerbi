# 📊 Tablero de KPIs - Soporte & Customer Success  

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)  ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)  ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)  

---

## 📌 Caso de Negocio  
En áreas de **Soporte** y **Customer Success**, es crítico monitorear métricas que reflejen la **satisfacción, eficiencia y retención de clientes**.  
El reto principal era **unificar múltiples archivos Excel** generados mes a mes y transformarlos en un **dashboard dinámico** que permita:  
- Medir desempeño del equipo de soporte.  
- Analizar indicadores de retención y churn.  
- Tomar decisiones basadas en datos en lugar de reportes aislados.  

---

## 🛠️ Herramientas Utilizadas  

- **Python (pandas)** → Consolidación automática de archivos Excel.  
- **Excel** → Fuente de datos original.  
- **Power BI** → Dashboard interactivo con KPIs de soporte y customer success.  

---
## 🧩 Estructura del proyecto

| Archivo / carpeta | Descripción |
|-------------------|-------------|
| `Unir_excel_varias_carpetas_KPI_CS.py` | Script en Python para consolidar datos de múltiples carpetas / archivos Excel |
| `Datasets.zip` | Datos de ejemplo / entrada utilizados para pruebas del tablero |
| `KPIs_Customer_Success.pbix` | Reporte en Power BI con visualizaciones de KPIs finales |
| `README.md` | Documentación del proyecto (este archivo) |

---

## 🔄 Flujo de la Solución  

1️⃣ Archivos Excel mensuales  
              ⬇️  
2️⃣ Python consolida y limpia los datos  
              ⬇️  
3️⃣ Se genera un dataset único de cada tipo de archivo excel  
              ⬇️  
4️⃣ Power BI construye el dashboard
---

## 💡Valor para el Negocio
  📈 Visibilidad centralizada: todos los KPIs en un solo tablero.
  ⚡ Ahorro de tiempo: eliminación del trabajo manual de consolidar archivos.
  🎯 Mejor toma de decisiones: métricas en tiempo real para gerencias de Soporte y Customer Success.
  🔄 Escalabilidad: se puede integrar con bases de datos o APIs en el futuro.

---
## 📊 Resultado
Un tablero dinámico que permite responder preguntas como:
  ¿Cuántos tickets atendió el equipo este mes?
  ¿Cuál es el tiempo promedio de resolución?
  ¿Cómo está evolucionando la retención de clientes?
  ¿Qué clientes tienen mayor riesgo de churn?
