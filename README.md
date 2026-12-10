# Previsão de vazão em União da Vitória
 
Projeto final de Ciência de Dados (UTFPR) que estima a **vazão média diária do rio Iguaçu em União da Vitória (PR) com 1, 2 e 3 dias de antecedência**, usando dados abertos do ONS, clima do Open-Meteo e calendário de feriados.
 
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Ridge%20%7C%20Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-gradient%20boosting-189AB4)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL-FFF000?logo=duckdb&logoColor=black)
 
## Resumo
 
O monitoramento da vazão ajuda a acompanhar a disponibilidade de água e a identificar estiagens e cheias. Aqui, o posto de União da Vitória é o alvo, e três postos próximos (Jangada, Madeireira Gavazoni e Solais Novo) entram como informação auxiliar. O projeto percorre o ciclo completo: obtenção e limpeza dos dados originais, integração com clima e feriados, análise exploratória com SQL, modelagem com validação temporal e análise dos erros.
 
**Resultado principal:** um Ridge com histórico regional e clima errou, em média, **50,70 m³/s em D+1**, cerca de **28% menos** que a persistência (usar a última vazão conhecida), e foi o melhor modelo nos três horizontes.
 
## Resultados
 
Erro absoluto médio (MAE, em m³/s) no conjunto de teste (2026). Para cada modelo e horizonte, o cenário foi escolhido na validação (2025).
 
| Modelo | D+1 | D+2 | D+3 |
|---|---:|---:|---:|
| **Ridge** | **50,70** | **82,29** | **114,70** |
| Random Forest | 74,33 | 130,45 | 172,19 |
| XGBoost | 97,04 | 117,16 | 137,19 |
| Persistência (referência) | 70,78 | 99,52 | 123,64 |
 
O ganho do Ridge sobre a persistência foi de 28,4% em D+1, 17,3% em D+2 e 7,2% em D+3: **a vantagem diminui quanto mais longe é a previsão**. Random Forest e XGBoost ficaram piores que a persistência nos três horizontes.
 
### O que mais ajudou? (ablação com o Ridge)
 
| Cenário | D+1 | D+2 | D+3 |
|---|---:|---:|---:|
| Somente alvo + calendário | 56,93 | 90,12 | 119,57 |
| Histórico regional | 57,15 | 89,85 | 120,68 |
| Regional + feriados | 57,23 | 89,96 | 120,88 |
| Regional + clima | 50,70 | 82,29 | 114,70 |
| Regional + clima + feriados | 50,65 | 82,22 | 114,66 |
 
- **O clima foi a fonte que mais reduziu o erro** (de 5% a 11% em relação ao histórico regional sem clima).
- **Feriados** pouco alteraram o resultado.
- **Os postos auxiliares** não melhoraram o Ridge, mas reduziram o erro do Random Forest e do XGBoost.
- Uma checagem complementar com embargo temporal entre treino, validação e teste manteve a conclusão para o Ridge.
 
### Onde o modelo erra
 
O erro se concentra nas **subidas rápidas de vazão**. O maior erro absoluto foi em 02/09/2026 (D+3): a vazão real chegou a 1.507 m³/s e o modelo previu 468 m³/s. O MAE em D+3 foi de 36,52 m³/s nos 25% dos dias de menor vazão e de 195,66 m³/s nos 25% de maior vazão.
 
![Valores reais e previstos em D+1, no conjunto de teste](docs/img/previsto_vs_real_d1.png)
 
## Perguntas de pesquisa e hipóteses
 
| | Pergunta / hipótese | Conclusão |
|---|---|---|
| **P1** | As vazões dos postos próximos melhoram a previsão de União da Vitória (D+1 a D+3) em relação ao histórico do próprio posto e ao clima? | **Suporte parcial.** Ajudaram Random Forest e XGBoost, mas não o Ridge, que foi o melhor modelo. O clima trouxe o maior ganho. |
| **H1** | As séries dos postos auxiliares podem ajudar a prever a vazão de União da Vitória. | Suporte descritivo (correlações de 0,695 a 0,755 com defasagem), sem ganho consistente na previsão. |
| **H2** | A proximidade dos postos se relaciona com sua contribuição preditiva. | **Inconclusiva.** O efeito da distância não foi isolado. |
| **P2** | As estiagens ficaram mais frequentes no período, e é possível antecipar a vazão média do mês seguinte? | **Sem evidência** de agravamento, e a previsão mensal não superou a persistência. |
| **H3** | As estiagens se agravaram ao longo dos anos. | **Não sustentada.** Testes de Kendall com p entre 0,75 e 0,88. |
 
## Dados
 
| Posto | Código ONS | Cobertura |
|---|---|---:|
| União da Vitória (alvo) | 65310001 | 100% |
| Jangada | 65370001 | 100% |
| Madeireira Gavazoni | 65764001 | 98,87% |
| Solais Novo | 65775901 | 100% |
 
- **Vazão:** [Grandezas Fluviométricas, Dados Abertos do ONS](https://dados.ons.org.br/dataset/grandezas_fluviometricas). Período de 2015 a 23/11/2026, com 4.345 dias na base integrada.
- **Clima:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), com precipitação diária e temperaturas média, mínima e máxima, em coordenadas aproximadas de cada posto.
- **Calendário:** biblioteca [`holidays`](https://pypi.org/project/holidays/), com feriados nacionais, pontos facultativos e dias úteis.
- **Lacuna conhecida:** 49 dias seguidos sem registro em Madeireira Gavazoni (10/01 a 27/02/2020). O código só interpola lacunas de até 3 dias, então esse intervalo foi mantido como ausente.
 
Os arquivos brutos do ONS não ficam no repositório. Veja a seção de reprodução.
 
## Como o projeto foi feito
 
1. **Preparação:** identificação dos postos por código, padronização de datas e números, remoção de duplicatas, mediana para valores conflitantes e sinalização de valores suspeitos.
2. **Integração:** união por data de vazão, clima e calendário em bases diárias e mensais, exportadas em Parquet e DuckDB.
3. **Análise exploratória:** cinco consultas SQL (médias móveis, vazão x chuva, estiagem pelo percentil 10, tipo de dia e picos) e análise de correlação com defasagem entre os postos.
4. **Modelagem:** regressão supervisionada, uma para cada horizonte. Atributos: lags de 1, 2, 3, 4, 5, 7, 14 e 30 dias, médias móveis de 3, 7, 14 e 30 dias, indicadores de dados ausentes, clima e calendário, todos usando apenas informação disponível até o dia de origem da previsão.
5. **Validação temporal:** treino de 2015 a 2024, validação em 2025 e teste em 2026, sem embaralhar. O ajuste de hiperparâmetros usa divisões temporais expansivas dentro do treino, e imputação e padronização ficam dentro de um `Pipeline`.
6. **Modelos:** Ridge, Random Forest e XGBoost, com persistência como referência, comparados em cinco cenários de fontes de dados (histórico do alvo, histórico regional, feriados, clima e combinações).
 
### Algumas descobertas da exploração
 
- Outubro tem a maior vazão média mensal, e o maior valor da série foi de 3.542,7 m³/s, em 20/10/2023.
- O percentil 10 da vazão histórica é de 135,94 m³/s.
- A diferença entre dias úteis e não úteis é pequena (teste de Welch, p = 0,576).
- A correlação com União da Vitória é maior com atraso: 3 dias para Jangada (r = 0,695) e 4 dias para Madeireira Gavazoni (r = 0,755) e Solais Novo (r = 0,724).
 
![Correlação entre a vazão dos postos auxiliares e a de União da Vitória, por defasagem](docs/img/correlacao_defasagem.png)
 
### Estiagens
 
Usando o percentil 10 do período de treino (131,92 m³/s) como limiar fixo, 2020 foi o ano mais seco do recorte, com 151 dias abaixo do limiar e uma sequência de 90 dias. Os testes de tendência não mostraram piora ao longo dos anos. Na previsão exploratória do mês seguinte, o Ridge teve MAE de 355,89 m³/s contra 276,18 m³/s da persistência mensal, com apenas 10 meses de teste.
 
![Dias secos por ano, segundo o limiar do treino](docs/img/estiagem_anual.png)
 
## Limitações
 
- Poucos postos auxiliares e coordenadas aproximadas para o clima.
- O ano de 2026 é parcial, e o conjunto de teste tem 327 datas.
- A modelagem original não aplica purga nem embargo nas fronteiras entre treino, validação e teste. Uma comparação complementar foi feita com embargo para o Ridge.
- Todos os modelos erram mais em subidas bruscas de vazão.
- A previsão do mês seguinte tem poucos meses de teste e não supera a persistência.
- O TabPFN não foi treinado neste projeto.
- Correlação entre postos não prova relação causal nem mede o tempo de viagem da água.
 
## Estrutura do repositório
 
```
.
├── etapa2_preparacao_colab.ipynb   # Etapa 2: preparação e integração dos dados
├── etapa_3.ipynb                   # Etapa 3: etapa 2 + consultas SQL e análise estatística
├── etapa4.ipynb                    # Etapa 4: etapas 2 e 3 + modelagem e experimentos
├── docs/img/                       # Figuras usadas neste README
├── requirements.txt
└── README.md
```
 
Os notebooks são cumulativos: cada um repete as etapas anteriores, então `etapa4.ipynb` percorre o pipeline inteiro.
 
## Como reproduzir
 
1. **Ambiente.** O caminho mais simples é o Google Colab. Para rodar localmente:
   ```bash
   git clone https://github.com/GMagan/Ciencia-de-Dados-Projeto-Final.git
   cd Ciencia-de-Dados-Projeto-Final
   pip install -r requirements.txt
   jupyter notebook
   ```
2. **Dados do ONS.** Baixe os arquivos de *Grandezas Fluviométricas* no [portal do ONS](https://dados.ons.org.br/dataset/grandezas_fluviometricas) e coloque-os na pasta `dados_ons/` (no Colab, `/content/dados_ons/`). O notebook para com um aviso se a pasta estiver vazia.
3. **Execução.** Rode `etapa4.ipynb` de cima para baixo. O clima é baixado automaticamente da API do Open-Meteo, e os resultados são salvos na pasta `saida/` (bases em Parquet, banco DuckDB e CSVs de métricas, previsões e hiperparâmetros).
 
## Autores
 
- Igor Diogo Bueno Pimenta ([@igordiogobp](https://github.com/igordiogobp))
- Guilherme Belendir Magan ([@GMagan](https://github.com/GMagan))
 
Projeto desenvolvido na disciplina de Ciência de Dados da **Universidade Tecnológica Federal do Paraná (UTFPR)**, com orientação do Prof. Dr. Eduardo Pena.
 
## Fontes e créditos
 
Dados de vazão: Operador Nacional do Sistema Elétrico (ONS), Dados Abertos. Dados meteorológicos: Open-Meteo. Calendário: biblioteca `holidays`.
 
