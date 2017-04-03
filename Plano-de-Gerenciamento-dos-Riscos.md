# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 28/03/2017 |  1.0   |  Estrutura de Tópicos   | Gabriel Clímaco |
| 28/03/2017 |  1.1   | Tópicos 1 e 7 | Gabriel Clímaco e Cecília Dib |
|29/03/2017|1.2|Adicionando tópicos; Tópicos 2, 3, 4 e 5|Elmar Roberto  |
| 30/03/2017 |   1.3  |  Tópicos 6 e 8   |  Elmar Roberto  |
| 01/04/2017 |   1.4  |  Tópicos 6, 7, 8, 9 e 10 |  Elmar Roberto  |

----

# Índice

[1. Introdução](#1-introdução)

[2. Metodologia](#2-metodologia)

[3. Processo de Gerência de Riscos](#3-processo-de-gerência-de-riscos)

[4. Papéis e Responsabilidades](4#-papéis-e-responsabilidades)

[5. Prazos associados](5#-prazos-associados)

[6. Categoria de Riscos](#6-categoria-de-riscos)

[6.1 Detalhamento da EAR](#61-detalhamento-da-ear)

[6.1.1 Interno](#611-interno)

[6.1.2 Externo](#612-externo)

[7. Análise dos Riscos](#7-análise-dos-riscos)

[8. Definições de Probabilidades e Impactos de Riscos](#8-definições-de-probabilidades-e-impactos-de-riscos)

[9. Matriz de Probabilidade e Impacto](#9-matriz-de-probabilidade-e-impacto)

[10. Controle e Rastreabilidade](#10-controle-e-rastreabilidade)

# 1. Introdução

<p align="justify">O propósito deste documento é identificar e mapear os riscos e as atividades relacionadas a ele e como estas serão estruturadas e executadas no decorrer do projeto. Essa abordagem se dá por necessária pois, na maioria dos projetos de Desenvolvimento de Software, os riscos são eminentes e devem ser gerenciados e controlados, a fim de garantir o sucesso dos produtos desenvolvidos e minimizar, fortemente, os percentuais de falhas e possíveis fracassos por conta de gestão.</p>

# 2. Metodologia
<p align="justify">&emsp;&emsp;A metodologia para o gerenciamento dos riscos será baseada no modelo espiral definido por Boehm em 2004, onde a cada ciclo da espiral, é feito uma análise de riscos para validação. Neste projeto, será feito uma adaptação do modelo, tanto para a parte inicial quanto para a final do projeto. Na parte inicial, as análises serão realizadas ao final de cada iteração e na parte final, as análises serão feitas ao final de cada sprint.</p> 
<p align="justify">&emsp;&emsp;As ferramentas que serão utilizadas para a gerência dos riscos seguem uma ordem de apoio bem sincronizada, a primeira é o What if, que “é uma técnica qualitativa de cunho geral, de simples aplicação e muito útil como primeira abordagem, na identificação e detecção de riscos, em qualquer fase do projeto ou processo.” [2], esta técnica será usada ao início do projeto para levantar os riscos. A segunda é o Checklist, onde “trata-se de uma ferramenta de contribuição, uma vez que precisa que os riscos já tenham sido identificados anteriormente em outros processos. Serve para verificar a aplicação das medidas recomendadas em processos de análise de risco anteriores. ”[4], ou seja, é uma ótima técnica para complementar o levantamento e monitoramento de aplicações de medidas contra os riscos. As outras ferramentas para concluir o controle dos riscos estão listadas no PmBok, onde serão detalhadas dentro do processo no tópico seguinte.</p>
<p align="justify">&emsp;&emsp;Todos os dados que serão utilizados para definir objetivos, escalas e papéis, são vindos do estudo feito por Cláudio Bezerra e Denis [5], onde no periódico deles é listado riscos comuns em projetos de software baseado no estudo de grandes nomes na área e também em pesquisas feitas por eles próprios e do PmBok.</p>

# 3. Processo de Gerência de Riscos
<p align="justify">&emsp;&emsp;É definido, ainda no PMBOK, como será realizada a gerência, ou seja,a sequência de atividades que possibilitará o monitoramento dos riscos. Abaixo se encontra um diagrama que demonstra o processo que envolve este plano e logo em seguida é explicado cada etapa e sua associação com as ferramentas e fontes de dados escolhidos. O planejamento da gerência não é listado, pois já está fazendo parte da elaboração deste documento.</p>

![etapasRiscos](https://cloud.githubusercontent.com/assets/18271197/24564316/d793807a-1627-11e7-829f-7f1d1ff5ea19.png)

* **Planejar o Gerenciamento dos Riscos**
    * <u>Objetivo:</u> Nesta fase** é definido como as atividades de gerenciamento dos riscos serão dirigidas ao longo do projeto [1].
    * <u>Ferramentas e técnicas:</u> Reuniões e opinião especializada.
 
* **Identificar Riscos**
    * <u>Objetivo:</u> O processo de determinação dos riscos que podem afetar o projeto e de documentação das suas características [1]. 
    * <u>Ferramentas e técnicas:</u> What If, riscos levantados no periódico de Cláudio Bezerra e Denis [5], análise de premissas e SWOT.

* **Analisar Qualitativamente**
    * <u>Objetivo:</u> O processo de priorização de riscos para análise ou ação posterior através da avaliação e combinação de sua probabilidade de ocorrência e impacto [1]. 
    * <u>Ferramentas e técnicas:</u> Checklist, Avaliação de probabilidade e impacto dos riscos, matriz de probabilidade e impacto.

* **Analisar Quantitativamente**
    * <u>Objetivo:</u> O processo de analisar numericamente o efeito dos riscos identificados nos objetivos gerais do projeto.
    * <u>Ferramentas e técnicas:</u> Técnica de coleta e apresentação de dados e opinião especializada.

* **Planejar Respostas**
    * <u>Objetivo:</u> O processo de desenvolvimento de opções e ações para aumentar as oportunidades e reduzir as ameaças aos objetivos do projeto.
    * <u>Ferramentas:</u> Estratégias para riscos negativos ou ameaças, estratégias para riscos positivos ou oportunidades e estratégias de respostas de contingência.

* **Monitorar**
    * <u>Objetivo:</u> O processo de implementar planos de respostas aos riscos, acompanhar os riscos identificados, monitorar riscos residuais, identificar novos riscos e avaliar a eficácia do processo de gerenciamento dos riscos durante todo o projeto.
    * <u>Ferramentas:</u> Reavaliação de riscos, revisão técnico em pares e reuniões.

# 4. Papéis e Responsabilidades
<p align="justify">&emsp;&emsp;Os papéis e responsabilidades do projeto foram determinadas de forma que todos os membro do time de gerência participem em conjunto do processo, nas áreas de identificação, no planejamento de respostas e no monitoramento colocando em prática as ferramentas escolhidas. Apenas no graus de análise qualitativa e quantitativa, o grupo será dividido para realizar essa atividade e assim, deixar partes da equipe para desenvolvimento de outras responsabilidades.</p>

* **Planejar o Gerenciamento dos Riscos**
    * **Papéis** 
        * <u>Líder:</u> Elmar Roberto.
        * <u>Apoio:</u> PmBok.
        * <u>Membros de atividades:</u> Time de gerência. 
    * **Responsabilidades** 
        * <u>Líder:</u> Elaborar o plano de gerenciamento de riscos e liderar a reunião.
        * <u>Apoio:</u> Fornecer embasamento para a atividade.
        * <u>Membros de atividades:</u> Colocar em funcionamento e manter a prática das ferramentas em ótimo funcionamento.
 
* **Identificar Riscos**
    * **Papéis** 
        * <u>Líder:</u> Elmar Roberto.
        * <u>Apoio:</u> PmBok, periódico [5], What If, patrocinadora, cliente e time de gerência.
        * <u>Membros de atividades:</u> Time de gerência. 
    * **Responsabilidades** 
        * <u>Líder:</u> Coordenar e validar a identificação e documentação dos riscos.
        * <u>Apoio:</u> Fornecer embasamento para a atividade, gerar opinião especializada e apoio para identificação e realizar a análise das premissas e do SWOT.
        * <u>Membros de atividades:</u> Elaborar o registro dos riscos.

* **Analisar Qualitativamente**
    * **Papéis** 
        * <u>Líder:</u> Variável.
        * <u>Apoio:</u> Registro dos riscos, Checklist e matriz de probabilidade e impacto.
        * <u>Membros de atividades:</u> Variável.
    * **Responsabilidades**
        * <u>Líder:</u> Realizar toda a análise.
        * <u>Apoio:</u> Fornecer embasamento para as atividades.
        * <u>Membros de atividades:</u> Atualizar documentos.

* **Analisar Quantitativamente**
    * **Papéis**
        * <u>Líder:</u> Variável.
        * <u>Apoio:</u> Registro dos riscos, Checklist e patrocinadora.
        * <u>Membros de atividades:</u> Variável.
    * **Responsabilidades** 
        * <u>Líder:</u> Realizar toda a análise.
        * <u>Apoio:</u> Fornecer embasamento para as atividades.
        * <u>Membros de atividades:</u> Atualizar documentos.

* **Planejar Respostas**
    * **Papéis**
        * <u>Líder:</u> Variável.
        * <u>Apoio:</u> Registro dos riscos e estratégias para os riscos.
        * <u>Membros de atividades:</u> Time de gerência.
    * **Responsabilidades** 
        * <u>Líder:</u> Liderar planejamento.
        * <u>Apoio:</u> Fornecer informações de registro e ações contrárias aos riscos.
        * <u>Membros de atividades:</u> Planejar respostas e atualizar documentos.

* **Monitorar**
    * **Papéis**
        * <u>Líder:</u> Variável.
        * <u>Apoio:</u> Registro dos riscos.
        * <u>Membros de atividades:</u> Time de gerência.
    * **Responsabilidades**
        * <u>Líder:</u> Coordenar monitoramento.
        * <u>Apoio:</u> Fornecer informações de registro dos riscos.
        * <u>Membros de atividades:</u> Relatar desempenho do trabalho, solicitar mudanças e atualizar documentos.

# 5. Prazos associados
<p align="justify">&emsp;&emsp;Como foi definido no tópico de metodologia, ao final de cada iteração ou sprint será realizada a análise e o planejamento das respostas. O monitoramento será feito ao longo de todo o processo. Mais precisamente, dois dias do final do tempo de iteração ou sprint, começará a gerência daquele ciclo de trabalho, no primeiro dia acontecerão as análises e planejamentos e no segundo dia terá e reavaliação para mudanças, pedido formal (volátil) e atualização de documentos (volátil).</p>

# 6. Categoria de Riscos
<p align="justify">&emsp;&emsp;O trabalho de Cláudio Bezerra e Denis [5] visa apresentar uma classificação alternativa de fatores abrangentes de risco com base em análise fatorial exploratória, utilizando o método PCA (Principal Component Analysis), na área de desenvolvimento de software. Com essa pesquisa, foram encontrados 7 fatores que podem aparecer potenciais riscos, onde 6 são relacionados internamente e um externamente. Para complementar os fatores externos, foi utilizado o PmBok que fornece um exemplo de EAR com algumas colocações externas.</p> 
<p align="justify">&emsp;&emsp;A escolha da montagem da EAR veio pelo fato de dividir os riscos por meio de categorias facilita a ter uma visão mais ampla dos pontos “fracos” do projeto e que devem possuir uma maior atenção dos gestores. Essa categorização é possível de ser feita utilizando esse modelo, a qual ilustra bem as categorias dos riscos e sua hierarquia.</p>

## 6.1 Destalhamento da EAR

![ear](https://cloud.githubusercontent.com/assets/18271197/24579485/fd56b6ce-16cc-11e7-8368-9d597ecc51ac.png)

### 6.1.1 Interno
<p align="justify">&emsp;&emsp;Fatores internos são atribuições que podem afetar o projeto de dentro do contexto da equipe. São inerentes ao projeto, controlado pelo líder, que utiliza ações e atividades diretas para mitiga-los.[6]</p>
<p align="justify">&emsp;&emsp;Tópicos definidos pela equipe para análise e controle dos riscos: Gerenciamento de Projetos, Equipe de Desenvolvimento, Técnico e Organizacional</p>

### 6.1.2 Externo

<p align="justify">&emsp;&emsp;Fatores externos são atribuições que podem afetar o projeto de fora do contexto da equipe. Podem ser influciados pelo líder, mas não é possível controlá-los [6]. Sendo assim, são colocadas formas de preveção contra esses tipos de riscos.</p>
<p align="justify">&emsp;&emsp;Tópicos definidos pela equipe para análise e prevenção dos riscos: Cliente, Patrocinador, Mercado, Disciplinas Acadêmicas e Valor/Importância Atribuidos ao Projeto.</p>

# 7. Análise dos Riscos
<p align="justify">&emsp;&emsp;Em um Projeto de Software, os riscos podem causar grande impacto caso não sejam bem mapeados e, visto isso, qualquer tipo de risco deve ser identificado e analisado cautelosamente. Devido essa necessidade, foi definido quatro atributos para analisar os riscos (Probabilidade, Impacto, Objetivos e Prioridade).</p>

<p align="justify">Relacionado às possibilidades e chances de acontecer o risco, quantificando o efeito potencial sobre o risco no projeto, comumente relacionados a escopo, custo, qualidade e tempo e definindo as prioridades, foram classificados sete níveis distintos: Insignificante, Muito Baixa, Baixa, Média, Alta, Muito Alta e Crítica.</p>

# 8. Definições de Probabilidades e Impactos de Riscos

<p align="justify">&emsp;&emsp;Dentro do planejamento do projeto deve-se haver algum tipo de medição para definir o peso dos riscos encontrados. Logo abaixo, se encontra as tabelas de probabilidade e de condições para impactos no projeto. Os intervalos e pesos foram definidos pela equipe por meio de reunião.</p>

Tabela 1 - Relação entre Probabilidades e Pesos

|   Probabilidade    | Intervalo  | Peso (P)  |
|--------------------|:----------:|:---------:|
| **Insignificante** | 1% - 5%    |    0,1    |
|  **Muito Baixa**   | 6% - 10%   |    0,2    |
|     **Baixa**      | 11% - 15%  |    0,3    |
|     **Média**      | 16% - 25%  |    0,5    |
|      **Alta**      | 26% - 40%  |    0,8    |
|  **Muito Alta**    | 41% - 60%  |    1,2    |
|   **Crítica**      | 61% - 100% |     2     |

<p align="justify">&emsp;&emsp;Os objetivos da tabela abaixo foram escolhidos com base na visão dos gerentes de projeto resumindo de forma significativa a estrutura analítica construída.</p>

TAbela 2 - Condições e Tolerâncias para as Escalas de Impacto de um Risco

|Escalas/Objetivos|Custo|Tempo|Escopo|Qualidade|
|--|:--:|:--:|:--:|:--:|
|**Insignificante**|Aumento insignificante|Aumento insignificante|Diminuição insignificante|Degradação insignificante|
|  **Muito Baixa**   |Aumento negociável|Aumento dentro do esperado|Diminuição dentro do esperado|Somente aplicações muito exigentes são afetadas|
|     **Baixa**      |> 11% - 15% do custo|Aumento negociável|Diminuição negociável|Redução da qualidade requer aprovação do patrocinador|
|     **Média**      |> 16% - 25% do custo|> 16% - 25% do tempo|Áreas secundárias do escopo afetadas|Redução do escopo inaceitável para o patrocinador|
|      **Alta**      |Aumento de mais da metade de recursos previstos|> 26% - 40% do tempo|Áreas principais do escopo afetadas|Produto final do projeto é efetivamente inútil|
|  **Muito Alta**    |Recursos com falhas ou defeitos|Trabalho extremamente lento|Redução do escopo inaceitável para o patrocinador|=|
|   **Crítica**      |Recursos inúteis|Estouro de tempo de transição rentável|Produto final do projeto é efetivamente inútil|=|

# 9. Matriz de Probabilidade e Impacto

<p align="justify">&emsp;&emsp;Na matriz abaixo é definido as distribuições de pesos para relação entre impacto e probabilidade.</p>

|Probabilidade\Impacto|  I  |  MB |  B  |  M  |  A  |  MA |  C  |
|:-------------------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|**Insignificante(I)**| 0,1 | 0,2 | 0,3 | 0,5 | 0,8 | 1,2 |  2  |
| **Muito Baixa(MB)** | 0,2 | 0,3 | 0,5 | 0,8 | 1,2 |  2  | 2,5 |
|    **Baixa(B)**     | 0,3 | 0,5 | 0,8 | 1,2 |  2  | 2,5 |  3  |
|    **Média(M)**     | 0,5 | 0,8 | 1,2 |  2  | 2,5 |  3  | 3,5 |
|    **Alta(A)**      | 0,8 | 1,2 |  2  | 2,5 |  3  | 3,5 |  4  |
| **Muito Alta(MA)**  | 1,2 |  2  | 2,5 |  3  | 3,5 |  4  | 4,5 |
|   **Crítica(C)**    |  2  | 2,5 |  3  | 3,5 |  4  | 4,5 |  5  |

Com base na matriz elaborada é possível definir a faixa de peso para as prioridades.

|     Prioridade   |     Peso    |
|:----------------:|:-----------:|
|**Insignificante**|  0,1 - 0,2  |
|  **Muito Baixa** |  0,3 - 0,5  |
|     **Média**    |  0,8 - 1,2  |
|      **Alta**    |   2 - 2,5   |
|  **Muito Alta**  |   3 - 3,5   |
|  **Muito Alta**  |   4 - 4,5   |
|    **Crítica**   |      5      |

# 10. Controle e Rastreabilidade
<p align="justify">&emsp;&emsp;Utilizando este documento como base, é possível elaborar o Registro dos Riscos (RR) para se ter noção de todos os riscos que podem afetar o projeto de forma negativa ou positiva. Os riscos sendo mapeados no RR, é possível ter a noção da prioridade e forma de controle de cada um criando assim, a rastreabilidade de todos. Para garantir a qualidade das atividades de controle sobre os riscos, serão feitas inspeções informais ao final de toda iteração ou sprint elaborando assim, um relatório de controle com situação de combate, prioridade e pedidos de mudanças sobre os riscos monitorados.</p>