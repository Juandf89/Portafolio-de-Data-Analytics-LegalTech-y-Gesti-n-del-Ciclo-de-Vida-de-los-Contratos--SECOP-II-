## 📖 About the Project
This project is an automated Data Analytics pipeline designed to audit public procurement data from the Colombian government (SECOP II) via the Socrata Open Data API. 

It demonstrates how programmatic data extraction and structuring can transform Legal Operations (LegalOps) and **Contract Lifecycle Management (CLM)**. By processing thousands of records in seconds, this tool shifts the paradigm from manual legal review to automated **Risk Intelligence**, enabling rapid detection of compliance red flags and financial deviations in government contracting.

## 🚀 Key Business Value & Features
- **Data Governance & Secure Extraction:** Automated connection to the Socrata API (`sodapy`) using environment variables to ensure secure handling of credentials.
- **Compliance & Monopoly Risk Detection:** Identifies vendor concentration to mitigate antitrust risks and ensure fair allocation of public budgets.
- **Financial Deviation Monitoring (Cost Overruns):** Tracks and visualizes contract budget additions during the post-signature phase, a critical metric for CLM health.
- **NLP / Text Mining:** Applies natural language processing to the textual description of contracts to uncover macro-trends in public spending.
- **Territorial Auditing:** Filters and evaluates the contractual behavior of specific entities (e.g., Santiago de Cali local government) against national baselines.

## 🛠️ Tech Stack
- **Data Extraction:** Socrata Open Data API (`sodapy`).
- **Data Engineering & ETL:** Python, Pandas, Numpy.
- **Data Visualization & Text Mining:** Matplotlib, Seaborn, WordCloud.

## ⚙️ How to Run Locally (or in Google Colab)
1. Get your App Token from [Datos Abiertos Colombia](https://www.datos.gov.co/).
2. If using Google Colab, add your credentials in the **Secrets** tab (`token_socrata`, `usuario_socrata`, `contrasena_socrata`) and enable notebook access.
3. Install dependencies: `pip install sodapy wordcloud`
4. Run the notebook sequentially to extract, clean, and analyze the data.

---
---

# 🏛️ Analítica de Contratación Pública y CLM: Auditor Automatizado SECOP II

## 📖 Acerca del Proyecto
Este proyecto es un *pipeline* automatizado de análisis de datos diseñado para auditar la contratación pública del gobierno colombiano (SECOP II) a través de la API de Datos Abiertos de Socrata.

Demuestra cómo la extracción y estructuración de datos transforma las Operaciones Legales (LegalOps) y la **Gestión del Ciclo de Vida de los Contratos (CLM)**. Al procesar miles de registros en segundos, esta herramienta pasa de la revisión legal manual a la **Inteligencia de Riesgos** automatizada, permitiendo la detección rápida de alertas de cumplimiento y desviaciones financieras.

## 🚀 Valor de Negocio y Características Principales
- **Gobierno de Datos y Extracción Segura:** Conexión automatizada a la API de Socrata (`sodapy`) mediante variables de entorno para garantizar el manejo seguro de credenciales.
- **Compliance y Riesgo de Monopolio:** Identifica la concentración presupuestal en proveedores específicos para mitigar riesgos y asegurar la transparencia.
- **Control de Sobrecostos (Adiciones):** Rastrea y visualiza las adiciones presupuestales en la fase post-firma, una métrica crítica para la salud del CLM.
- **Minería de Texto (NLP):** Aplica procesamiento de lenguaje natural a las descripciones de los contratos para descubrir macro-tendencias en el gasto público.
- **Auditoría Territorial:** Permite aislar y evaluar el ecosistema contractual de entidades específicas (ej. Alcaldía de Santiago de Cali) para análisis enfocados.

## 🛠️ Stack Tecnológico
- **Extracción de Datos:** API Socrata (`sodapy`).
- **Ingeniería de Datos y ETL:** Python, Pandas, Numpy.
- **Visualización y Text Mining:** Matplotlib, Seaborn, WordCloud.

## ⚙️ Cómo ejecutar este proyecto
1. Obtén tu App Token registrándote en [Datos Abiertos Colombia](https://www.datos.gov.co/).
2. Si usas Google Colab, agrega tus credenciales en la pestaña de **Secretos** (`token_socrata`, `usuario_socrata`, `contrasena_socrata`) y habilita el acceso.
3. Instala las dependencias: `pip install sodapy wordcloud`
4. Ejecuta el *notebook* para extraer, limpiar y visualizar la auditoría.
