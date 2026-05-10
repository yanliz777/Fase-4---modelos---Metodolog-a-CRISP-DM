# Predicción de Intervención Quirúrgica en Cólico Equino (Metodología CRISP-DM)

Este proyecto aplica la metodología **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) para predecir si un caballo con cólico requiere cirugía o puede ser tratado médicamente, basándose en indicadores clínicos y fisiológicos.

Este repositorio es una **continuación directa** del trabajo previo de preprocesamiento, integrando ahora la **Fase 4: Modelado**.

## Descripción del Proyecto

El cólico es una de las principales causas de mortalidad en equinos. Decidir a tiempo si un paciente requiere cirugía es crítico para su supervivencia. Este proyecto busca construir un pipeline de datos robusto que prepare la información clínica para modelos de aprendizaje automático.

### Metodología: CRISP-DM
El desarrollo se estructura en las siguientes fases:

1.  **Fase 1: Comprensión del Negocio:** Definición del problema de clasificación binaria y establecimiento de métricas de éxito.
2.  **Fase 2: Comprensión de los Datos:** Análisis exploratorio (EDA), pruebas de significancia (ANOVA) y validación de supuestos.
3.  **Fase 3: Preparación de los Datos:** Imputación con `KNNImputer`, ingeniería de características y balanceo con **SMOTE**.
4.  **Fase 4: Modelado (Nueva):** 
    - Implementación de **Pipelines Anti-Leakage** (SMOTE interno a la validación cruzada).
    - Comparativa de 6 algoritmos: RandomForest, SVM, DecisionTree, MLP, Naive Bayes y KNN.
    - Optimización de hiperparámetros con **Optuna**.
    - Análisis de explicabilidad con **SHAP**.
    - Análisis exploratorio de perfiles mediante **Clustering (K-Means)**.

## Tecnologías Utilizadas

*   **Lenguaje:** Python 3.x
*   **Librerías Principales:**
    *   `pandas` & `numpy`: Manipulación de datos.
    *   `scikit-learn`: Pipelines, transformaciones y modelos.
    *   `imbalanced-learn`: Balanceo con SMOTE.
    *   `optuna`: Optimización bayesiana de hiperparámetros.
    *   `shap`: Explicabilidad de modelos (valores de Shapley).
    *   `matplotlib` & `seaborn`: Visualización.

## Estructura del Repositorio

*   `parcial-1.ipynb`: Desarrollo de las fases 1, 2 y 3 (Preprocesamiento).
*   `fase4.ipynb`: Desarrollo de la **Fase 4 (Modelado)** y análisis de explicabilidad.
*   `train_preprocesado.xlsx`: Datos preprocesados utilizados para el entrenamiento.
*   `test_preprocesado.xlsx`: Datos de prueba reservados para evaluación final.

## Resultados del Modelado

Tras evaluar los modelos mediante validación cruzada estratificada (5-folds), se obtuvieron los siguientes resultados destacados:

*   **Modelos Ganadores:** **Random Forest** y **SVM** alcanzaron un **F1-Score cercano al 0.87**, demostrando un excelente equilibrio entre precisión y sensibilidad clínica.
*   **Pipeline Robusto:** Se garantizó la higiene estadística mediante pipelines que ejecutan SMOTE solo en las particiones de entrenamiento, evitando el sobreajuste optimista.
*   **Explicabilidad:** Utilizando SHAP, se identificaron variables críticas en la decisión quirúrgica, alineando los resultados algorítmicos con el conocimiento médico veterinario.

## Cómo Empezar

1.  **Instalar dependencias:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn optuna shap openpyxl
    ```

2.  **Ejecutar el Modelado:**
    Abre `fase4.ipynb` para visualizar el entrenamiento, la optimización con Optuna y las gráficas de explicabilidad SHAP.

---
**Autor:** Yan Franco  
**Fecha:** Mayo 2026  
**Estado:** Fase 4 Completa - Modelado y Evaluación Robustecida.