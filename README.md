# Onde, quando e por que se morre nas rodovias federais do Ceará

Análise dos sinistros de trânsito nas BRs do Ceará entre 2021 e 2025, com os dados abertos da Polícia Rodoviária Federal (PRF), PySpark, Spark SQL e Looker Studio.

Projeto de parceria **EBAC e Semantix**, Curso de Análise de Dados.
Autor: **Victor José de Morais Garcia**, Fortaleza (CE)

**Dashboard:** https://lookerstudio.google.com/reporting/d75623d9-6f62-4007-9a6f-113031a07455 (PDF em docs/dashboard_looker.pdf)
**Relatório final:** [`docs/relatorio_final.pdf`](docs/relatorio_final.pdf) (também em [Markdown](docs/relatorio_final.md))
**Notebook:** [`notebooks/analise_exploratoria_sinistros_ce.ipynb`](notebooks/analise_exploratoria_sinistros_ce.ipynb)

---

## Principais resultados

![Letalidade Ceará x Brasil](img/fig1_letalidade_ce_brasil.png)

- **O Ceará mata mais por sinistro.** São 11,6 mortos a cada 100 sinistros nas BRs, contra 8,4 no Brasil, o 8º pior índice entre as 27 UFs. A letalidade subiu de 10,1 em 2023 para 13,1 em 2025, mesmo com menos sinistros.
- **Poucos trechos concentram as mortes.** 30 dos 194 trechos de 10 km (15,5%) somam metade das 825 mortes do período.
- **Noite de fim de semana é o momento mais crítico.** Letalidade de 21,3, três vezes a do dia útil diurno.
- **Colisão frontal e atropelamento:** 14% dos sinistros e 50% das mortes. 87% das colisões frontais ocorrem em pista simples, e a contramão é a principal causa.
- **Motociclistas e pedestres:** motos são 32% dos veículos envolvidos e 48% dos mortos; pedestres, 18,5% dos mortos.

## Recomendações

1. Fiscalização da PRF concentrada nos 30 trechos críticos, de sexta a domingo, das 18h às 24h.
2. Obras contra colisão frontal (faixas de ultrapassagem, separação de sentidos) nos trechos de pista simples do interior.
3. Passarelas, travessias e iluminação para pedestres na BR-116 e na BR-222 da Região Metropolitana de Fortaleza.
4. Campanhas e fiscalização voltadas a motociclistas.
5. Monitoramento mensal da letalidade por trecho, integrado aos dados de saúde.

## Etapas e entregas

| Etapa | Entrega | Onde está |
| --- | --- | --- |
| 1. Problema | Dissertação sobre o problema e a justificativa do uso de dados | [`etapa1/`](etapa1/) |
| 2. Fontes de dados | Fontes, tipo de dado e método de coleta | [`docs/relatorio_final.pdf`](docs/relatorio_final.pdf), seção 2 |
| 3. Análise exploratória | Limpeza, análise descritiva, variáveis importantes e correlações em PySpark e Spark SQL | [`notebooks/`](notebooks/) |
| 4. Relatório de insights | Achados, relevância e recomendações | [`docs/relatorio_final.pdf`](docs/relatorio_final.pdf), seções 4 e 5 |
| 5. Visualização | Dashboard no Looker Studio | Link no topo desta página |

## Dados

| Fonte | Tipo | Coleta |
| --- | --- | --- |
| [PRF: dados abertos de sinistros](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf), por ocorrência e por pessoa, 2021 a 2025 | Estruturado (CSV) | Download direto dos arquivos .zip |
| [PRF: Anuário 2025](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/diest-arquivos/anuario-2025_final.html/@@display-file/file) | Semiestruturado | Consulta, para validar os totais |

Volume: 342.670 sinistros e 911.550 registros de pessoas no Brasil, sendo 7.083 sinistros no Ceará.

## Arquitetura

| Camada | Conteúdo | Formato | Pasta |
| --- | --- | --- | --- |
| Bronze | Arquivos originais da PRF | CSV | `dados/brutos/` (não versionado) |
| Prata | Dados limpos e tipados | Parquet particionado por ano | `dados/prata/` (não versionado) |
| Ouro | Tabelas para o dashboard | CSV | [`dados/ouro/`](dados/ouro/) |

## Como reproduzir

1. Baixe no portal da PRF os arquivos `datatran2021.zip` a `datatran2025.zip` e `acidentes2021.zip` a `acidentes2025.zip` e coloque em `dados/brutos/`.
2. Instale o PySpark: `pip install pyspark` (no Google Colab, `!pip install pyspark`).
3. Rode o notebook do início ao fim. Ele gera as camadas prata e ouro e os gráficos da pasta `img/`.

## Estrutura

```
├── README.md
├── etapa1/      dissertação (PDF e Word)
├── docs/        relatório final (PDF e Markdown)
├── notebooks/   análise exploratória em PySpark
├── dados/ouro/  tabelas usadas no Looker Studio
└── img/         gráficos
```

## Ferramentas

Python, PySpark, Spark SQL, Spark ML (regressão logística), pandas, Matplotlib, Looker Studio e GitHub.

## Contato

Victor José de Morais Garcia: [LinkedIn](https://www.linkedin.com/in/victorjmgarcia/) | [GitHub](https://github.com/victorjmgarcia)
