# Análisis de Abandono de Clientes (Churn) en TelecomX

Este proyecto tiene como objetivo analizar los factores que influyen en el abandono de clientes (`Churn`) en la empresa de telecomunicaciones TelecomX. A través de un análisis exploratorio de datos (EDA) y visualizaciones estratégicas, se identificaron patrones clave para comprender las causas subyacentes del `churn` y proponer recomendaciones accionables para la retención de clientes.

## 📊 Preparación y Limpieza de Datos

El conjunto de datos inicial (`TelecomX_Data.json`) contenía información anidada que fue aplanada. Se realizó una limpieza exhaustiva, incluyendo:

*   Manejo de valores nulos en `TotalCharges` (imputados con 0).
*   Conversión de tipos de datos a numéricos (ej. `Tenure`, `MonthlyCharges`, `TotalCharges`) y categóricos (ej. `Gender`, `InternetService`).
*   Estandarización de variables binarias ('Yes'/'No' a 1/0).
*   Eliminación de registros con valores vacíos en la variable `Churn`.
*   Creación de la variable `Cuentas_Diarias` (`MonthlyCharges` / 30).

Estos pasos aseguraron un `DataFrame` limpio y listo para el análisis, sin valores faltantes ni duplicados.

## 📈 Análisis Exploratorio de Datos (EDA) y Hallazgos Clave

El EDA reveló información crucial sobre la distribución de `Churn` y su relación con diversas características:

1.  **Desequilibrio de Clases en Churn**: Se identificó un desequilibrio significativo (aproximadamente 26.5% de clientes abandonan frente a 73.5% que no), un factor crítico a considerar en futuros modelos predictivos. (Ver `c76f891f` para la visualización).

2.  **Factores Categóricos Influyentes (Ver `f84f74a5` para visualizaciones)**:
    *   **Tipo de Contrato**: Clientes con contratos **'Month-to-month'** presentan una tasa de abandono mucho mayor que aquellos con contratos de uno o dos años.
    *   **Servicio de Internet**: El servicio de **'Fiber optic'** está asociado a un mayor `churn`, sugiriendo posibles problemas de calidad.
    *   **Método de Pago**: El **'Electronic check'** muestra una alta correlación con el abandono.
    *   **Vínculos Familiares**: Clientes **sin pareja (`Partner`) o sin dependientes (`Dependents`)** tienden a abandonar más.
    *   **Género (`Gender`)**: No parece ser un predictor significativo de `churn`.

3.  **Factores Numéricos Influyentes (Ver `15013a30` para visualizaciones)**:
    *   **Tiempo de Contrato (`Tenure`)**: Los clientes que abandonan tienen una **antigüedad significativamente menor**.
    *   **Cargos Mensuales (`MonthlyCharges`)**: Clientes con **cargos mensuales más altos** son más propensos a abandonar.
    *   **Cargos Totales (`TotalCharges`)**: Consistentemente, los clientes que abandonan tienen **cargos totales acumulados menores**.

## 💡 Conclusiones e Insights

El análisis concluye que los clientes con menor antigüedad, contratos mes a mes, altos cargos mensuales, servicio de fibra óptica y que pagan con cheque electrónico, especialmente si no tienen pareja o dependientes, son los más vulnerables al abandono. Los servicios adicionales como seguridad y soporte técnico contribuyen a la retención.

## 🚀 Recomendaciones Estratégicas

Para reducir la tasa de abandono, se proponen:

*   **Fidelización de Clientes Recientes**: Implementar programas de bienvenida y seguimiento proactivo en los primeros meses.
*   **Incentivar Contratos a Largo Plazo**: Ofrecer beneficios para la migración de contratos mes a mes a planes anuales o bienales.
*   **Mejorar el Servicio de Fibra Óptica**: Investigar y resolver problemas de calidad o satisfacción en este servicio.
*   **Optimizar Métodos de Pago**: Analizar y mejorar la experiencia con 'Electronic check' y promover alternativas más estables.
*   **Fortalecer Conexión con Clientes sin Vínculos Familiares**: Diseñar ofertas que resuenen con clientes individuales o sin dependientes.
*   **Promover Servicios de Valor Agregado**: Educar sobre los beneficios de servicios como `OnlineSecurity` y `TechSupport` para aumentar la retención.
