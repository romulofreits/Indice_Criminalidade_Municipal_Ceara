# Índice de Criminalidade Municipal (ICM) — Ceará

[![Publicação](https://img.shields.io/badge/Publicação-Repositório%20UFC-003366?style=for-the-badge)](https://www.repositorio.ufc.br/ri/handle/riufc/83758)
[![R](https://img.shields.io/badge/Linguagem-R-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
![Período](https://img.shields.io/badge/Período-2021--2024-64748B?style=for-the-badge)
![Municípios](https://img.shields.io/badge/Municípios-184-16836D?style=for-the-badge)

> **Trabalho de Conclusão de Curso — Bacharelado em Estatística, Universidade Federal do Ceará (UFC), 2025.**
>
> [**Acesse a monografia no Repositório Institucional da UFC**](https://www.repositorio.ufc.br/ri/handle/riufc/83758) · [PDF integral](documentacao/2025_tcc_rbfreitas.pdf)

## Sobre o projeto

O Índice de Criminalidade Municipal (ICM) é um indicador composto desenvolvido para mensurar e acompanhar a criminalidade registrada nos 184 municípios do estado do Ceará, no período de 2021 a 2024. A proposta consiste em sintetizar nove indicadores criminais em três dimensões analíticas, permitindo tanto uma avaliação global quanto uma análise desagregada das diferentes manifestações da violência.

O trabalho integra dados de segurança pública e estimativas populacionais, técnicas de análise estatística descritiva, normalização de indicadores, agregação de medidas multidimensionais e visualização geográfica. Seu objetivo é oferecer subsídios quantitativos ao diagnóstico territorial e ao monitoramento de políticas públicas de segurança.

| Cobertura territorial | Período | Indicadores individuais | Dimensões |
| :---: | :---: | :---: | :---: |
| **184 municípios** | **2021–2024** | **9** | **3** |

## 1. Metodologia de indicadores compostos

Indicadores compostos, também denominados índices sintéticos, são medidas que agregam diferentes indicadores individuais, orientados por um modelo conceitual, para representar fenômenos multidimensionais que não podem ser descritos adequadamente por uma única variável.

A construção do ICM fundamenta-se na metodologia do **Índice de Desenvolvimento Municipal (IDM)**, desenvolvido pelo Instituto de Pesquisa e Estratégia Econômica do Ceará (IPECE), e na abordagem de normalização por distância a um ponto de referência apresentada no *Handbook on Constructing Composite Indicators* da OCDE (2008).

A operacionalização do índice envolve:

1. Definição do fenômeno e de suas dimensões analíticas;
2. Seleção de indicadores e levantamento de dados oficiais;
3. Integração das bases e cálculo das taxas de criminalidade;
4. Análise descritiva e definição de valores de referência e polaridades;
5. Normalização dos indicadores em escala comum;
6. Agregação intradimensional por média aritmética simples;
7. Agregação global por média geométrica e inversão da escala;
8. Classificação, comparação temporal e representação cartográfica dos resultados.

A organização em dimensões permite interpretar separadamente os componentes do índice, evitando que a medida global substitua a análise específica dos indicadores que a originaram.

## 2. Levantamento, tratamento e integração dos dados

### Fontes de dados

| Fonte | Informações utilizadas | Finalidade |
| --- | --- | --- |
| [SSPDS / Supesp — Indicadores de Segurança Pública](https://www.sspds.ce.gov.br/indicadores-de-seguranca-publica/) | Registros criminais por município e tipo de ocorrência | Numeradores das taxas |
| [IBGE — Estimativas da população residente](https://biblioteca.ibge.gov.br/visualizacao/livros/liv102112.pdf) | População municipal no período analisado | Denominadores e classificação por porte populacional |

O processamento foi realizado em **R**, a partir de bases públicas. Os registros criminais foram sumarizados por município, tipo de crime e ano e, posteriormente, integrados às estimativas populacionais pelo código identificador do município, respeitando o ano de referência.

<p align="center">
  <img src="figuras/fluxograma_projeto.png" alt="Fluxograma de coleta, sumarização, integração e construção da base analítica" width="900">
</p>
<p align="center"><em>Figura 1 — Fluxo de construção da base de dados (Figura 4 da monografia).</em></p>

Para cada município $m$, ano $t$ e tipo de crime $i$, a taxa foi calculada como:

$$
T_{m,t,i}=\frac{N_{m,t,i}}{P_{m,t}}\times 100000,
$$

em que $N_{m,t,i}$ representa o número de ocorrências (ou óbitos, conforme o indicador) e $P_{m,t}$ a população total do município no respectivo ano. Os indicadores de grupos vulneráveis também utilizam a população municipal total como denominador, não a população específica de cada grupo.

A base analítica contém o código e o nome do município, o ano e as nove taxas. A cobertura de 184 municípios durante quatro anos corresponde a 736 combinações município-ano. Conforme a monografia, as estimativas utilizadas para 2022 e 2023 são iguais.

### Comparabilidade por porte populacional

Para apoiar comparações entre municípios de porte semelhante, o estudo utilizou a regra de Sturges para orientar o número de classes populacionais:

$$
k=1+\log_2(184)\approx 8{,}52.
$$

Foram estabelecidas nove faixas, com amplitudes ajustadas à distribuição empírica: até 10 mil; 10.001–15 mil; 15.001–20 mil; 20.001–25 mil; 25.001–30 mil; 30.001–40 mil; 40.001–80 mil; 80.001–400 mil habitantes; e Fortaleza em categoria própria (acima de 400 mil). Essa estratificação complementa a análise, mas não altera a fórmula do ICM.

## 3. Estrutura dimensional do ICM

Os nove indicadores foram agrupados segundo a natureza das ocorrências e os grupos populacionais afetados.

<p align="center">
  <img src="figuras/dimensao_indicadores.png" alt="Nove indicadores distribuídos em três dimensões: crimes letais, grupos vulneráveis e crimes patrimoniais" width="900">
</p>
<p align="center"><em>Figura 2 — Estrutura dimensional do ICM (Figura 5 da monografia).</em></p>

## 4. Construção do índice

### 4.1. Valores de referência e polaridade

Todos os indicadores foram tratados como de **polaridade negativa**: maiores taxas representam pior desempenho em relação à criminalidade. A normalização utiliza valores de referência definidos previamente, considerando parâmetros de comparação e percentis empíricos.

| Dimensão | Indicador | Valor de referência | Critério adotado |
| --- | --- | ---: | --- |
| Crimes Letais | CVLI | 10,0000 | Parâmetro de referência adotado no trabalho |
| Crimes Letais | Mortes por intervenção policial | 1,2508 | Percentil 65 |
| Grupos Vulneráveis | Crimes referentes à Lei Maria da Penha | 62,0177 | Percentil 5 |
| Grupos Vulneráveis | Preconceito racial | 0,7344 | Percentil 60 |
| Grupos Vulneráveis | Homofobia e transfobia | 1,2020 | Percentil 70 |
| Grupos Vulneráveis | Crimes contra indígenas | 1,3483 | Percentil 80 |
| Grupos Vulneráveis | Crimes sexuais | 5,3972 | Percentil 10 |
| Crimes Patrimoniais | CVP | 5,3820 | Percentil 5 |
| Crimes Patrimoniais | Furtos | 70,8751 | Percentil 5 |

*Fonte: Quadro 3 da monografia (p. 31). Valores expressos por 100 mil habitantes.*

### 4.2. Normalização dos indicadores

Seja $I_{d,i}$ a taxa observada para o indicador $i$ da dimensão $d$, em determinado município e ano, e $VR_{d,i}$ seu valor de referência. O indicador padronizado é dado por:

$$
IP_{d,i}=\begin{cases}
1, & I_{d,i}\leq VR_{d,i},\\[4pt]
\dfrac{VR_{d,i}}{I_{d,i}}, & I_{d,i}>VR_{d,i}.
\end{cases}
$$

Essa transformação coloca os indicadores em escala comum, com $0<IP_{d,i}\leq 1$. Taxas iguais ou inferiores à referência recebem pontuação 1; taxas superiores recebem pontuações progressivamente menores. Nesta etapa, valores maiores representam melhor desempenho.

### 4.3. Agregação por dimensão

Para cada uma das três dimensões, calcula-se a média aritmética simples dos indicadores padronizados:

$$
MIP_d=\frac{1}{n_d}\sum_{i=1}^{n_d}IP_{d,i},\qquad (n_1,n_2,n_3)=(2,5,2).
$$

O subíndice de criminalidade é obtido mediante a inversão da escala:

$$
ICM_d=1-MIP_d.
$$

A média aritmética atribui igual peso aos indicadores dentro de cada dimensão. A escolha privilegia a transparência metodológica diante da ausência de pesos normativos ou legais consolidados.

### 4.4. Índice global

O índice global é construído pelo complementar da média geométrica das três médias dimensionais:

$$
ICM=1-\sqrt[3]{MIP_1\times MIP_2\times MIP_3}.
$$

Equivalentemente, em função dos subíndices de criminalidade:

$$
ICM=1-\sqrt[3]{(1-ICM_1)(1-ICM_2)(1-ICM_3)}.
$$

A agregação geométrica atribui a mesma importância às três dimensões e limita a compensação entre desempenhos dimensionais distintos. Assim, os nove indicadores não têm necessariamente a mesma contribuição para o índice global.

Após a inversão da escala, valores próximos de **0** indicam menor criminalidade registrada em relação às referências, enquanto valores próximos de **1** indicam maior criminalidade registrada. Um ICM igual a zero não implica ausência de crimes, mas que as taxas se encontram nos limites de referência ou abaixo deles.

Para sintetizar os resultados estaduais, foi calculada a média simples dos índices dos 184 municípios, sem ponderação populacional:

$$
\overline{ICM}_t=\frac{1}{184}\sum_{m=1}^{184}ICM_{m,t}.
$$

*Base metodológica: Equações 3.1–3.3, pp. 33–34 da monografia.*

### 4.5. Classificação dos municípios

A classificação do ICM foi orientada pelo método de **Quebras Naturais de Jenks** (*Jenks Natural Breaks*), implementado em R com a função `classIntervals()` do pacote `classInt`. Os pontos de corte foram arredondados e mantidos constantes ao longo do período, favorecendo a comparabilidade temporal.

| Classe | Intervalo do ICM |
| :---: | --- |
| 1 | ICM > 0,700 |
| 2 | 0,500 < ICM ≤ 0,700 |
| 3 | 0,300 < ICM ≤ 0,500 |
| 4 | ICM ≤ 0,300 |

As classes são agrupamentos relativos ao contexto cearense, e não limites universais de criminalidade.

## 5. Resultados

### 5.1. Evolução do ICM global (2021–2024)

| Ano | Mínimo | P25 | Mediana | Média | P75 | Máximo | DP | CV (%) |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2021 | 0,0350 | 0,3816 | 0,4938 | 0,4898 | 0,6189 | 0,8273 | 0,1653 | 33,76 |
| 2022 | 0,0000 | 0,4238 | 0,5405 | 0,5264 | 0,6554 | 0,8209 | 0,1679 | 31,89 |
| 2023 | 0,0751 | 0,4512 | 0,5272 | 0,5356 | 0,6569 | 0,8297 | 0,1607 | 30,00 |
| 2024 | 0,0898 | 0,4395 | 0,5452 | 0,5391 | 0,6753 | 0,8274 | 0,1648 | 30,57 |

*Fonte: Adaptado da Tabela 6 da monografia (p. 43). DP: desvio padrão; CV: coeficiente de variação.*

O ICM médio passou de **0,4898 em 2021 para 0,5391 em 2024**, sugerindo elevação na intensidade dos registros criminais captados pelo índice. A variabilidade entre os municípios permaneceu relativamente estável.

### 5.2. Número de municípios por classe do ICM

| Classe | 2021 | 2022 | 2023 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| ICM > 0,700 | 21 | 29 | 28 | 36 |
| 0,500 < ICM ≤ 0,700 | 66 | 81 | 84 | 75 |
| 0,300 < ICM ≤ 0,500 | 73 | 55 | 56 | 55 |
| ICM ≤ 0,300 | 24 | 19 | 16 | 18 |
| **Total** | **184** | **184** | **184** | **184** |

*Fonte: Tabela 7 da monografia (p. 44).* O número de municípios na classe de maior ICM aumentou de 21 para 36; na classe de menor ICM, caiu de 24 para 18.

### 5.3. Distribuição espacial do ICM

Os mapas temáticos comparam a distribuição geográfica das classes do ICM em 2021 e 2024, utilizando os mesmos pontos de corte.

<p align="center">
  <img src="figuras/mapa_regioes_icm_2021.png" alt="Mapa do ICM no Ceará em 2021" width="48%">
  <img src="figuras/mapa_regioes_icm_2024.png" alt="Mapa do ICM no Ceará em 2024" width="48%">
</p>
<p align="center"><em>Figuras 3 e 4 — ICM em 2021 (esquerda) e 2024 (direita). Figuras 14 e 15 da monografia.</em></p>

### 5.4. Municípios com os maiores e menores índices em 2024

| Município | ICM 2021 | Posição 2021 | ICM 2024 | Posição 2024 |
| --- | ---: | ---: | ---: | ---: |
| Maracanaú | 0,7137 | 14 | 0,8274 | 1 |
| Sobral | 0,7239 | 11 | 0,8179 | 2 |
| Fortaleza | 0,7793 | 3 | 0,8168 | 3 |
| Baturité | 0,6952 | 24 | 0,8149 | 4 |
| Crato | 0,7094 | 18 | 0,8118 | 5 |
| Caucaia | 0,7774 | 4 | 0,8102 | 6 |
| Quixadá | 0,6939 | 25 | 0,7992 | 7 |
| Cedro | 0,4795 | 98 | 0,7970 | 8 |
| Forquilha | 0,7197 | 12 | 0,7866 | 9 |
| Juazeiro do Norte | 0,7083 | 19 | 0,7862 | 10 |
| Ararendá | 0,3779 | 141 | 0,2607 | 175 |
| Pires Ferreira | 0,4497 | 110 | 0,2382 | 176 |
| Solonópole | 0,3970 | 131 | 0,2247 | 177 |
| Potiretama | 0,3308 | 155 | 0,2094 | 178 |
| Porteiras | 0,2754 | 164 | 0,1857 | 179 |
| Pacoti | 0,2830 | 162 | 0,1806 | 180 |
| Piquet Carneiro | 0,2462 | 169 | 0,1798 | 181 |
| Deputado Irapuan Pinheiro | 0,1503 | 178 | 0,1309 | 182 |
| Granjeiro | 0,1244 | 180 | 0,1215 | 183 |
| Santana do Cariri | 0,0350 | 184 | 0,0898 | 184 |

*Fonte: Adaptado da Tabela 8 da monografia (p. 45). Posição 1 corresponde ao maior índice.*

### 5.5. Evolução dos subíndices dimensionais

| Dimensão (média municipal) | 2021 | 2022 | 2023 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| Crimes Letais | 0,3241 | 0,3622 | 0,3335 | 0,3636 |
| Crimes contra Grupos Vulneráveis | 0,2762 | 0,3006 | 0,3711 | 0,3768 |
| Crimes Patrimoniais | 0,6806 | 0,7095 | 0,7117 | 0,7013 |
| **ICM global** | **0,4898** | **0,5264** | **0,5356** | **0,5391** |

*Fonte: Síntese das Tabelas 6, 11, 14 e 17 da monografia (pp. 43, 53, 57 e 60).* As médias dimensionais são calculadas separadamente; sua agregação não equivale, em geral, à média dos índices globais municipais.

Crimes Patrimoniais foi a dimensão com os maiores valores médios nos quatro anos. A dimensão Crimes contra Grupos Vulneráveis apresentou a maior elevação absoluta entre 2021 e 2024, devendo-se considerar possíveis mudanças na notificação e na capacidade de registro das ocorrências.

### 5.6. Comparação multidimensional: Maracanaú, Sobral e Fortaleza

Os três municípios com maior ICM global em 2024 foram analisados individualmente, comparando a evolução dos subíndices entre 2021 e 2024.

| Município | Crimes Letais (2024) | Grupos Vulneráveis (2024) | Crimes Patrimoniais (2024) | ICM global (2024) |
| --- | ---: | ---: | ---: | ---: |
| Maracanaú | 0,6125 | 0,7504 | 0,9469 | 0,8274 |
| Sobral | 0,7427 | 0,6085 | 0,9401 | 0,8179 |
| Fortaleza | 0,3578 | 0,6704 | 0,9709 | 0,8168 |

*Fonte: Figuras 11, 12 e 13 da monografia.*

<details open>
<summary><strong>Maracanaú — evolução por dimensão</strong></summary>
<p align="center"><img src="figuras/ispm_m.png" alt="Comparação das dimensões do ICM de Maracanaú em 2021 e 2024" width="850"></p>
</details>

<details>
<summary><strong>Sobral — evolução por dimensão</strong></summary>
<p align="center"><img src="figuras/ispm_s.png" alt="Comparação das dimensões do ICM de Sobral em 2021 e 2024" width="850"></p>
</details>

<details>
<summary><strong>Fortaleza — evolução por dimensão</strong></summary>
<p align="center"><img src="figuras/ispm_f.png" alt="Comparação das dimensões do ICM de Fortaleza em 2021 e 2024" width="850"></p>
</details>

Os gráficos originais apresentam as variações percentuais entre os dois anos. A sigla VPA deve ser lida, nessas comparações, como variação acumulada entre 2021 e 2024, não como taxa anualizada.

### 5.7. Tabelas complementares

A [monografia integral](documentacao/2025_tcc_rbfreitas.pdf) contém as demais análises e tabelas de resultados:

| Tabelas | Conteúdo | Páginas da monografia |
| --- | --- | --- |
| 1 | Distribuição municipal por faixa populacional | 24 |
| 2–5 | Estatísticas descritivas dos nove indicadores por ano | 36–41 |
| 6–8 | Estatísticas globais, classes e comparação de posições | 43–45 |
| 9–10 | Maiores e menores ICM por faixa populacional | 49–50 |
| 11–13 | Resultados da dimensão Crimes Letais | 53–56 |
| 14–16 | Resultados da dimensão Crimes contra Grupos Vulneráveis | 57–59 |
| 17–19 | Resultados da dimensão Crimes Patrimoniais | 60–62 |

## 6. Limitações e possibilidades de aprimoramento

- A qualidade do ICM depende da cobertura e da qualidade dos registros oficiais. Ausência de registros não equivale necessariamente à ausência de ocorrências.
- Taxas por 100 mil habitantes podem ser instáveis em municípios pouco populosos; o agrupamento por porte auxilia a interpretação, mas não elimina essa limitação.
- Pode haver sobreposição de registros entre categorias criminais. As mortes por intervenção policial são incluídas como componente de letalidade, sem pressupor que todas constituam crimes.
- Valores de referência, polaridades, pesos e regras de agregação são escolhas metodológicas que condicionam os resultados. A síntese global não substitui a análise dos indicadores individuais.
- A monografia propõe, para trabalhos futuros, suavização estatística de taxas, revisão dos pesos, métodos alternativos de agregação e de definição das faixas populacionais.

> **Nota metodológica:** este README segue o Capítulo 3, especialmente as Equações 3.1–3.3 e o Quadro 3. O resumo da monografia menciona média geométrica nas dimensões, em divergência com a média aritmética especificada no corpo do trabalho. No Apêndice A, há ainda inconsistências nas fichas de alguns indicadores (numeradores e polaridade da Lei Maria da Penha). Aqui, adotam-se as definições do Capítulo 3; a reprodução computacional ainda precisa ser validada com os dados e scripts originais.

## 7. Ferramentas e estrutura do repositório

O trabalho original utilizou **R**, com destaque para tratamento e manipulação de dados (`tidyverse`), análise descritiva e classificação (`classInt`). O repositório documenta os resultados publicados e preserva as visualizações originais disponibilizadas pelo autor.

```text
.
├── README.md
├── documentacao/
│   └── 2025_tcc_rbfreitas.pdf
└── figuras/
    ├── dimensao_indicadores.png
    ├── fluxograma_projeto.png
    ├── mapa_regioes_icm_2021.png
    ├── mapa_regioes_icm_2024.png
    ├── ispm_f.png
    ├── ispm_m.png
    └── ispm_s.png
```

> [!NOTE]
> A monografia foi concluída e publicada em 2025. A documentação computacional do projeto está em organização: os scripts originais e a base analítica consolidada ainda não foram recuperados. Os resultados apresentados aqui foram transcritos da publicação e não representam uma nova execução dos cálculos.

## 8. Referências metodológicas

- OECD. *Handbook on Constructing Composite Indicators: Methodology and User Guide*. Paris: OECD, 2008.
- IPECE. [*Índice de Desenvolvimento Municipal (IDM)*](https://www.ipece.ce.gov.br/wp-content/uploads/sites/45/2025/02/IDM_2019-2022.pdf). Fortaleza, 2025.
- JANNUZZI, P. M. *Indicadores sociais no Brasil: conceitos, fontes de dados e aplicações*. 6. ed. Campinas: Alínea, 2017.
- JENKS, G. F. *The Data Model Concept in Statistical Mapping*. 1967.
- STURGES, H. A. [The Choice of a Class Interval](https://doi.org/10.1080/01621459.1926.10502161). *Journal of the American Statistical Association*, 21(153), 65–66, 1926.
- OLIVEIRA, M. [More crime in cities? On the scaling laws of crime and the inadequacy of per capita rankings—a cross-country study](https://crimesciencejournal.biomedcentral.com/articles/10.1186/s40163-021-00155-8). *Crime Science*, 10, 2021.

## 9. Autoria e citação

**Autor:** Romulo Barros de Freitas  
**Orientador:** Prof. Dr. Manoel Ferreira dos Santos Neto  
**Coorientador:** Prof. Dr. Ronald Targino Nojosa  
**Instituição:** Universidade Federal do Ceará (UFC) — Departamento de Estatística e Matemática Aplicada (DEMA)  
**Defesa:** 31 de julho de 2025.

Para citar o trabalho:

> FREITAS, Romulo Barros de. **Índice de criminalidade municipal: construção e análise de um índice composto a partir de indicadores criminais**. 2025. 71 f. Trabalho de Conclusão de Curso (Graduação em Estatística) – Universidade Federal do Ceará, Fortaleza, 2025.

[**Publicação oficial no Repositório Institucional da UFC**](https://www.repositorio.ufc.br/ri/handle/riufc/83758)
