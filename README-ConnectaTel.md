# Análisis ConnectaTel

## Objetivo
Analizar el comportamiento de clientes de ConnectaTel con datos registrados hasta 2024 para describir perfiles, patrones de uso, posibles valores atípicos y oportunidades para mejorar la oferta y la retención.

## Datos utilizados
- `plans.csv`: tarifas, límites incluidos y precios por consumo adicional.
- `users_latam.csv`: clientes, edad, ciudad, fecha de registro, plan y estado de churn (según las columnas provistas).
- `usage.csv`: registros de actividad de llamadas y mensajes.

Los CSV no se distribuyen con este cuaderno. Colócalos en `/datasets` (entorno del curso) o en la misma carpeta del notebook antes de ejecutarlo.

## Etapas del análisis
1. Carga y revisión de estructura, tipos, nulos y categorías.
2. Limpieza de valores inválidos y conversión de fechas, limitada al periodo hasta 2024.
3. Agregación del uso por cliente y unión con clientes y planes.
4. Estadística descriptiva, distribuciones y revisión de outliers mediante IQR.
5. Segmentación exploratoria por nivel de uso y edad, con comparación por plan.
6. Resumen ejecutivo calculado a partir de los datos disponibles.

## Cómo ejecutar
Abre `S7 Version-Estudiante-Project-ConnectaTel.ipynb` en Jupyter o Google Colab. Asegúrate de que los tres CSV estén en `/datasets` o junto al cuaderno y ejecuta las celdas en orden. Se requieren Python, pandas, seaborn y matplotlib.

## Reproducción
Usa los archivos originales sin modificar sus encabezados, conserva el periodo hasta 2024 y ejecuta todas las celdas desde el inicio. El cuaderno convierte fechas no válidas en valores faltantes, reporta candidatos a outliers sin eliminarlos automáticamente y genera los gráficos y tablas para respaldar las conclusiones.
