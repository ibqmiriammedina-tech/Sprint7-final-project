# Sprint7-final-project

# 📊 Análisis de Clientes - ConnectaTel

## 🎯 Objetivo del Proyecto

El objetivo de este proyecto es analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, con el fin de identificar patrones de uso, segmentar a los usuarios y generar recomendaciones que permitan optimizar la oferta comercial y mejorar la experiencia del cliente.

---

## 📁 Datasets utilizados

El análisis se basa en tres fuentes de datos:

* **plans.csv**: Información de los planes disponibles (precio, minutos incluidos, GB, costos adicionales).
* **users_latam.csv**: Datos de los usuarios (edad, ciudad, fecha de registro, plan contratado).
* **usage.csv**: Registro de actividad de los usuarios (llamadas y mensajes).

---

## 🔄 Etapas del análisis

El proyecto se desarrolló siguiendo un flujo estructurado:

1. **Carga y exploración de datos**

   * Revisión de estructura, tipos de datos y primeras observaciones.

2. **Identificación de problemas de calidad**

   * Detección de valores nulos, sentinels y datos inconsistentes.

3. **Limpieza de datos**

   * Corrección de valores inválidos (edad, ciudad).
   * Tratamiento de fechas fuera de rango.
   * Análisis de valores nulos (MAR).

4. **Análisis descriptivo**

   * Cálculo de estadísticas clave.
   * Exploración de distribuciones de variables.

5. **Visualización**

   * Histogramas y boxplots para identificar patrones y outliers.

6. **Segmentación de clientes**

   * Clasificación por nivel de uso (Bajo, Medio, Alto).
   * Clasificación por grupo de edad (Joven, Adulto, Adulto Mayor).

7. **Insights y recomendaciones**

   * Identificación de segmentos clave.
   * Detección de usuarios intensivos.
   * Propuestas de mejora en la oferta de planes.

---

## ▶️ Cómo ejecutar el notebook

Puedes ejecutar este proyecto de las siguientes formas:

### Opción 1: Google Colab

1. Abre Google Colab: https://colab.research.google.com/
2. Sube el archivo `.ipynb`
3. Ejecuta las celdas en orden

### Opción 2: Jupyter Notebook (local)

1. Instala Python y Jupyter Notebook
2. Abre el archivo `.ipynb`
3. Ejecuta las celdas secuencialmente

---

## 🔁 Guía de reproducción

Para reproducir el análisis:

1. Descarga los tres datasets:

   * `plans.csv`
   * `users_latam.csv`
   * `usage.csv`

2. Coloca los archivos en la carpeta `/datasets/` o ajusta las rutas en el notebook.

3. Ejecuta el notebook desde el inicio:

   * Importación de librerías
   * Carga de datos
   * Limpieza
   * Análisis
   * Visualización

4. Revisa los resultados y conclusiones al final del notebook.

---

## 📌 Conclusión

Este análisis permite comprender el comportamiento de los usuarios, identificar segmentos clave y proponer estrategias orientadas a mejorar la retención y maximizar el valor del cliente.

---
