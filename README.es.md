<p align="center"><a href="https://github.com/Raul9915">🇬🇧 English version</a></p>

<h1 align="center">Raul Mendoza Sotomayor</h1>

<p align="center">
  <strong>Analista de Datos | Business Intelligence | Python | SQL | Power BI</strong>
</p>

<p align="center">
  Ingeniero Industrial con Máster en Análisis de Datos en Ingeniería (TECNUN – Universidad de Navarra).<br/>
  Convierto datos operativos desordenados en pipelines automatizados, KPI confiables y dashboards que impulsan decisiones de negocio.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/raul-mendoza-sotomayor"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:raulmen_sot99@hotmail.com"><img src="https://img.shields.io/badge/Email-555555?style=flat&logo=microsoftoutlook&logoColor=white" alt="Email"/></a>
  <a href="https://doi.org/10.14445/22315381/IJETT-V72I11P118"><img src="https://img.shields.io/badge/Publicación-IJETT_2024-1f6feb?style=flat&logo=bookstack&logoColor=white" alt="Publicación"/></a>
</p>

<p align="center">📍 Lima, Perú · Disponible para trabajo remoto · Español (nativo) · Inglés (avanzado)</p>

---

### Entendimiento del negocio + Analítica avanzada + Automatización

Trabajo donde las preguntas de negocio se cruzan con la ingeniería de datos: identifico el problema, construyo el pipeline, defino los KPI y entrego un dashboard que el equipo realmente usa.

## Sobre mí

- **Analista de Estrategia de Datos – Cobranzas en Divemotor (Perú):** desarrollé los dos primeros dashboards de cartera del área (posventa y vehículos comerciales), incluyendo el modelo de datos, las medidas DAX y los procesos de carga, y reemplacé el seguimiento manual en Excel de morosidad, antigüedad de deuda y recuperación por reportes automatizados.
- **Ingeniería de datos:** pipelines ETL en Python y SQL que integran SAP, CRM y otras fuentes corporativas, organizados en **arquitectura Medallion (Bronze → Silver → Gold)** sobre Parquet, con controles de calidad de datos.
- **MLOps en AWS:** pipelines de ML end-to-end con PySpark/Glue, SageMaker Pipelines y Model Registry, despliegue con Docker/Kubernetes, infraestructura en Terraform y CI/CD con pruebas automatizadas.
- **IA y automatización:** pipelines de limpieza, deduplicación y normalización de datos para Salesforce CRM en la Universidad de Navarra; experiencia práctica con Azure OpenAI y agentes de IA para casos de uso de negocio.
- **Enfoque de ingeniería industrial:** optimización de procesos, Lean y mejora continua aplicados a flujos de datos.

## Stack tecnológico

| Área | Herramientas |
|---|---|
| **Programación y analítica** | Python (pandas, NumPy, matplotlib, seaborn), SQL, R, Jupyter, Excel avanzado |
| **Business Intelligence** | Power BI, DAX, Power Query, Google Data Studio, modelado de datos, diseño de KPI |
| **Ingeniería de datos** | ETL/ELT, arquitectura Medallion, Parquet, DuckDB, validación de datos, Power Automate |
| **Machine Learning e IA** | scikit-learn (clasificación, regresión, Random Forest, gradient boosting, calibración de probabilidades), pronóstico de series temporales, NLP, Azure OpenAI |
| **MLOps y nube (AWS)** | SageMaker (Pipelines, Model Registry, endpoints), Glue, S3, ECR, CloudWatch, PySpark, FastAPI, Docker, Kubernetes, Terraform, GitHub Actions, Bitbucket Pipelines |
| **Nube y herramientas empresariales** | SAP, Salesforce CRM, Microsoft Azure, Microsoft Fabric, SharePoint, Git y GitHub |

## Impacto profesional

*Resultados reales de puestos anteriores, según figuran en mi CV.*

| Resultado | Contexto |
|---|---|
| **~90 % menos** tiempo de procesamiento de datos | Universidad de Navarra · AI & Data Science |
| **~80 % menos** errores de procesamiento manual | Universidad de Navarra · AI & Data Science |
| **~15 % menos** tiempo de entrega y **~8 % menos** costos | Gloria · Trade Marketing (iniciativas de mejora de procesos) |
| **~20 % menos** errores en el proceso de facturación SAP | Abbott Laboratorios · Supply Chain (proyecto con IBM) |

## Proyectos destacados

### ⭐ MLOps end-to-end en AWS · Riesgo crediticio (Kaggle)

<a href="https://github.com/Raul9915/mlops-riesgo-crediticio-aws"><img src="https://github.com/Raul9915/mlops-riesgo-crediticio-aws/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>

Pipeline de ML estilo producción sobre el dataset real **Give Me Some Credit** (150 mil clientes, datos crudos y sucios) que predice la mora grave (90+ días) a 2 años: **ETL Medallion en PySpark** ejecutable en AWS Glue, orquestado con **SageMaker Pipelines**, servido como API en **Docker** sobre endpoints de SageMaker o **Kubernetes/EKS**, con infraestructura en **Terraform** y monitoreo de drift.
`PySpark` `AWS Glue` `SageMaker Pipelines` `Model Registry` `FastAPI` `Docker` `Kubernetes` `Terraform` `CloudWatch` `GitHub Actions` `Bitbucket Pipelines` · **[Ver repositorio →](https://github.com/Raul9915/mlops-riesgo-crediticio-aws)**

- 10 correcciones de calidad de datos (códigos de sistema 96/98, utilización de hasta 50 708, 20 % sin ingreso, `DebtRatio` guardado como monto) y un contrato de datos en la capa Silver que detiene el job si los datos no cumplen
- Gradient boosting con ROC-AUC **0,865** frente a 0,852 del baseline logístico (ganador de Kaggle ≈ 0,869); el 10 % de clientes más riesgosos concentra el **54 %** de los futuros morosos
- Quality gate antes del Model Registry, test de paridad entrenamiento–producción con 5 000 filas reales (Spark vs API) y alertas de drift (PSI) en CloudWatch

### ⭐ Accounts Receivable Analytics & ETL Pipeline

<a href="https://github.com/Raul9915/accounts-receivable-analytics-pipeline"><img src="https://raw.githubusercontent.com/Raul9915/accounts-receivable-analytics-pipeline/main/images/powerbi_overview.png" alt="Dashboard de Power BI - cartera de cuentas por cobrar" width="100%"/></a>

Pipeline Medallion (Bronze → Silver → Gold) que convierte los reportes mensuales de cuentas por cobrar con formato SAP en un histórico confiable de la cartera, servido desde **SQL Server** a un dashboard de **Power BI**.
`Python` `DuckDB` `Parquet` `SQL Server (T-SQL)` `Power BI / DAX` `pytest` · **[Ver repositorio →](https://github.com/Raul9915/accounts-receivable-analytics-pipeline)**

- 11 reglas de calidad de datos, registro de rechazados y conciliación entre cada capa
- Modelo estrella con llaves primarias y foráneas, vistas de reporte y medidas DAX semiaditivas
- Hallazgo: la cartera creció 14 %, pero la deuda vencida casi se duplicó; el 26 % de los clientes concentra el 80 % del vencido *(datos sintéticos)*

### ⭐ Credit Risk & Delinquency Analytics

<a href="https://github.com/Raul9915/credit-risk-delinquency-analytics"><img src="https://raw.githubusercontent.com/Raul9915/credit-risk-delinquency-analytics/main/images/05_strategy_drivers.png" alt="Reporte de Data Studio - estrategia de aprobación y drivers del modelo PD" width="100%"/></a>

Analítica de riesgo crediticio sobre el dataset público de Home Credit (307 mil solicitantes, 58 millones de registros): pipeline Medallion en DuckDB, roll rates de morosidad, cohortes vintage y un modelo calibrado de probabilidad de default (PD), con reporte en **Google Data Studio**.
`Python` `DuckDB` `SQL` `scikit-learn` `Google Data Studio` `pytest` `GitHub Actions` · **[Ver repositorio →](https://github.com/Raul9915/credit-risk-delinquency-analytics)** · **[Ver reporte →](https://datastudio.google.com/reporting/10911058-bc14-4835-a65a-9f6e37476f98)**

- Matrices de transición mensual de morosidad y curvas vintage Kaplan-Meier (default = 90+ días de atraso)
- Modelo PD de gradient boosting calibrado: ROC-AUC 0,774 y Gini 0,548 en un conjunto de prueba independiente; las bandas de riesgo A–E van de 1,4 % a 22,0 % de tasa de default
- Hallazgo: aprobar al 80 % de solicitantes de menor riesgo reduce la tasa de default de la cartera aprobada de 8,07 % a 4,60 % *(política simulada sobre el conjunto de prueba, datos públicos)*

### Hoja de ruta

> Cada proyecto es un caso de negocio completo (problema → datos → método → dashboard → recomendaciones), construido **solo con datos públicos o sintéticos**.

| Proyecto | Pregunta de negocio | Stack | Estado |
|---|---|---|---|
| **[Accounts Receivable Analytics & ETL Pipeline](https://github.com/Raul9915/accounts-receivable-analytics-pipeline)** | ¿Cómo convertir los archivos crudos de cuentas por cobrar de SAP en una vista histórica y confiable de la cartera? | Python, DuckDB, Parquet, SQL Server, Power BI | ✅ Publicado |
| **[Credit Risk & Delinquency Analytics](https://github.com/Raul9915/credit-risk-delinquency-analytics)** | ¿Qué clientes tienen mayor probabilidad de caer en una morosidad más profunda y dónde fijar el punto de corte de aprobación? | Python, DuckDB, SQL, scikit-learn, Data Studio | ✅ Publicado |
| **[MLOps end-to-end en AWS · Riesgo crediticio](https://github.com/Raul9915/mlops-riesgo-crediticio-aws)** | ¿Cómo llevar un modelo de riesgo desde datos crudos hasta una API en producción monitoreada y reproducible? | PySpark, SageMaker, Docker, Kubernetes, Terraform | ✅ Publicado |
| **Sales & Business Intelligence Dashboard** | ¿Dónde se gana o se pierde ingreso y margen? | Power BI, DAX, Power Query | Planificado |
| **Customer Segmentation with Machine Learning** | ¿Qué grupos de clientes requieren estrategias comerciales distintas? | Python, K-Means, PCA | Planificado |
| **Time Series Forecasting** | ¿Cuánto venderemos el próximo trimestre y con qué nivel de confianza? | Python, SARIMA, modelos base de ML | Planificado |
| **CRM Data Automation & AI** | ¿Cómo mantener los registros del CRM limpios, sin duplicados y clasificados de forma automática? | Python, APIs, NLP | Planificado |

## Formación académica

- **Máster en Análisis de Datos en Ingeniería** — TECNUN, Universidad de Navarra, España (2024–2025)
- **Ingeniero Industrial** — Universidad de Lima, Perú (2018–2022)

## Certificaciones

| Credencial | Emisor | Año |
|---|---|---|
| Microsoft Certified: Azure AI Fundamentals | Microsoft | 2025 |
| Applied Skills: Build a Natural Language Processing Solution with Azure AI Language | Microsoft | 2025 |
| Certified ScrumMaster® (CSM®) | Scrum Alliance | 2025 |
| Applied Skills: Implement a Data Science and Machine Learning Solution with Microsoft Fabric | Microsoft | 2024 |
| Applied Skills: Develop Generative AI Solutions with Azure OpenAI Service | Microsoft | 2024 |

**Programa de Especialización en Data Science, Machine Learning e Inteligencia Artificial** — Universidad Nacional Agraria La Molina, CECAP-FC (2026 · 180 horas académicas · Power BI, ML supervisado y no supervisado, deep learning, NLP)

**Cursos de especialización:** Python Aplicado a Data Science — PUCP (2024) · Analítica Aplicada para Ejecutivos — Pacífico Business School (2024) · Elaboración de Presupuestos y Flujos de Caja con Excel — Universidad de Lima (2024) · Big Data, Decisiones Basadas en Datos — Universidad de Navarra (2023) · SQL101x: Introducción a SQL y Bases de Datos Relacionales — UPValenciaX / edX · Data Analytics — IDAT (2022)

## Publicación

**Optimizing Beverage Manufacturing: Integrating Lean Manufacturing and Machine Learning to Enhance Efficiency and Reduce Waste**
R. Mendoza Sotomayor (primer autor), J. A. Sabogal-Arias, J. C. Quiroz-Flores · *International Journal of Engineering Trends and Technology*, vol. 72, n.º 11, pp. 155–174, 2024 · [DOI](https://doi.org/10.14445/22315381/IJETT-V72I11P118)

## Conversemos

¿Buscas un **Analista de Datos**, **Analista BI**, **Machine Learning Engineer** o perfil de **analítica con IA**? Con gusto conversamos: escríbeme por [LinkedIn](https://www.linkedin.com/in/raul-mendoza-sotomayor) o a [raulmen_sot99@hotmail.com](mailto:raulmen_sot99@hotmail.com).
