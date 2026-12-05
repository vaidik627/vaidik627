<h1 align="center">Vaidik Sharma</h1>

<p align="center">
  AI Engineer · LLMs, RAG and document intelligence · Data pipelines<br>
  Indore, India
</p>

<p align="center">
  <a href="mailto:vaidik627@gmail.com"><img src="https://img.shields.io/badge/Email-vaidik627%40gmail.com-1f6feb?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/vaidik-sharma-a5b629315"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center"><b>Available for full-time roles and freelance projects.</b><br>Have an AI or data problem to solve? Send me a message.</p>

---

I'm an AI Engineer at TrueFirms. I design and deploy AI agents and document-processing systems using LLMs, RAG and OCR, backed by FastAPI, PostgreSQL and Docker, with CI/CD on Azure and AWS. I also build and run multi-tenant data pipelines, and the projects below are my own reimplementations of those patterns on synthetic data.

## Tech

<p>
  <img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLAlchemy-d71f00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Azure-0078d4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure">
  <img src="https://img.shields.io/badge/AWS-232f3e?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/scikit--learn-f7931e?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React">
  <img src="https://img.shields.io/badge/Java-ed8b00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

LLMs · RAG · OCR · NLP · ETL · Data modelling

## Data engineering

Clean-room projects on synthetic data. Each has tests and CI, and each was tested on PostgreSQL.

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/resilient-portal-scraper">Resilient Portal Scraper</a></b><br>
      Multi-tenant scraper that survives 503s, rate limits, expiring sessions and maintenance pages, with resumable runs and encrypted credentials.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/multi-tenant-etl-pipeline">Multi-Tenant ETL Pipeline</a></b><br>
      Incremental loads with a tenant registry, watermarks, idempotent upserts, token refresh and preflight checks.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/api-ingestion-bronze-silver">API Ingestion: Bronze to Silver</a></b><br>
      Resumable ingestion to hashed files, data contracts, schema drift handling, quarantine, and rebuilds without calling the API.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/analytics-views-layer">Analytics Views Layer</a></b><br>
      Per-source views, a unified layer and rolling materialized views in PostgreSQL, with transactional rebuilds and data-quality checks.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <b><a href="https://github.com/vaidik627/excel-report-engine">Excel Report Engine</a></b><br>
      JSON report templates turned into safe SQL and streamed into formatted <code>.xlsx</code> files in constant memory (about 10 MB for a million rows), with a background jobs API.
    </td>
  </tr>
</table>

## AI and machine learning

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/cim-financial-analyzer">CIM Financial Analyzer</a></b><br>
      Upload a large CIM PDF, extract the financial tables, use an LLM to pull EBITDA and adjustments, get an invest or pass analysis, and export a filled Excel model.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/AI_Resume_Builder">ResumeAI</a></b><br>
      Full-stack app with six AI-assisted career tools, built for the IBM PBEL Generative AI internship.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/Autonomous-_data_Quality_Engine">Autonomous Data Quality Engine</a></b><br>
      Java, Python, C++ and React services for dataset validation and anomaly detection.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/StreamSegments-Content-Clustering-Discovery">StreamSegments</a></b><br>
      K-means content clustering and recommendations (<a href="https://netflixclustering-axuw97urcfptbkdgfk4c5d.streamlit.app/">live demo</a>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/web-scraper-">Web Scraper</a></b><br>
      Multi-threaded Flask scraper with configurable depth and extraction.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/vaidik627/CapitalMap-ML-Powered-Real-Estate-Deal-Finder">CapitalMap</a></b> and <b><a href="https://github.com/vaidik627/GeoVal-Advisor-Location-Aware-AI-Suggestions">GeoVal Advisor</a></b><br>
      Machine learning for real-estate deals and location-based valuation.
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="mailto:vaidik627@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/vaidik-sharma-a5b629315">LinkedIn</a>
</p>
