# 🚗 Análisis de Siniestralidad Vial: Madrid 2024
> **¿Es más peligroso conducir bajo la lluvia o un viernes de madrugada?** Este proyecto analiza los datos abiertos del Ayuntamiento de Madrid para identificar los factores reales de riesgo, yendo más allá del simple conteo para calcular el **Índice de Riesgo Relativo**.

---

## Resumen Ejecutivo (Insights Clave)
Tras analizar más de 40,000 registros de 2024, estos son los hallazgos más impactantes:

* **🏆 La Franja Crítica:** Los **viernes tarde (14h - 16h)** concentran el mayor volumen de accidentes, coincidiendo con el pico de salida laboral.
* **🌙 El Riesgo Invisible:** La madrugada concentra el **12.19%** de los accidentes totales. Aunque el volumen es bajo, el riesgo por vehículo circulando es **5 veces superior** al de la hora punta.
* **🎉 El Efecto Festivo:** En días de fiesta, la presencia de **alcohol positivo se duplica**, pasando de un 3.4% a un **8.0%**.
* **📍 Puntos Calientes:** **Chamartín** y **Puente de Vallecas** lideran la siniestralidad, actuando como los principales nodos de colisión en la capital.

---

## El Proceso de Datos (Data Pipeline)

### 1. Limpieza y Normalización
Los datos originales requerían una intervención profunda para ser útiles:
* **Tratamiento de Nulos:** Se categorizaron las asistencias sanitarias no especificadas como "Leves/Sin asistencia".
* **Filtrado de Ruido:** Se eliminaron registros con rangos de edad "Desconocido" para garantizar la integridad estadística.
* **Normalización Temporal:** Conversión de formatos de fecha y hora, y mapeo de días de la semana de valores numéricos a lenguaje humano.

### 2. Ingeniería de Características (Feature Engineering)
Para enriquecer el análisis, se crearon nuevas variables de contexto:
* **Columna `es_festivo`:** Inyección del calendario oficial de festivos de Madrid 2024.
* **Columna `es_madrugada`:** Identificación de la franja de alto riesgo (00:00 - 07:00).
* **Columna `lesividad_grave`:** Agrupación de categorías para distinguir accidentes con ingreso hospitalario.

---

## 📈 Análisis de Riesgo Avanzado
A diferencia de otros análisis, aquí comparamos los accidentes con el **Censo de Conductores de la DGT**.



| Perfil | % Accidentes | % Censo DGT | Índice de Riesgo |
| :--- | :--- | :--- | :--- |
| **Jóvenes (21-24)** | 5.9% | 4.0% | **1.47 (ALTO)** |
| **Hombres** | 64.8% | 57.0% | **1.13 (NORMAL)** |
| **Mujeres** | 22.0% | 43.0% | **0.51 (BAJO)** |

> **Conclusión técnica:** Los conductores jóvenes tienen un **47% más de probabilidad** de sufrir un accidente que la media, mientras que las mujeres presentan el perfil de conducción más seguro de la capital.

---

## 📊 Visualizaciones Destacadas

### Mapa de Calor: Intensidad Horaria
Identificación de los "puntos negros" temporales donde se concentra la actividad de los servicios de emergencia.



### Importancia de Factores
Análisis de qué variables (Clima, Tipo de Vehículo, Distrito) tienen mayor peso en la ocurrencia de siniestros graves.

---

## Tecnologías Utilizadas
* **Python 3.13**
* **Pandas:** Manipulación y limpieza de grandes volúmenes de datos.
* **Seaborn & Matplotlib:** Visualización de datos avanzada.
* **Datos Fuente:** Portal de Datos Abiertos del Ayuntamiento de Madrid.

---
