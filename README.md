# Pipeline de Dados — Brasileirão

Pipeline em Python para ingestão, tratamento e carga de dados do Campeonato Brasileiro de Futebol em um banco SQL Server.

## O que o projeto faz

- Lê os dados brutos de classificação e partidas (CSV)
- Trata valores nulos, tipos de dados e datas
- Une os dados de partidas realizadas e não realizadas
- Carrega o resultado tratado em um banco SQL Server

## Tecnologias

Python · Pandas · NumPy · pyodbc · SQLAlchemy · SQL Server

## Estrutura

```
ProjetoBrasileirao/
├── Dados/
│   └── pipeline_brasileirao.ipynb   # notebook com o pipeline
├── Excel/
│   ├── Classificacao.csv
│   ├── Partidas_Realizadas.csv
│   └── Partidas_Nao_Realizadas.csv
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Depois, abra e execute `Dados/pipeline_brasileirao.ipynb`.

## Autor

Kevinn Berliet dos Santos Monteiro
[LinkedIn](https://www.linkedin.com/in/kevinn-berliet/) · [GitHub](https://github.com/KBerliet)
