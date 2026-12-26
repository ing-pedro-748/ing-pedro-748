&lt;!-- Encabezado --&gt;
&lt;h1 align="center"&gt;¡Hola! 👋 Soy Pedro Julian Tavera Cortez&lt;/h1&gt;
&lt;h3 align="center"&gt;Ingeniero de Sistemas | Machine Learning · Inteligencia Artificial · Ingeniería de Datos&lt;/h3&gt;

&lt;p align="center"&gt;
  &lt;a href="https://github.com/ing-pedro-748"&gt;
    &lt;img src="https://img.shields.io/badge/GitHub-ing--pedro--748-181717?style=for-the-badge&logo=github" alt="GitHub"&gt;
  &lt;/a&gt;
  &lt;a href="https://www.linkedin.com/in/pedrotavera"&gt;
    &lt;img src="https://img.shields.io/badge/LinkedIn-Pedro--Tavera-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"&gt;
  &lt;/a&gt;
  &lt;!-- ✏️ Agrega tu correo si quieres --&gt;
  &lt;a href="mailto:ptavera748@gmail.com"&gt;
    &lt;img src="https://img.shields.io/badge/Email-Contáctame-EA4335?style=for-the-badge&logo=gmail" alt="Email"&gt;
  &lt;/a&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;img src="https://img.shields.io/badge/Español-Nativo-2E7D32?style=for-the-badge" alt="Español"&gt;
  &lt;img src="https://img.shields.io/badge/Inglés-B2-1565C0?style=for-the-badge" alt="Inglés B2"&gt;
&lt;/p&gt;

---

## 🚀 Sobre mí

Soy **Ingeniero de Sistemas** de la Universidad Industrial de Santander (UIS), con experiencia práctica en el desarrollo de soluciones de **inteligencia artificial, Machine Learning e ingeniería de datos** mediante proyectos personales y académicos.

- 🎓 Ingeniero de Sistemas — Universidad Industrial de Santander (UIS).
- 🤖 Especialización en **LLMs, arquitecturas RAG, agentes de IA** y aprendizaje automático.
- ⚙️ Construcción de **pipelines de datos** (batch y streaming), APIs REST y soluciones escalables.
- 📊 Enfoque riguroso en la **evaluación de modelos** y prevención de data leakage.
- ☁️ Formación en **AWS** (Cloud Practitioner Essentials · Solutions Architect Fundamentals).

---

## ⭐ Proyectos

### ⚡ [Industrial IoT Predictive Maintenance Platform](https://github.com/ing-pedro-748/Industrial_IoT_Predictive_Maintenance_Platform)

&gt; 🔬 **Proyecto individual** — Plataforma end-to-end de **detección de anomalías en turbinas eólicas** sobre datos SCADA reales (dataset CARE to Compare V6), con ingesta de datos, procesamiento en tiempo real, Data Lake, MLOps y analítica operativa para identificar comportamientos anómalos y apoyar decisiones de mantenimiento basadas en datos.

El objetivo es aprender el comportamiento operacional normal de cada turbina e identificar **desviaciones tempranas**, evitando fugas de información y manteniendo el dataset original inmutable.

**Datos trabajados:** 5.2M+ registros · 36 turbinas · 95 series · ~20 GB · frecuencia de 10 minutos

**Lo que hice:**

- 🔍 **Auditoría completa del dataset SCADA:** 5.2M+ registros, 36 turbinas y 95 series, con perfilado masivo, diccionario de datos y validación de calidad.
- 🧠 **Modelos de detección de anomalías** con Z-Score e Isolation Forest, evaluados con validación **Leave-One-Turbine-Out (LOTO)** para garantizar generalización real entre turbinas.
- ⚡ **Pipelines batch en Apache Spark** bajo arquitectura **Medallion (Bronze / Silver / Gold)** en formato Parquet particionado.
- 📡 **Procesamiento streaming con Kafka:** simulador de sensores, agregación por ventanas y consumidores en tiempo real.
- 🔬 **MLOps con MLflow:** seguimiento de experimentos, registro de modelos (`if_farmA` v1) y versionado de artefactos.
- 🚀 **API de inferencia con FastAPI** empaquetada en Docker (`/health`, `/predict`).
- 📊 **Capa de analítica:** orquestación con Airflow, Data Warehouse (Snowflake / DuckDB), KPIs en SQL y dashboards en Power BI.
- 🧪 **Resultados (LOTO):** detección del **100% de eventos anómalos evaluados** en las tres granjas; F1 de **0.51** en Farm A con Z-Score calibrado.

`Tecnologías:` Python · Pandas · NumPy · Apache Spark · Apache Kafka · Apache Airflow · MLflow · FastAPI · Docker · scikit-learn · Snowflake · DuckDB · Power BI · Pytest

---

### 📚 ResearchAI — Asistente inteligente de investigación
&gt; Aplicación basada en **LLMs y arquitectura RAG** para consultar, comparar y analizar documentos científicos en PDF, generando respuestas fundamentadas con referencias de página.

- 🔎 Implementación de **recuperación híbrida** que combina búsqueda semántica y léxica (ChromaDB + BM25 + Reciprocal Rank Fusion).
- 🤖 Desarrollo de **agentes de investigación con LangGraph**, backend en FastAPI e interfaz en Streamlit.
- 📐 Evaluación del sistema con métricas de recuperación (**Precision@K, Recall@K, MRR**) y pruebas automatizadas.

`Tecnologías:` Python · LangChain · LangGraph · ChromaDB · BM25 · FastAPI · Streamlit

### 🔬 Clasificación de lesiones de cáncer de próstata con grafos en MRI — Trabajo de grado
&gt; Desarrollo junto a un equipo, bajo dirección académica, de un **pipeline de redes neuronales de grafos (GAT)** que clasifica lesiones de cáncer de próstata clínicamente significativas en resonancia magnética biparamétrica, integrando el contexto perilesional. — Grupo de investigación BIVL2AB (UIS)

- 🧬 Preparación de datos de imagen de **1.500 estudios PI-CAI** (remuestreo, recorte, normalización min-max).
- 🔲 Segmentación de regiones con **superpíxeles SLIC** y extracción de características radiómicas de primer orden por región y secuencia.
- 🕸️ Integración de regiones en un **grafo** para clasificación con Graph Attention Networks (GAT).

`Tecnologías:` Python · Deep Learning · GNN (GAT) · Procesamiento de imágenes médicas

---

## 🛠️ Tecnologías y herramientas

**Lenguajes**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)

**Inteligencia Artificial y Machine Learning**

![scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

**Ingeniería de Datos**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)

**Backend y Desarrollo**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Cloud y Herramientas**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

---

## 📈 GitHub Stats

&lt;p align="center"&gt;
  &lt;img src="https://github-stats-extended.vercel.app/api?username=ing-pedro-748&show_icons=true&theme=tokyonight&hide_border=true" alt="Estadísticas de GitHub"&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;img src="https://github-stats-extended.vercel.app/api/top-langs/?username=ing-pedro-748&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados"&gt;
&lt;/p&gt;

---

## 📫 Conecta conmigo

&lt;p align="center"&gt;
  💼 ¿Buscas a alguien que convierta datos en decisiones inteligentes? &lt;b&gt;¡Hablemos!&lt;/b&gt;&lt;br&gt;&lt;br&gt;
  &lt;a href="https://github.com/ing-pedro-748"&gt;&lt;img src="https://img.shields.io/badge/GitHub-@ing--pedro--748-181717?style=for-the-badge&logo=github"&gt;&lt;/a&gt;
  &lt;a href="https://www.linkedin.com/in/pedrotavera"&gt;&lt;img src="https://img.shields.io/badge/LinkedIn-Pedro--Tavera-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"&gt;&lt;/a&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;i&gt;"Los datos bien procesados cuentan la historia antes de que ocurra."&lt;/i&gt; 📊
&lt;/p&gt;
