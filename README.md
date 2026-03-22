
#  Análisis de Riesgo Crediticio en Portafolio de Préstamos



<img width="901" height="496" alt="dashboard_riesgo_crediticio" src="https://github.com/user-attachments/assets/1cc172e0-b32f-4096-88d2-25f07a9f41d5" />

##  Descripción del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de un portafolio de préstamos para identificar los principales factores asociados al riesgo de incumplimiento (default).

Se realizó un proceso completo de análisis de datos que incluye limpieza, exploración, segmentación de riesgo y visualización de insights mediante un dashboard en Power BI.


##  Objetivos

* Identificar variables clave que explican el default en el portafolio
* Analizar la relación entre el nivel de endeudamiento (DTI), el Loan-to-Value (LTV) y el riesgo
* Detectar segmentos de clientes con mayor probabilidad de incumplimiento
* Proponer recomendaciones para mejorar la gestión del riesgo crediticio


##  Tecnologías utilizadas

* Python → limpieza y preparación de datos
* SQL Server → análisis exploratorio y segmentación
* Power BI → visualización y dashboard interactivo

##  Análisis realizado

Se evaluaron las siguientes variables:

* DTI (Debt-to-Income ratio) → capacidad de pago
* LTV (Loan-to-Value) → nivel de financiamiento del activo
* Credit Score → historial crediticio
* Income y Loan Amount → contexto financiero del cliente

Se construyeron segmentos de riesgo combinando estas variables para identificar patrones de incumplimiento.

##  Principales hallazgos

* Los clientes con DTI no reportado presentan las tasas más altas de default, lo que sugiere problemas en la captura o evaluación de información financiera.
* El riesgo aumenta significativamente cuando el DTI es alto y el LTV es elevado simultáneamente.
* El DTI tiene mayor capacidad explicativa del default en comparación con el Credit Score en este dataset.
* El portafolio presenta una concentración importante en niveles medios de endeudamiento, lo que requiere monitoreo continuo.


##  Recomendaciones

* Evitar la aprobación de créditos sin información de DTI
* Establecer límites para clientes con DTI superior al 45–60%
* Revisar políticas para préstamos con LTV alto (>80%)
* Implementar análisis conjunto de variables para mejorar la evaluación del riesgo


##  Dashboard

El dashboard desarrollado en Power BI incluye:

* KPIs del portafolio (total clientes, default, tasa de default)
* Heatmap de riesgo (DTI vs LTV)
* Segmentos más riesgosos
* Distribución del portafolio por nivel de endeudamiento


##  Conclusión

El análisis evidencia que la **capacidad de pago del cliente (DTI)** es el factor más determinante del riesgo de incumplimiento en el portafolio. La combinación de alto endeudamiento y alto nivel de financiamiento incrementa significativamente la probabilidad de default.


##  Autor

Simón Yepes
Proyecto de portafolio enfocado en análisis de datos y riesgo crediticio
