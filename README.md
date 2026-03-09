📊 Predicción de Cancelación de Clientes (Churn)
📌 Descripción

Este proyecto analiza los factores que influyen en la cancelación de clientes (churn) en una empresa de telecomunicaciones y desarrolla modelos de Machine Learning para predecir qué clientes tienen mayor probabilidad de abandonar el servicio.

🎯 Objetivo

Identificar los factores que afectan la cancelación de clientes y construir modelos predictivos que permitan anticipar el churn y apoyar estrategias de retención.

⚙️ Metodología

El proyecto incluyó:

Análisis exploratorio de datos (EDA)

Limpieza y preparación del dataset

Codificación de variables categóricas

División del dataset en 80% entrenamiento y 20% prueba

Entrenamiento y evaluación de modelos de clasificación

📊 Resultados

Se evaluaron dos modelos utilizando Accuracy, Precision, Recall, F1-score y matriz de confusión.

Modelo	Accuracy	Recall (Churn)
Modelo 1	0.81	0.52
Modelo 2	0.78	0.46

El Modelo 1 mostró mejor desempeño general.

🔎 Factores Clave del Churn

Las variables que más influyen en la cancelación son:

Contract_Month-to-month

PaperlessBilling

Charges.Monthly

SeniorCitizen

Factores que reducen la cancelación:

Contratos de largo plazo

TechSupport

OnlineSecurity

Mayor tiempo como cliente (tenure)

💡 Estrategias de Retención

Incentivar contratos de mayor duración

Promover servicios adicionales de soporte y seguridad

Implementar programas de fidelización para clientes nuevos

🛠 Tecnologías

Python, Pandas, Scikit-learn, Seaborn, Matplotlib.

👨‍💻 Autor

Ilvin Mordan – Proyecto de análisis y predicción de churn con Machine Learning.
