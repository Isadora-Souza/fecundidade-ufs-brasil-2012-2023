# Determinantes socioeconômicos da fecundidade nas UFs brasileiras (2012–2023)

**Autora:** Isadora Teixeira de Souza  
**Instituição:** Universidade Federal de Juiz de Fora (UFJF), Faculdade de Economia  
**Disciplina:** Modelagem Econômica e Ciência de Dados — Prof. Paulo C. Coimbra  
**Etapa:** 3 — Resultados, robustez e rascunho do artigo (2026)

## Resumo do projeto

Análise das associações entre taxa de fecundidade geral (TFG) e escolaridade feminina, participação na força de trabalho, contribuição previdenciária e rendimento real do trabalho nas 27 unidades da federação brasileiras. O período de referência é 2012–2023. As estimativas principais utilizam regressoras defasadas de um ano, efeitos fixos de UF e ano e erros-padrão agrupados por UF. São reportados testes de robustez (inclusive *wild cluster bootstrap*), tendências próprias das UFs e validação temporal fora da amostra.

**Importante:** as estimativas são associações condicionais, não efeitos causais.

## Estrutura do repositório

```text
artigo/             Artigo da Etapa 3 em PDF e Word
notebooks/          Notebook Jupyter/Google Colab original (a adicionar)
dados/processados/  Bases CSV utilizadas na modelagem (a adicionar)
resultados/         Tabelas e figuras geradas no Colab (a adicionar)
documentacao/       Documentos auxiliares e informações sobre dados
README.md           Documentação deste repositório
requirements.txt    Bibliotecas Python empregadas no trabalho
.gitignore          Arquivos que não devem ser publicados
```

## Bases de dados e definições

- **SINASC/DATASUS:** nascidos vivos de mães residentes de 15 a 49 anos, por UF e ano.
- **IBGE, Projeções da População — Revisão 2024:** população feminina de 15 a 49 anos, denominador da TFG.
- **PNAD Contínua (IBGE):** indicadores de escolaridade, participação, contribuição previdenciária e renda feminina. Foram utilizados 48 arquivos trimestrais de 2012 a 2023 e pesos amostrais V1028.
- **Deflatores trimestrais da PNAD:** fatores da série “Habitual” aplicados à renda antes da agregação anual.

A TFG é calculada como `1000 × nascidos vivos de mães de 15–49 anos / mulheres de 15–49 anos`. Indicadores anuais percentuais foram construídos pela razão entre a soma dos numeradores trimestrais ponderados e a soma dos denominadores correspondentes, multiplicada por 100. A definição precisa de cada indicador está no artigo.

**Tamanho:** painel descritivo 27 UFs × 12 anos = 324 observações (2012–2023); painel das regressões com defasagem de um ano = 297 observações (2013–2023).

## Estratégia empírica

O modelo explicativo principal estima `ln(TFG)` sobre as quatro regressoras defasadas, efeitos fixos de UF e ano. A inferência utiliza erros-padrão agrupados por UF e *wild cluster bootstrap* com 9.999 replicações e 27 clusters. As análises alternativas incluem tendências lineares específicas por UF.

A validação fora da amostra utiliza 2013–2021 para treinamento e 2022–2023 para teste. Para extrapolar no tempo, emprega um modelo auxiliar com efeitos de UF e tendência temporal, em vez de efeitos fixos para anos ainda não observados; os erros MAE e RMSE são comparados à referência que mantém a TFG de 2021 para cada UF. As regressoras usadas no teste incluem valores defasados posteriormente observados, de modo que esse exercício **não** representa previsão integralmente antecipada feita em 2021.

## Como reproduzir

1. Instale Python 3.10 ou superior ou abra o notebook no Google Colab.
2. Instale as bibliotecas com `pip install -r requirements.txt`.
3. Obtenha as bases de fontes públicas indicadas acima. Use, sempre que possível, os scripts e os arquivos de dados processados fornecidos neste repositório.
4. Abra o arquivo `.ipynb` em `notebooks/` e execute as células na ordem, ajustando apenas os caminhos locais quando necessário.
5. Compare as saídas produzidas com as tabelas e figuras do artigo e da pasta `resultados/`.

**Estado do pacote:** o artigo e esta documentação estão presentes. O notebook original, as bases CSV e as figuras ainda precisam ser adicionados para que o repositório possa ser considerado integralmente reproduzível. Não foi realizada uma execução independente em ambiente limpo.

## Resultados em destaque

No modelo principal, nenhuma das quatro regressoras apresentou significância estatística a 5%. Na validação fora da amostra, o modelo auxiliar obteve MAE de **2,7411** e RMSE de **3,2676**, abaixo da referência de 2021 (MAE **3,0220**, RMSE **3,7426**), mas superestimou as médias observadas de 2022 e 2023. Consulte o artigo para tabelas, ressalvas e discussão detalhadas.

## Fontes de dados

- [IBGE — PNAD Contínua: microdados e documentação](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/)
- [IBGE — Projeções da População](https://www.ibge.gov.br/estatisticas/sociais/populacao/9109-projecao-da-populacao.html)
- [DATASUS — SINASC](https://datasus.saude.gov.br/informacoes-de-saude-tabnet/)

Os microdados volumosos não precisam necessariamente ser publicados no GitHub: podem ser disponibilizados os scripts de coleta, instruções de acesso e bases derivadas necessárias, respeitando os termos das fontes.

## Uso de IA generativa

Ferramentas de IA generativa, incluindo ChatGPT, foram utilizadas como apoio ao fluxo computacional, interpretação preliminar e elaboração/revisão de texto. Detalhes devem ser compatíveis com a declaração do artigo e com o uso efetivo das ferramentas pela autora.

## Citação

SOUZA, Isadora Teixeira de. *Determinantes socioeconômicos da fecundidade nas unidades da federação brasileiras: um painel, 2012–2023*. Etapa 3 — Resultados, robustez e draft do artigo. Universidade Federal de Juiz de Fora, 2026.
