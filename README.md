# 📊 Telecom X - Análisis de Evasión de Clientes (Churn Analysis)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5%2B-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-yellow)
![Colab](https://img.shields.io/badge/Colab-Notebook-orange)

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exhaustivo de la evasión de clientes (churn) para la empresa Telecom X. El objetivo es identificar los factores clave que llevan a los clientes a cancelar sus servicios y proporcionar insights accionables para reducir la tasa de cancelación.

El análisis incluye desde la limpieza y transformación de datos hasta la generación de visualizaciones estratégicas y recomendaciones basadas en datos.

## 🎯 Objetivos

- ✅ Identificar perfiles de clientes con mayor tendencia a cancelar
- ✅ Descubrir patrones y factores asociados al churn
- ✅ Proporcionar insights accionables para reducir la evasión
- ✅ Preparar los datos para futuros modelos predictivos

## 📁 Estructura del Proyecto
TelecomX-Churn-Analysis/
│
├── 📊 data/
│ ├── TelecomX_Data.json # Datos originales
│ ├── telecom_churn_analisis_binario.csv # Datos procesados para análisis
│ └── telecom_churn_binario_completo.csv # Dataset completo transformado
│
├── 📓 notebooks/
│ └── telecom_churn_analysis.ipynb # Notebook principal con análisis completo
│
├── 📈 outputs/
│ ├── clientes_alto_riesgo.csv # Lista de clientes en riesgo
│ ├── resumen_metricas_churn.csv # Métricas clave del análisis
│ └── visualizaciones/ # Gráficos generados
│
├── 📝 docs/
│ └── diccionario_datos.md # Diccionario de variables
│
├── README.md # Este archivo
└── requirements.txt # Dependencias del proyecto

text

## 🛠️ Tecnologías Utilizadas

- **Python 3.8+**: Lenguaje principal
- **Pandas**: Manipulación y limpieza de datos
- **NumPy**: Operaciones numéricas
- **Matplotlib**: Visualizaciones estáticas
- **Seaborn**: Visualizaciones estadísticas avanzadas
- **Jupyter Notebook**: Entorno de desarrollo interactivo

## 📦 Instalación

1. Clona este repositorio:
```bash
git clone https://github.com/constanzalmv/challenge_TelecomX-LATAM.git
cd telecomx-churn-analysis
Crea un entorno virtual (opcional pero recomendado):

bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
Instala las dependencias:

bash
pip install -r requirements.txt
🚀 Uso
Abre el notebook principal:

bash
jupyter notebook notebooks/telecom_churn_analysis.ipynb
Ejecuta todas las celdas para reproducir el análisis completo.

Los resultados se guardarán automáticamente en la carpeta outputs/.

📊 Análisis Realizados
1. Limpieza y Transformación de Datos
Eliminación de registros con estado desconocido

Conversión de variables categóricas a formato binario

One-hot encoding para variables como Tipo de Internet y Contrato

Creación de métricas derivadas (Cuentas_Diarias)

2. Análisis Descriptivo
Estadísticas descriptivas de todas las variables

Distribución de variables categóricas y numéricas

3. Distribución de Churn
Visualización de la proporción de clientes activos vs cancelados

Tasa de churn global: 26.5%

4. Análisis por Variables Categóricas
Churn por género, edad, estado civil, etc.

Impacto del tipo de contrato y método de pago

Influencia de servicios contratados

5. Análisis por Variables Numéricas
Relación entre antigüedad y churn

Distribución de cargos mensuales por estado

Análisis de gasto diario

6. Correlaciones
Identificación de factores más relacionados con churn

Matriz de correlación de variables principales

7. Perfiles de Riesgo
Segmentación de clientes con alta probabilidad de churn

Identificación de top clientes en riesgo

🔍 Principales Hallazgos
Factores Críticos Identificados:
Tipo de Contrato:

Clientes con contrato mensual: 42.7% de churn

Contratos anuales: 11.3% de churn

Contratos bianuales: 2.8% de churn

Antigüedad:

Clientes nuevos (< 12 meses): 3.5x más probabilidad de cancelar

Antigüedad promedio de cancelados: 18 meses

Servicios:

Fibra óptica: 41.9% de churn

Sin soporte técnico: 34.1% de churn

Sin seguridad online: 32.5% de churn

Aspectos Económicos:

Cargo mensual promedio de cancelados: $74.44

Cargo mensual promedio de activos: $61.27

💡 Recomendaciones Estratégicas
🎯 1. Programa de Fidelización para Clientes Nuevos
Implementar "Welcome Package" con soporte técnico gratis

Descuento del 10% en el primer año para contratos anuales

Onboarding con seguimiento mensual

📦 2. Incentivos para Contratos a Largo Plazo
15% de descuento al cambiar a contrato anual

Upgrade gratuito de velocidad cada 6 meses

Programa de puntos por permanencia

🛡️ 3. Fortalecer Servicios de Retención
Soporte técnico prioritario para clientes con fibra óptica

Paquete "Seguridad Total" con descuento

Alertas proactivas para perfiles de riesgo

💰 4. Estrategia de Precios y Valor
Paquetes "Esencial" para clientes sensibles al precio

Bundles de servicios con descuento por volumen

Programa de fidelidad por antigüedad

⚡ 5. Acciones Inmediatas
Contactar a los 50 clientes de mayor riesgo

Oferta especial: 2 meses de soporte técnico gratis

Encuestas de satisfacción con incentivo

📈 Resultados Esperados
Reducción potencial del churn: 15-20%

Clientes retenidos anualmente: ~150

Ingresos retenidos: ~$150,000

o la Licencia MIT - mira el archivo LICENSE para más detalles.
