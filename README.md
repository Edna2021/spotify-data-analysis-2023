# Análise de Dados — Spotify (2023)

## Projeto de Análise Exploratória de Dados | Google Sheets | Looker Studio

## **1. Apresentação do projeto**

Este projeto apresenta uma análise exploratória de dados musicais do Spotify (2023), complementada por informações de outras plataformas de streaming.

O objetivo foi investigar relações entre a presença de músicas em playlists e charts, seu desempenho em reproduções (streams) e características do catálogo musical.

O trabalho percorreu diferentes etapas do processo analítico, desde o diagnóstico e tratamento das bases até a investigação de hipóteses, interpretação dos resultados e construção de um dashboard interativo.

Período de desenvolvimento: outubro a dezembro de 2026.

Contexto: projeto educacional de formação em Análise de Dados.

## **2. Problema de negócio**

A investigação partiu de uma questão central:

**A presença de músicas em playlists e charts está associada a um maior volume de reproduções?**

A partir dessa questão, foram investigadas hipóteses relacionadas a:

- Presença em playlists e volume de streams.

- Indicadores de desempenho em charts.

- Diferenças de desempenho entre grupos de músicas.

- Características e atributos do catálogo musical.

-  de exposição das músicas desde o lançamento.

O propósito foi identificar padrões e associações que pudessem contribuir para a compreensão do desempenho musical, respeitando os limites das informações disponíveis.

## 3. Ferramentas utilizadas

| Ferramenta | Aplicação |
|---|---|
| Google Sheets | Limpeza, tratamento, integração, fórmulas e análise estatística |
| Looker Studio | Visualização de dados e construção do dashboard interativo |
| GitHub | Documentação, organização e apresentação do portfólio |

Recursos e técnicas aplicadas

- PROCV (VLOOKUP)
- IMPORTRANGE
- Estatística descritiva
- Quartis e intervalo interquartil (IQR)
- Correlação de Pearson
- Correlação de Spearman
- Comparação de medianas
- Identificação de valores atípicos (outliers)
- Construção de métricas derivadas

## **4. Etapas de desenvolvimento**

### **4.1 Diagnóstico e preparação dos dados**

Foi realizado o diagnóstico das bases, identificando:

- Valores ausentes.
- Registros duplicados.
- Inconsistências de preenchimento.
- Diferenças de padronização entre categorias.
- Valores armazenados em formatos inadequados.

As decisões de tratamento foram documentadas, preservando os dados originais sempre que possível.

### **4.2 Limpeza e qualidade dos dados**

Entre as principais ações realizadas:

- Identificação e remoção de quatro duplicatas completas.
- Manutenção dos valores ausentes, sem substituição automática por zero.
- Padronização de categorias de países em coluna auxiliar.
- Identificação de valores inconsistentes na coluna de streams.
- Tratamento de registros com formatos inadequados.
- Investigação de inconsistências na classificação de gêneros musicais.

Os valores extremos foram investigados por meio de métodos estatísticos, sem exclusão automática da base principal.

### **4.3 Integração e validação das bases**

Foi realizado o cruzamento das bases Spotify e Competition utilizando PROCV e IMPORTRANGE no Google Sheets.

**Resultado da validação:**

- 839 registros analisados.
- 5 campos comparados por registro.
- 4.195 comparações realizadas.
- Nenhuma divergência identificada nos campos validados.

Também foi investigada a diferença entre as quantidades de registros das duas bases, considerando suas características e correspondências.

### **4.4 Análise exploratória de dados (EDA)**

Foram calculadas medidas estatísticas para compreender a distribuição das variáveis numéricas.

Entre os procedimentos:

- Valores mínimos e máximos.
- Médias e medianas.
- Quartis (Q1 e Q3).
- Intervalo interquartil (IQR).
- Limites para identificação de valores atípicos.
- Distribuição de frequências.

A mediana foi utilizada como medida de referência em análises nas quais os valores extremos poderiam influenciar a média.

## **5. Investigação de hipóteses (H1 a H5)**

O projeto contemplou cinco hipóteses de investigação.

|Hipótese| Abordagem analítica|
|---|---|
|H1| Análise de correlação|
|H2| Análise de correlação|
|H3| Comparação de medianas entre grupos|
|H4| Comparação de medianas entre grupos |
|H5| Análise do tempo de exposição e streams por dia|

### **H1 e H2 — Análise de correlação**

Foram aplicados os coeficientes de Pearson e Spearman para investigar associações entre indicadores de desempenho musical.

### **Resultados da análise de associação com playlists:**

- Pearson: 0,79.
- Spearman: 0,83.
- Pearson após análise de sensibilidade sem os valores extremos: 0,78.

Os resultados indicaram uma associação positiva, que permaneceu próxima mesmo na análise de sensibilidade.

É importante destacar que correlação não demonstra causalidade.

### **H3 e H4 — Comparação entre grupos**

Foram utilizadas medianas para comparar o desempenho de diferentes grupos de músicas, investigando padrões e diferenças entre os indicadores analisados.

### **H5 — Tempo de exposição**

Foi criada a variável tempo de exposição para investigar a influência do período desde o lançamento na comparação do volume acumulado de reproduções.

A métrica de streams por dia foi explorada como uma alternativa para reduzir a distorção decorrente de diferentes períodos de exposição.

Essa aproximação também apresenta limitações, pois não considera todos os fatores que influenciam o desempenho das músicas.

## **6. Principais resultados e aprendizados**

O desenvolvimento do projeto permitiu identificar:

- Associação positiva entre presença em playlists e volume de streams.
- Consistência próxima dos resultados de correlação na análise de sensibilidade.
- Importância da validação e padronização dos dados.
- Influência de valores extremos na interpretação estatística.
- Limitações decorrentes de inconsistências na classificação de gêneros musicais.
- Necessidade de considerar o tempo de exposição nas comparações entre músicas.
- Diferença entre evidências estatísticas e conclusões de negócio.

**Limitações da análise**

Os dados disponíveis não continham informações sobre os investimentos financeiros em curadoria.

Consequentemente, não foi possível calcular o retorno financeiro dessas estratégias.

Além disso, associações estatísticas não permitem afirmar que a presença em playlists causa aumento de streams.

## **7. Dashboard interativo**

Foi desenvolvido um dashboard no Looker Studio, organizado em sete páginas:

1. Visão Geral.
2. A. Curadoria (H1 e H2).
3. Dispersão (H1).
4. B. Sinais (H3).
5. C. Atributos (H4).
6. D. Sazonalidade (H5).
7. Metodologia.

Acesse o dashboard interativo: [[INSERIR LINK PÚBLICO DO LOOKER STUDIO]
](https://datastudio.google.com/reporting/06e998b3-afdb-47b5-8758-8bea4a1f0a17)

## **8. Competências desenvolvidas**

### **Análise e qualidade de dados**

- Data Cleaning.
- Data Quality.
- Data Validation.
- Exploratory Data Analysis (EDA).
- Descriptive Statistics.
- Outlier Detection.

### **Análise estatística**

- Pearson Correlation.
- Spearman Correlation.
- Quartile Analysis.
- Interquartile Range (IQR).
- Median Comparison.

### **Visualização e Business Intelligence**

- Google Sheets.
- Looker Studio.
- Dashboard Development.
- Data Visualization.
- Data Storytelling.

### **Competências analíticas e de negócio**

- Pensamento crítico.
- Investigação de hipóteses.
- Interpretação de resultados.
- Identificação de limitações.
- Comunicação de resultados.
- Documentação e organização de processos.

## **9. Próximas evoluções**

Como continuidade do trabalho, foram identificadas oportunidades de aprofundamento:

- Teste de sensibilidade da data de referência utilizada na H5.
- Síntese executiva dos principais resultados para apresentação à liderança.
- Ampliação das análises com SQL e Python.
- Aplicação de novas técnicas de análise e visualização de dados.

## **10. Considerações finais**

Este projeto representou um passo importante no desenvolvimento de competências em Análise de Dados, conectando conhecimentos de Economia, organização de processos, documentação e qualidade de software ao pensamento analítico.

Mais do que construir gráficos e dashboards, a experiência reforçou a importância de questionar os dados, validar evidências e reconhecer os limites das conclusões.

Analisar dados não é apenas encontrar respostas, mas compreender o quanto podemos confiar nelas.

Projeto desenvolvido para fins educacionais e de construção de portfólio profissional.

## 11. Documentação e materiais de apoio

- Ficha técnica do projeto (PDF): https://drive.google.com/file/d/1NnKwOlhw--blPzY9swQYMI3avivuug36/view?usp=drive_link
- Planilhas utilizadas nas análises: [https://docs.google.com/spreadsheets/d/1mBT4Rk3i9sF3DQ6fwYwhs_NIoH4yibh1GmlI3wrdAMg/edit?usp=drive_link](https://docs.google.com/spreadsheets/d/1a3jSl8xQs4lmb5GE5uOObbCbei--ritvePYzxKpZihg/edit?gid=1093674630#gid=1093674630 )
- Referências e fontes consultadas:
  
  a. https://www.anamid.com.br/como-o-shazam-transforma-a-experiencia-musical-com-tecnologia-de-reconhecimento-de-audio/
  
  b. https://www.youtube.com/watch?v=Gx5S8Ry54TU
  
  
  
