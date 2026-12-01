---
title: "Sinistros de trânsito nas rodovias federais do Ceará, 2021 a 2025"
subtitle: "Relatório final: coleta de dados, modelagem, insights e conclusões"
author: "Victor José de Morais Garcia"
date: "Fortaleza, dezembro de 2026"
lang: pt-BR
---

**Projeto de parceria EBAC e Semantix.** Curso de Análise de Dados, EBAC.

# Resumo

Entre 2021 e 2025, as rodovias federais do Ceará registraram 7.083 sinistros e 825 mortes. A análise dos dados abertos da Polícia Rodoviária Federal (PRF), feita com PySpark e Spark SQL, mostra que:

- **O Ceará mata mais por sinistro do que o Brasil.** São 11,6 mortos a cada 100 sinistros, contra 8,4 na média nacional, o 8º pior índice entre as 27 UFs. A letalidade subiu de 10,1 em 2023 para 13,1 em 2025, mesmo com menos sinistros.
- **As mortes se concentram em poucos lugares.** 30 dos 194 trechos de 10 km (15,5%) concentram metade das mortes.
- **E em poucos horários.** À noite a letalidade é 2,2 vezes a do dia; nas noites de fim de semana chega a 21,3, três vezes a do dia útil diurno.
- **Dois tipos de sinistro explicam metade das mortes.** Colisões frontais e atropelamentos são 14% dos sinistros e 50% das mortes. As frontais ocorrem 87% das vezes em pista simples e têm a contramão como principal causa.
- **Motociclistas e pedestres são as maiores vítimas.** Motos são 32% dos veículos envolvidos e 48% dos mortos; pedestres, 18,5% dos mortos.

A recomendação central é concentrar fiscalização e obras nos trechos e horários críticos, com ações diferentes para a Região Metropolitana de Fortaleza (pedestres e volume) e para o interior (pista simples e colisões frontais).

# 1. O problema

O Brasil registrou 37.150 mortes no trânsito em 2024, o quinto aumento anual seguido (SIM/DataSUS), longe da meta do Plano Nacional de Redução de Mortes e Lesões no Trânsito (Pnatrans) de reduzir pela metade a taxa de mortes até 2030. No Ceará, o trânsito é a segunda maior causa de morte, atrás só dos homicídios.

Como fiscalização, obras e campanhas têm orçamento limitado, a pergunta deste projeto é: **quais trechos, horários, condições e causas concentram os sinistros mais graves nas rodovias federais do Ceará, e onde a prevenção teria maior retorno em vidas?** A justificativa completa está na dissertação da Etapa 1 (`etapa1/`).

# 2. Coleta de dados

## 2.1 Fontes

| Fonte | Descrição | Tipo de dado | Método de acesso | Uso no projeto |
| --- | --- | --- | --- | --- |
| PRF: sinistros agrupados por ocorrência (`datatran`) | Um registro por sinistro: data, hora, BR, km, município, causa, tipo, clima, pista, vítimas e coordenadas | Estruturado (CSV, 30 colunas) | Download direto no portal de dados abertos da PRF (arquivos .zip no Google Drive oficial), 2021 a 2025 | Base principal |
| PRF: sinistros agrupados por pessoa (`acidentes`) | Um registro por pessoa envolvida: tipo de veículo, condutor/passageiro/pedestre, estado físico, idade, sexo | Estruturado (CSV, 35 colunas) | Download direto, mesmo portal, 2021 a 2025 | Perfil das vítimas |
| PRF: anuário e balanços anuais | Totais oficiais de sinistros e mortos | Semiestruturado (HTML e notícias oficiais) | Consulta manual | Validação dos totais |
| DataSUS: SIM | Óbitos por acidente de transporte terrestre | Estruturado (consulta TabNet) | Consulta web | Contexto da dissertação |
| Ipea, ONSV, TCU e imprensa | Custos, séries nacionais e auditoria do Pnatrans | Não estruturado (texto) | Leitura dos relatórios | Contexto e relevância |

A PRF não oferece API para esses dados, e não foi preciso usar raspagem: os arquivos são públicos e baixados diretamente. Todas as fontes são públicas e não identificam pessoas.

## 2.2 Volume coletado

| Base | Arquivos | Registros (Brasil, 2021 a 2025) | Registros (Ceará) | Tamanho descompactado |
| --- | --- | --- | --- | --- |
| Por ocorrência | `datatran2021.csv` a `datatran2025.csv` | 342.670 | 7.083 | 100 MB |
| Por pessoa | `acidentes2021.csv` a `acidentes2025.csv` | 911.550 | 18.280 | 342 MB |

## 2.3 Qualidade dos dados

A base tem boa qualidade: nenhum `id` duplicado e poucos valores ausentes (15 registros sem unidade da PRF e 5 sem classificação). Os problemas tratados foram números com vírgula decimal (`km`, `latitude`, `longitude`), textos que representam ausência (`NA`, `Ignorado`, `Não Informado`), BR igual a 0 e campos com mais de um valor, como `tracado_via` (`Reta;Declive`).

# 3. Modelagem

## 3.1 Arquitetura de dados

O processamento segue a arquitetura em camadas (medalhão), usada em projetos de Big Data:

| Camada | O que contém | Formato | Ferramenta |
| --- | --- | --- | --- |
| Bronze | Arquivos originais da PRF, sem alteração | CSV (`;`, latin-1) | Leitura com PySpark |
| Prata | Dados limpos e tipados: um registro por sinistro e um por pessoa | Parquet particionado por ano | PySpark |
| Ouro | Tabelas prontas para análise e dashboard | CSV (UTF-8) | Spark SQL e pandas |

O Parquet particionado por ano reduz o volume lido quando a análise filtra um período e mantém os tipos de dados entre execuções. O mesmo código roda em um cluster Spark, mudando apenas os caminhos dos arquivos, se a base crescer, por exemplo com a série completa desde 2007.

## 3.2 Tratamento

1. Conversão de tipos: data, hora e contagens; vírgula decimal convertida para ponto.
2. Padronização de ausentes nos campos de texto analisados.
3. Coordenadas fora do território brasileiro anuladas.
4. Variáveis derivadas: ano, mês, fim de semana, faixa horária de 3 horas, trecho de 10 km (ex.: `BR-116 km 0-10`), área urbana ou rural, curva, chuva e `fatal` (pelo menos um morto).
5. Na base por pessoa: agrupamento dos tipos de veículo (motocicleta inclui motoneta e ciclomotor; caminhão inclui cavalo mecânico e reboques), faixa etária e marcação de óbito.

## 3.3 Validação

| Ano | Sinistros CE (base) | Sinistros CE (PRF) | Mortos CE (base) | Mortos CE (PRF) |
| --- | --- | --- | --- | --- |
| 2024 | 1.502 | 1.502 | 185 | 185 |
| 2025 | 1.302 | 1.302 | 171 | 171 |

Os totais do Ceará batem exatamente com o balanço oficial. No Brasil, a base de 2025 tem 46 sinistros a mais e 1 morto a menos que o balanço divulgado, diferença explicada pelas revisões que a PRF faz depois da publicação.

## 3.4 Modelo de dados do dashboard

| Tabela (camada ouro) | Granularidade | Chave | Linhas |
| --- | --- | --- | --- |
| `sinistros_ce_2021_2025` | Um sinistro | `id` | 7.083 |
| `envolvidos_ce_2021_2025` | Uma pessoa envolvida | `id` (liga ao sinistro) | 18.055 |
| `serie_anual_ce_brasil` | Ano e recorte (Ceará ou Brasil) | `ano`, `recorte` | 10 |
| `letalidade_por_uf` | Unidade da federação | `uf` | 27 |
| `fatores_de_risco` | Variável do modelo | `variavel` | 9 |

A tabela de sinistros é a fonte principal do dashboard e liga-se à de envolvidos pelo `id` (um sinistro para várias pessoas).

## 3.5 Modelo estatístico

Para identificar as variáveis mais importantes, ajustei uma regressão logística (GLM binomial do Spark ML) que estima a chance de um sinistro ter pelo menos um morto, com nove variáveis ao mesmo tempo. O resultado é a razão de chances: quantas vezes cada fator multiplica a chance de morte, mantendo os demais constantes.

| Variável | Razão de chances | Intervalo de 95% | Significativo (p < 0,05) |
| --- | --- | --- | --- |
| Atropelamento | 8,9 | 7,0 a 11,4 | Sim |
| Colisão frontal | 6,5 | 5,3 a 8,0 | Sim |
| Pista simples | 2,5 | 2,0 a 3,0 | Sim |
| Noite | 1,6 | 1,3 a 1,9 | Sim |
| Envolve moto | 1,5 | 1,3 a 1,8 | Sim |
| Área rural | 1,4 | 1,1 a 1,7 | Sim |
| Fim de semana | 1,3 | 1,1 a 1,5 | Sim |
| Curva | 1,2 | 0,9 a 1,5 | Não |
| Chuva | 0,9 | 0,7 a 1,3 | Não |

Base: 7.083 sinistros do Ceará, 2021 a 2025. O modelo mostra associação, não causa, e não inclui variáveis que a base não tem, como velocidade e volume de tráfego.

# 4. Principais achados

## 4.1 O Ceará é mais letal que o Brasil, e a situação piorou

![](../img/fig1_letalidade_ce_brasil.png)

A letalidade do Ceará é 1,4 vez a nacional e se afastou dela nos últimos dois anos. Entre 2024 e 2025 os sinistros caíram 13%, mas a letalidade subiu de 12,3 para 13,1. Ou seja, reduzir o número de sinistros não basta: é preciso reduzir a gravidade.

![](../img/fig2_letalidade_uf.png)

O estado é o 8º com maior letalidade nas BRs, à frente de vizinhos como Piauí e Pernambuco.

## 4.2 Quando: noites de fim de semana

![](../img/fig3_mortos_dia_hora.png)

A faixa das 18h às 21h de sábado e domingo concentra 96 mortes, mais do que qualquer outra janela. A letalidade noturna (17,1) é 2,2 vezes a diurna (7,7), e a do fim de semana (15,1) é 1,5 vez a dos dias úteis (10,1).

## 4.3 Onde: dois perfis de trecho crítico

![](../img/fig4_trechos_mais_letais.png)

Metade das mortes está em 30 trechos de 10 km. Eles se dividem em dois perfis:

- **Região Metropolitana de Fortaleza** (BR-116 km 0 a 50 e BR-222 km 0 a 30): muitos sinistros e letalidade baixa, de 4 a 10. O atropelamento é o tipo que mais mata ali (65 das 170 mortes desses trechos).
- **Interior** (BR-222 em Itapajé e Tianguá, BR-116 em Brejo Santo, BR-230 em Várzea Alegre): poucos sinistros e letalidade de 14 a 77.

BR-116, BR-222 e BR-020 somam 85% das mortes, mas as BRs com poucos registros (230, 402, 226 e 403) têm letalidade entre 35 e 56.

## 4.4 Como: colisão frontal e atropelamento

![](../img/fig5_tipos_sinistro.png)

Uma colisão frontal mata em média 47,8 pessoas a cada 100 ocorrências, oito vezes mais que uma colisão traseira. 87% delas acontecem em pista simples, onde a letalidade chega a 52,6. Entre as causas, transitar na contramão é a que mais mata (111 mortes, letalidade 41,0) e responde por 189 das 531 colisões frontais. Ultrapassagem indevida (31,3) e pedestre andando na pista (51,4) estão entre as causas mais letais.

## 4.5 Quem: motociclistas e pedestres

![](../img/fig6_vitimas_por_veiculo.png)

A cada 100 ocupantes de moto envolvidos em sinistros, 7,3 morrem; em automóveis, 2,2. Pedestres têm o maior risco individual: 29,9 mortos a cada 100 envolvidos. 84% dos mortos são homens e 77% têm entre 18 e 59 anos, idade economicamente ativa.

## 4.6 O que mais pesa quando tudo é considerado junto

![](../img/fig7_fatores_de_risco.png)

O modelo confirma os achados anteriores e acrescenta dois pontos. Primeiro, a chuva não aumenta a letalidade; uma explicação possível é que o motorista reduz a velocidade. Segundo, a correlação simples entre envolver moto e ter morte é quase zero, mas no modelo a moto aumenta a chance em 1,5 vez. Isso porque os sinistros com moto se concentram em área urbana (63% contra 39% dos demais) e fora da pista simples, situações menos letais. Comparando situações equivalentes, a moto aumenta o risco.

## 4.7 Hipóteses

| Hipótese | Resultado | Evidência |
| --- | --- | --- |
| 1. Poucos trechos concentram as mortes | Confirmada | 15,5% dos trechos concentram 50% das mortes |
| 2. Colisão frontal é a mais letal e se concentra em pista simples | Confirmada | Letalidade 47,8; 87% em pista simples |
| 3. Noite e fim de semana são mais letais | Confirmada | Noite 17,1 contra 7,7; noite de fim de semana 21,3 |
| 4. Motos pesam mais entre os mortos | Confirmada | 32% dos veículos e 48% dos mortos |

# 5. Conclusões e recomendações

Os dados mostram que o problema do Ceará é a **gravidade**, não o volume de sinistros, e que essa gravidade é concentrada e previsível: tem lugar (30 trechos), horário (noites de fim de semana), tipo (frontal e atropelamento) e vítima (motociclista e pedestre). Isso permite priorizar.

| # | Ação | Onde e quando | Evidência | Quem pode executar |
| --- | --- | --- | --- | --- |
| 1 | Fiscalização concentrada (velocidade, alcoolemia, ultrapassagem) | Nos 30 trechos que somam metade das mortes, de sexta a domingo, das 18h às 24h | Achados 4.2 e 4.3 | PRF |
| 2 | Engenharia contra colisão frontal: faixas adicionais de ultrapassagem, separação física de sentidos, sinalização e sonorizadores | Trechos de pista simples do interior: BR-222 (Itapajé, Tianguá), BR-116 (Brejo Santo), BR-230 (Várzea Alegre) | Achado 4.4 e modelo (pista simples 2,5x; frontal 6,5x) | DNIT |
| 3 | Proteção ao pedestre: passarelas, travessias seguras e iluminação | BR-116 km 0 a 50 e BR-222 km 0 a 30, na Região Metropolitana | Atropelamento é o tipo que mais mata nesses trechos; pedestre tem risco individual de 29,9% | DNIT e prefeituras |
| 4 | Campanhas e fiscalização voltadas a motociclistas (equipamento, habilitação, condução) | Todo o estado, com foco nos trechos urbanos | Motos: 48% dos mortos; risco 3,3 vezes o do automóvel | Detran-CE e PRF |
| 5 | Painel de monitoramento mensal do índice de letalidade por trecho, integrado com dados de saúde | Contínuo | A letalidade subiu mesmo com menos sinistros; o TCU recomendou integrar os dados de sinistros do Pnatrans | Detran-CE, PRF e Secretaria da Saúde |

**Impacto esperado:** como metade das mortes está em 15% dos trechos, uma ação bem focada atinge a maior parte do problema com uma fração do esforço. Se a letalidade do Ceará caísse ao nível médio do Brasil (8,4), cerca de 230 das 825 mortes do período teriam sido evitadas, mantido o mesmo número de sinistros.

# 6. Limitações

- O recorte cobre só rodovias federais; vias estaduais e municipais ficam de fora.
- A causa do sinistro é presumida pelo agente da PRF no local.
- PRF e DataSUS usam critérios e fontes diferentes para registrar óbitos, por isso os totais não coincidem. Este projeto usa a PRF como base e o DataSUS só como contexto.
- A base não traz volume de tráfego por trecho. Um trecho com muitos sinistros pode ter também muito mais veículos; a letalidade por sinistro reduz, mas não elimina, esse viés.
- O modelo estatístico indica associação, não causalidade.

# 7. Dashboard

O dashboard no Looker Studio resume os achados em duas páginas: **Panorama** (indicadores, evolução, mapa de calor por dia e horário, ranking de trechos e mapa) e **Causas e vítimas** (tipos de sinistro, causas, condições da via, vítimas por tipo de veículo e fatores de risco).

Link: https://lookerstudio.google.com/reporting/d75623d9-6f62-4007-9a6f-113031a07455 (PDF em docs/dashboard_looker.pdf)

# 8. Reprodutibilidade

O notebook `notebooks/analise_exploratoria_sinistros_ce.ipynb` executa todo o processo, da extração dos arquivos às tabelas da camada ouro e aos gráficos. Para reproduzir, basta colocar os 10 arquivos .zip da PRF em `dados/brutos/`, instalar o PySpark e rodar o notebook do início ao fim.

# Referências

- Polícia Rodoviária Federal. Dados abertos de sinistros (2021 a 2025). <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf>
- Polícia Rodoviária Federal. Anuário 2025. <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/diest-arquivos/anuario-2025_final.html/@@display-file/file>
- Tribunal de Contas da União. Tribunal avalia plano nacional para reduzir mortes e lesões no trânsito. <https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-plano-nacional-para-reduzir-mortes-e-lesoes-no-transito>
- Portal do Trânsito / ONSV. Mortes no trânsito avançam pelo quinto ano seguido no Brasil (2026).
- O Povo. Acidentes de trânsito são a segunda maior causa de mortes no CE (26 ago. 2026).
- Ipea; PRF. Acidentes de trânsito nas rodovias federais brasileiras: caracterização, tendências e custos para a sociedade. Brasília: Ipea, 2015.
