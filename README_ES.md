<p align="right">
  <a href="./README.md">English</a> · <strong>Español</strong>
</p>

<h1 align="center">Marta González Vázquez</h1>

<p align="center">
  <strong>Dirección sénior de servicios IT · Gobierno de servicios cloud · Datos y analítica · Transformación digital</strong>
</p>

<p align="center">
  Madrid, España · Gobierno de servicios, operaciones críticas y datos para decidir
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Applied%20Data%20Pipelines-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python applied data pipelines">
  <img src="https://img.shields.io/badge/SQL-Data%20Analysis-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL data analysis">
  <img src="https://img.shields.io/badge/Power%20BI-Analytics%20%26%20KPI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI analytics and KPI">
  <img src="https://img.shields.io/badge/Data-Quality%20%26%20Governance-0A66C2?style=flat-square" alt="Data quality and governance">
  <img src="https://img.shields.io/badge/ML%20%26%20AI-Applied-7B2CBF?style=flat-square" alt="Applied machine learning and AI">
  <a href="https://www.credly.com/go/gRaOS2jP"><img src="https://img.shields.io/badge/AWS-Cloud%20Foundations-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS Cloud Foundations training badge"></a>
  <img src="https://img.shields.io/badge/ITIL-Expert-6F2C91?style=flat-square" alt="ITIL Expert">
  <img src="https://img.shields.io/badge/Git-Reproducible%20Workflows-F05032?style=flat-square&logo=git&logoColor=white" alt="Git reproducible workflows">
</p>

> Conecto operaciones IT, necesidades de negocio y datos fiables para evaluar servicios, priorizar mejoras y apoyar decisiones con evidencia.

## Perfil profesional

Dirijo servicios IT y operaciones críticas en entornos internacionales, combinando gobierno de proveedores y contratos, gestión de servicios ITIL y liderazgo de equipos con analítica operativa. Mi acreditación FinOps Certified Practitioner complementa este enfoque para conectar valor, costes y decisiones de servicio. Mi experiencia en Microsoft 365 global aporta una base concreta para el gobierno de servicios cloud.

En el United Nations Global Service Centre ejercí como Information Systems Officer / Chief, Technology Infrastructure Support Unit y Network Control Center Manager, con responsabilidad sobre equipos internacionales, appraisals, dos centros Tier III, proveedores, contratos y rendimiento del servicio. En Atlas Copco gestioné el servicio global de Office 365 para más de 48.000 usuarios.

Conecto necesidades de negocio IT con datos fiables y decisiones operativas. Mi experiencia consolidada incluye Power BI, DAX, MySQL, monitorización IoT y análisis de SLA/KPI. Los proyectos actuales incorporan Python, integración multifuente y análisis estadístico exploratorio: seleccionar variables por significado y cobertura, revisar incertidumbre y distinguir asociaciones de evidencia predictiva. He completado el máster en Data Science & Business Analytics. Continúo ampliando mi formación en fundamentos de ML/IA e IA generativa, con atención a la evidencia, los límites y la revisión humana.

## Lo que aporto

| Experiencia sénior | Capa de datos | Enfoque de consultoría |
|---|---|---|
| Operaciones críticas, continuidad, ITSM y service delivery | Python, SQL, pandas, Jupyter, ETL, APIs y formatos CSV/XLSX/Parquet | Descubrimiento del problema, requisitos y comunicación con interlocutores |
| KPI, SLA, reporting ejecutivo y Power BI/DAX | Calidad de datos, claves, cardinalidad, deduplicación y pruebas | Metodología, trazabilidad, revisión humana y límites explícitos |
| Infraestructura, telecomunicaciones, IoT y equipos internacionales | Modelado dimensional, integración multifuente y análisis geoespacial | Traducción entre negocio, operaciones y equipos técnicos |

## Proyectos destacados

### [Datos para acción anticipatoria en Níger](https://github.com/wmg2506/niger-anticipatory-action-portfolio)

Caso desarrollado durante mis **prácticas finalizadas de 670 horas en Acción contra el Hambre España** para transformar fuentes humanitarias y operacionales dispersas en una arquitectura de datos trazable y reproducible. Certificado de prácticas recibido.

**Mi trabajo:** Data Landscape, auditoría de fuentes, pipelines Python, calidad de datos, integración multifuente, documentación metodológica y validación automatizada.

| Evidencia | Resultado |
|---|---:|
| Fuentes del piloto | Kobo · INFORM Risk · INFORM Severity · WFP · Network |
| Notebooks reproducibles ejecutados | 7/7 |
| Pruebas validadas en el proyecto | 41/41 |
| Controles de alcance geográfico de INFORM Severity | 17/17 |
| Respuestas Kobo utilizables | 6.371 |
| Mercados WFP enlazados con geografía OCHA | 79/79 |
| Grupos Kobo compatibles con INFORM Risk | 62/62 |

El caso público explica la metodología y los resultados agregados sin publicar código, microdatos, credenciales ni activos internos de la organización.

El trabajo reciente también documenta la integración de Cadre Harmonisé con señales anteriores de conflicto y lluvia, análisis estadístico exploratorio y requisitos de validación temporal. El baseline predictivo sigue pendiente.

### [Auditoría de un modelo municipal de alerta temprana](./case-studies/ews-madrid-fies-audit/README_ES.md)

Auditoría terminada de un flujo de modelado de alerta temprana sobre **185 municipios**, incluyendo linaje del objetivo, granularidad temporal, imputación, fuga de información, selección de modelos y validación honesta fuera de muestra.

| Evidencia de auditoría | Resultado |
|---|---:|
| Municipios | 185 |
| Validación repetida | 5 folds × 5 repeticiones |
| Celdas rellenadas con información futura | 64.257 · 7,1 % de los ausentes originales |
| Modelo final | Ninguno: ningún candidato superó al baseline de la mediana |

La conclusión es operativa: las estimaciones actuales no deben presentarse como predicciones futuras fiables. Para modelar se necesita histórico FIES multianual y una fórmula del objetivo documentada; de lo contrario, el trabajo debe limitarse a análisis descriptivo.

### [GEOSEM Madrid · TFM calificado con 10/10](https://github.com/wmg2506/geosem-madrid)

Proyecto de equipo finalizado que integra energía, meteorología y contexto territorial de **242 edificios municipales de los 21 distritos de Madrid**. El panel actualizado contiene **13.361 observaciones de edificio y mes**.

Combina pipelines Python, controles de calidad, evaluación cronológica de modelos y una aplicación Streamlit para consultar edificios y comparar prioridades multicriterio. Random Forest obtuvo un **MAE test de aproximadamente 4.307 kWh y un R² de 0,935** en la evaluación de referencia. El comportamiento varía entre edificios y estos resultados no demuestran ahorro energético.

El portfolio público incluye capturas de la aplicación y una presentación. **No distribuye código fuente, datasets ni modelos.** El repositorio original del equipo permanece privado.

## Experiencia que conecta con los datos

En el NCC supervisé la monitorización y el reporting de **más de 25 sistemas, 10 SLA y más de 10 proveedores**, con aproximadamente **72 cuadros de mando e informes**. Son métricas del alcance operativo.

- **Acción contra el Hambre España — Transformación Digital:** prácticas finalizadas de 670 horas en arquitectura y calidad de datos para acción anticipatoria en Níger.
- **United Nations Global Service Centre (2020–2025):** Information Systems Officer y Network Control Center Manager; continuidad operativa, infraestructura crítica, telecomunicaciones, IoT, energía, HVAC, monitorización y reporting.
- Trayectoria previa en gestión de servicios y operaciones IT en organizaciones como **Atlas Copco, BT, Banco Santander y Abbott**.

## Herramientas y áreas de trabajo

**Dirección de servicios:** ITSM · Service Delivery · Operaciones críticas · Digital Workplace · Equipos · Gobierno de proveedores y contratos · SLA/KPI · Revisiones del servicio · Mejora continua · Transición de servicios · ServiceNow (tres años en operaciones del NCC y participación en la transición de procesos de Office 365 en Atlas Copco) · ELK (tres años en el NCC).

**Analítica consolidada:** Power BI · DAX · MySQL · Monitorización IoT · Calidad del dato · Reporting operativo.

**Proyectos aplicados y formación continua:** Python · SQL · pandas · ETL/APIs · Git · Docker · EDA estadístico · Fundamentos ML/IA · AWS Cloud Foundations (arquitectura, servicios principales, pricing y soporte) · IA generativa y prompt engineering mediante formación de AWS Academy.

## Certificaciones profesionales y formación

- **[AWS Academy Graduate - Generative AI Foundations - Training Badge](https://www.credly.com/badges/856294a9-981a-4a20-9fdf-6a1c4fbce04d)** — AWS Academy, 12 horas, 3 de octubre de 2026; formación en IA, AWS, IA generativa y prompt engineering.
- **[AWS Academy Graduate - Cloud Foundations - Training Badge](https://www.credly.com/go/gRaOS2jP)** — AWS Academy, 20 horas, 5 de octubre de 2026; competencias: AWS Architecture, AWS Cloud, AWS Core Services, AWS Pricing y AWS Support.
- **FinOps Certified Practitioner**.
- **ITIL Expert v3**.
- **ITIL 4 Foundation**.
- **Scrum Foundation**.
- **Accredited Tier Specialist**.
- **KPL Achieving Service Excellence Advanced** — APMG, noviembre de 2024.
- **PRINCE2 Agile**.
- **EXIN Data Centre Foundation Certificate**.
- **Formación profesional de Naciones Unidas en procurement y gestión contractual** — términos de referencia (ToR), requests for proposal (RFP), low-value acquisitions (LVA), licitaciones, evaluación de propuestas y seguimiento de contratos.

## Formación académica y desarrollo continuo

- **Máster en Data Science & Business Analytics — IMF / Universidad Católica de Ávila (UCAV), finalizado en 2026. Nota final: 9,51/10.** Requisitos académicos completados; expedición de los títulos pendiente.
- Formación práctica continua en Python, SQL, machine learning, IA aplicada y arquitectura de datos.

---

<p align="center">
  <strong>Reliable data · Operational judgement · Reproducible delivery</strong>
</p>
