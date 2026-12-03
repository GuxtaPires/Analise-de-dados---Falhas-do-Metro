<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=SP%20Rail%20Reliability%20Analytics&fontColor=ffffff&fontSize=38&fontAlignY=40&desc=Data%20Analytics%20%7C%20Geospatial%20%7C%20Python%20%7C%20GeoPandas%20%7C%20Power%20BI&descAlignY=62&descSize=16" width="100%" alt="São Paulo Rail Reliability Analytics"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data_Analytics-813dd1?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/GeoPandas-Geospatial_Analytics-813dd1?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-Data_Management-813dd1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power_BI-Analytics-813dd1?style=for-the-badge&logo=powerbi&logoColor=white"/>
</p>

<p align="center">
  <b>Projeto de Data Analytics e Geospatial Analytics desenvolvido com Python, GeoPandas, SQL e Power BI para mapear e analisar falhas, ocorrências operacionais e pontos críticos do sistema metroferroviário de São Paulo.</b>
</p>

---

## 📌 Sobre o projeto

O **São Paulo Rail Reliability Analytics** é um projeto de Data Analytics e Geospatial Analytics voltado à análise de falhas, interrupções e ocorrências operacionais no sistema metroferroviário de São Paulo.

A iniciativa combina técnicas de preparação de dados, análise estatística e temporal, geoprocessamento (para representar linhas e estações espacialmente) e Business Intelligence para transformar registros públicos operacionais em indicadores claros sobre a confiabilidade do transporte ferroviário. *(Status atual: 🚧 Em desenvolvimento — etapa de planejamento e definição das fontes de dados).*

---

## 🎯 Objetivos

- Analisar padrões de falhas e ocorrências operacionais na rede metroferroviária de São Paulo.
- Identificar as linhas e estações com maior concentração e impacto de ocorrências.
- Investigar períodos, faixas horárias e dias da semana com maior incidência de falhas.
- Avaliar a tipologia e a duração média das interrupções operacionais.
- Integrar dados espaciais para mapear a distribuição geográfica das ocorrências e pontos críticos da rede.
- Desenvolver mapas interativos e dashboards executivos no Power BI para visualização dos resultados.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Python** | Linguagem principal para coleta, tratamento e análise exploratória dos dados |
| **Pandas & NumPy** | Manipulação de bases, tratamento de datas/horários e cálculos estatísticos |
| **GeoPandas** | Processamento de dados geoespaciais (shapefiles/GeoJSON de linhas e estações) |
| **SQL** | Estruturação, consulta e gerenciamento das bases analíticas |
| **Power BI** | Modelagem e construção dos dashboards e mapas interativos |
| **Git & GitHub** | Controle de versão e documentação do portfólio |

---

## 🏗️ Arquitetura e estrutura

A solução organiza o fluxo de análise desde a coleta de dados públicos até a camada visual em quatro pilares principais:

- **Análise Operacional:** Volumetria de ocorrências por linha, ranking das estações mais afetadas, distribuição por categoria de falha e análise de duração das interrupções.
- **Análise Temporal:** Distribuição de ocorrências por faixa horária, comparativo por dia da semana, evolução histórica e identificação de sazonalidades e padrões recorrentes.
- **Geospatial Analytics (`GeoPandas`):** Representação espacial das linhas metroferroviárias, geolocalização das estações, cruzamento espacial das ocorrências e mapeamento de gargalos geográficos.
- **Dashboard Power BI:** Painel interativo reunindo indicadores gerais de confiabilidade, rankings operacionais, curvas temporais, duração das falhas e mapa interativo da rede.

<pre>
sp-rail-reliability-analytics/
├── data/
│   ├── raw/                        # Bases brutas de ocorrências e arquivos geográficos (GeoJSON/Shapefile)
│   └── processed/                  # Tabelas tratadas e camadas espaciais prontas para análise
├── notebooks/
│   ├── 01_data_cleaning_eda.ipynb
│   └── 02_geospatial_analysis.ipynb
├── sql/
│   └── queries_analiticas.sql      # Consultas SQL para estruturação e extração de métricas
├── powerbi/
│   └── sp-rail-reliability.pbix    # Dashboard interativo e mapa da rede metroferroviária
└── README.md                       # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar os notebooks, consultas e abrir o dashboard localmente, é necessário ter:

- **Python 3.8** ou superior instalado.
- **Jupyter Notebook**, **JupyterLab** ou **Visual Studio Code** com suporte a arquivos `.ipynb`.
- Bibliotecas Python: `pandas`, `numpy` e `geopandas` (e suas dependências espaciais como `shapely` e `pyproj`).
- **Microsoft Power BI Desktop** instalado (Windows) para visualizar e editar o arquivo `.pbix`.
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/sp-rail-reliability-analytics.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd sp-rail-reliability-analytics
</pre>

### 3. Instale as dependências e execute os notebooks

<pre>
pip install pandas numpy geopandas jupyter
</pre>

Inicie o ambiente Jupyter e execute os notebooks na ordem do pipeline (**Limpeza & EDA** seguido de **Análise Geoespacial**) para gerar as bases tratadas em `data/processed/`.

### 4. Abra o dashboard no Power BI

Navegue até a pasta `powerbi/` e abra o arquivo `.pbix` no **Power BI Desktop** para explorar os indicadores operacionais, temporais e o mapa interativo das linhas e estações.

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais de Análise de Dados, Geoprocessamento e Business Intelligence:

- Limpeza, padronização e análise exploratória de séries temporais de eventos operacionais com **Pandas**.
- Geoprocessamento, manipulação de sistemas de coordenadas (CRS) e junções espaciais com **GeoPandas**.
- Modelagem relacional e consultas analíticas em **SQL**.
- Visualização de dados geográficos e construção de dashboards interativos no **Power BI**.
- Storytelling com dados aplicado à mobilidade urbana e confiabilidade operacional.

---

## 🔮 Possíveis evoluções

- Finalização da etapa de coleta de dados públicos históricos, processamento geoespacial e publicação do dashboard completo.
- Integração com dados meteorológicos (chuvas e alagamentos) para correlacionar eventos climáticos com falhas na rede ferroviária.
- Automatização da coleta de boletins operacionais diários via script em Python.
- Publicação do relatório no **Power BI Service** com link web interativo para navegação direta no navegador.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para fins educacionais e de portfólio, aplicando conceitos de Data Analytics, Geospatial Analytics e Business Intelligence.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
