# Determinantes socioeconômicos da fecundidade nas UFs brasileiras (2012–2023)

**Autora:** Isadora Teixeira de Souza  
**Instituição:** Universidade Federal de Juiz de Fora (UFJF) — Faculdade de Economia  
**Disciplina:** Modelagem Econômica e Ciência de Dados — Prof. Paulo C. Coimbra  
**Entrega:** Artigo científico final (2026)

## Resumo do projeto

Este repositório reúne a documentação e os materiais computacionais do estudo sobre as associações entre a taxa de fecundidade geral (TFG) e quatro indicadores socioeconômicos femininos: escolaridade, participação na força de trabalho, contribuição previdenciária e rendimento real.

A pesquisa considera as 27 unidades da federação brasileiras, no período de 2012 a 2023, e utiliza dados do SINASC/DATASUS e do IBGE.

A estratégia empírica principal emprega regressoras defasadas em um ano, efeitos fixos de UF e ano e erros-padrão agrupados por UF. O estudo também apresenta testes de robustez, tendências estaduais específicas e validação temporal fora da amostra.

**Importante:** os resultados representam associações condicionais e não permitem estabelecer relações de causalidade.

## Estrutura do repositório

```text
artigo/             Artigo científico final em PDF e Word
notebooks/          Notebooks Jupyter/Google Colab utilizados
dados/processados/  Bases processadas disponibilizadas
resultados/         Tabelas e figuras disponíveis
documentacao/       Documentação e informações sobre os dados
README.md           Descrição e instruções do projeto
requirements.txt    Dependências Python
.gitignore          Arquivos excluídos do versionamento
```

A disponibilidade efetiva dos arquivos deve ser consultada nas respectivas pastas. A reprodução integral requer as bases e rotinas computacionais correspondentes a cada resultado.

## Bases de dados

O estudo utiliza três fontes principais:

- **SINASC/DATASUS:** nascidos vivos de mães residentes com 15 a 49 anos, por UF e ano.
- **IBGE — Projeções da População, Revisão 2024:** população feminina de 15 a 49 anos, utilizada como denominador da TFG.
- **IBGE — PNAD Contínua:** indicadores de escolaridade feminina, participação na força de trabalho, contribuição previdenciária e renda real, obtidos a partir de 48 arquivos trimestrais de 2012 a 2023.

Foram utilizados os pesos amostrais V1028 e os fatores de deflação da série “Habitual” para os rendimentos.

A taxa de fecundidade geral é calculada como:

**TFG = (nascidos vivos de mães de 15–49 anos / mulheres de 15–49 anos) × 1.000**

Os indicadores percentuais anuais derivados da PNAD Contínua foram construídos a partir da razão entre as somas trimestrais ponderadas dos numeradores e denominadores, e não pela média simples dos percentuais trimestrais.

**Dimensões das amostras:**

- Painel descritivo: 27 UFs × 12 anos = **324 observações UF–ano**, de 2012 a 2023.
- Amostra principal das regressões: 27 UFs × 11 anos = **297 observações**, de 2013 a 2023, após a defasagem das regressoras.

## Estratégia empírica

A variável dependente é o logaritmo natural da taxa de fecundidade geral, `ln(TFG)`.

As variáveis explicativas são a escolaridade feminina, a participação na força de trabalho, a contribuição previdenciária e o logaritmo da renda real, todas defasadas em um ano.

O modelo principal inclui efeitos fixos de UF e ano, com erros-padrão agrupados por UF.

As verificações de robustez incluem:

- *Wild cluster bootstrap*, com 27 grupos de unidades federativas;
- Tendências lineares específicas por UF;
- Análises complementares de sensibilidade das estimativas.

A validação fora da amostra utiliza os anos de 2013 a 2021 para treinamento e 2022 e 2023 para teste. A especificação auxiliar inclui efeitos de UF e tendência temporal, permitindo extrapolação para anos não observados no treinamento.

As métricas MAE e RMSE são comparadas a uma referência que mantém o valor da TFG de 2021 para cada UF.

**Limitação da validação:** parte das regressoras usadas no teste corresponde a informações posteriormente observadas. Portanto, o exercício avalia desempenho fora da amostra, mas não representa uma previsão integralmente antecipada em 2021.

## Como reproduzir

1. Instalar Python 3.10 ou superior, ou utilizar o Google Colab.
2. Instalar as dependências, quando necessário, usando `pip install -r requirements.txt`.
3. Obter os arquivos CSV processados correspondentes às análises ou reconstruí-los a partir das fontes públicas e dos procedimentos documentados.
4. Abrir o notebook disponível na pasta `notebooks/`.
5. Ajustar os caminhos de leitura dos dados e executar as células na ordem apresentada.
6. Comparar as saídas com as tabelas, figuras e resultados reportados no artigo.

**Observação sobre reprodutibilidade:** o notebook econométrico utiliza uma base previamente processada. A reprodução integral, desde os microdados originais da PNAD Contínua, do SINASC e das projeções populacionais, depende da disponibilização das rotinas de construção dessa base. Resultados apresentados no artigo que não possuam rotina correspondente no notebook devem ser tratados como pendências de reprodução, e não como resultados já verificados pela execução do repositório.

## Principais resultados

A taxa média de fecundidade geral das UFs diminuiu entre 2012 e 2023, enquanto a escolaridade feminina aumentou.

No modelo principal com efeitos fixos de UF e ano, nenhuma das quatro variáveis explicativas apresentou significância estatística individual ao nível de 5%.

As verificações de robustez preservaram a ausência de significância estatística, embora algumas estimativas tenham apresentado variações de magnitude e sinal.

Na validação temporal fora da amostra, o modelo auxiliar apresentou:

| Métrica | Modelo auxiliar | Referência de 2021 |
|---|---:|---:|
| MAE | 2,7411 | 3,0220 |
| RMSE | 3,2676 | 3,7426 |

Apesar do menor erro médio, o modelo superestimou os valores observados de fecundidade em 2022 e 2023.

Os resultados reforçam a importância de distinguir correlações descritivas, associações condicionais e identificação causal.

## Fontes oficiais

- [IBGE — PNAD Contínua: microdados e documentação](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/)
- [IBGE — Projeções da População](https://www.ibge.gov.br/estatisticas/sociais/populacao/9109-projecao-da-populacao.html)
- [DATASUS — Informações sobre o SINASC](https://datasus.saude.gov.br/informacoes-de-saude-tabnet/)

Microdados extensos podem ser acessados diretamente nas fontes oficiais. Para garantir a reprodutibilidade, devem estar disponíveis as bases processadas ou as rotinas e instruções suficientes para reconstruí-las.

## Declaração de uso de inteligência artificial generativa

O **ChatGPT, desenvolvido pela OpenAI, foi a única ferramenta de inteligência artificial generativa utilizada como apoio** à elaboração deste trabalho.

Seu uso compreendeu o planejamento e a organização das etapas da pesquisa, o apoio à elaboração, revisão e depuração de códigos Python, a discussão metodológica, a interpretação preliminar de resultados, a revisão da redação científica, a adequação da estrutura do artigo e a preparação dos materiais de apresentação.

A utilização da ferramenta não substitui a verificação das fontes, a execução dos procedimentos computacionais nem a validação dos resultados. A responsabilidade pelo conteúdo apresentado e pela conferência dos dados, códigos e interpretações permanece com a autora.

## Citação

SOUZA, Isadora Teixeira de. **Determinantes socioeconômicos da fecundidade nas unidades da federação brasileiras: um painel, 2012–2023**. Artigo científico apresentado à disciplina de Modelagem Econômica e Ciência de Dados. Faculdade de Economia, Universidade Federal de Juiz de Fora, Juiz de Fora, 2026.
