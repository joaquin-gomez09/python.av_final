## 🦖 README.md — Proyecto Final de Ciencia de Datos

# 🦖 Proyecto Final – Análisis Exploratorio de Dinosaurios descubiertos en Argentina

**Autor:** Joaquín Gómez  
**Carrera:** Ciencia de Datos  
**Materia:** Proyecto Final – EDA Completo  
**Año:** 2025  

---

## 📘 Descripción general

Este proyecto consiste en la realización de un **Análisis Exploratorio de Datos (EDA)** sobre un dataset de dinosaurios obtenido desde [Kaggle](https://www.kaggle.com/datasets/smruthiiii/dinosaur-dataset).  
El foco del análisis está puesto en los **dinosaurios descubiertos en Argentina**, estudiando sus características biológicas y temporales.

Se aplicaron técnicas de **limpieza de datos, análisis univariante y bivariante**, y se formularon **hipótesis basadas en la relación entre dieta, tamaño, período y región geográfica**.

---

## 🎯 Objetivos

- Explorar el dataset de dinosaurios y comprender su estructura.  
- Limpiar y preparar los datos para el análisis.  
- Analizar distribuciones y relaciones entre variables.  
- Formular y validar hipótesis con base en evidencia visual y estadística.  
- Extraer conclusiones interpretativas y comunicar hallazgos relevantes.

---

## 🧩 Dataset

**Fuente:** [Kaggle – Dinosaur Dataset (autor: smruthiiii)](https://www.kaggle.com/datasets/smruthiiii/dinosaur-dataset)  
**Tamaño:** 3300 registros aprox.  
**Columnas utilizadas:**

| Columna | Descripción |
|----------|--------------|
| `occurrence_no` | Identificador del hallazgo |
| `name` | Nombre del dinosaurio |
| `diet` | Tipo de dieta (herbívoro, carnívoro, omnívoro, etc.) |
| `type` | Tipo general del animal (terópodo, saurópodo, etc.) |
| `length_m` | Longitud estimada en metros |
| `max_ma`, `min_ma` | Rango temporal en millones de años |
| `region` | Región o país del hallazgo |
| `lng`, `lat` | Coordenadas geográficas |
| `class` | Clase taxonómica |
| `family` | Familia taxonómica |

---

## ⚙️ Librerías utilizadas

```python
pandas
numpy
matplotlib
seaborn
````

Estas bibliotecas permiten manipular datos, generar estadísticas descriptivas y crear visualizaciones de apoyo.

---

## 📊 Estructura del notebook

1. **Introducción y objetivos**
   Breve descripción del tema, fuente de datos y propósito del análisis.

2. **Carga y exploración inicial del dataset**
   Revisión de estructura, tipos de datos y valores faltantes.

3. **Limpieza y preparación de datos**
   Eliminación de duplicados, tratamiento de nulos, uniformización de texto y verificación de tipos.

4. **Análisis univariante**
   Estudio de variables individuales (distribuciones, promedios, valores extremos).

5. **Análisis bivariante y correlaciones**
   Exploración de relaciones entre variables numéricas y categóricas.

6. **Formulación y validación de hipótesis**

   * Los herbívoros son más largos que los carnívoros.
   * La mayoría de los hallazgos argentinos pertenecen al período Cretácico.
   * Sudamérica concentra las especies más grandes.
   * Los carnívoros presentan mayor diversidad familiar.
   * Los dinosaurios más antiguos tienden a ser más pequeños.

7. **Conclusiones finales y recomendaciones**

---

## 🧠 Principales hallazgos

* Los **dinosaurios herbívoros** presentan **mayores longitudes promedio**.
* La **Patagonia argentina** destaca por su abundancia de especies del **Cretácico**.
* **Sudamérica** concentra algunas de las especies más grandes conocidas.
* Los **carnívoros** muestran una **mayor diversidad familiar**.
* Se observa una **tendencia leve a tamaños menores en los dinosaurios más antiguos**.

---

## ⚠️ Limitaciones

* El dataset no proviene de una base científica oficial (como Paleobiology Database).
* Algunos registros presentan valores faltantes o imprecisiones.
* Las coordenadas no fueron utilizadas en un análisis geoespacial completo.

---

## 🚀 Recomendaciones futuras

* Incorporar datos de fuentes paleontológicas oficiales.
* Implementar visualizaciones en mapas interactivos.
* Comparar características entre continentes o familias.
* Desarrollar un modelo predictivo de tamaño según dieta o período.

---

## 💻 Ejecución del proyecto

1. Clonar el repositorio o descargar los archivos:

   ```bash
   git clone https://github.com/tu_usuario/Proyecto_Final_Gomez.git
   cd Proyecto_Final_Gomez
   ```
2. Abrir el archivo `Proyecto_Final_Gomez.ipynb` en Google Colab o Jupyter Notebook.
3. Ejecutar todas las celdas para reproducir el análisis completo.

---

## 📚 Licencia

Este proyecto se desarrolló con fines **educativos y académicos**,
como entrega del **examen final de la materia de Ciencia de Datos (EDA completo)**.

---

🦖 *“Explorar el pasado con datos nos permite entender la historia de la vida en la Tierra.”*

```
