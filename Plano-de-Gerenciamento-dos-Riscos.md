# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 28/03/2017 |  1.0   |  Estrutura de Tópicos   | Gabriel Clímaco |
| 28/03/2017 |  1.1   | Tópicos 1 e 7 | Gabriel Clímaco e Cecília Dib |
|29/03/2017|1.2|Adicionando tópicos; Tópicos 2, 3, 4 e 5|Elmar Roberto  |
| 30/03/2017 |   1.3  |  Tópicos 6 e 8   |  Elmar Roberto  |
| 30/03/2017 |   1.4  |  Tópicos 6, 7, 8, 9 e 10 |  Elmar Roberto  |
| 02/04/2017 |   1.5  |  Trocando definições de níveis |  Elmar Roberto  |
| 05/04/2017 |   1.6  |  Modificando tópicos 8 e 9 |  Elmar Roberto  |
| 18/04/2017 |   1.7  |  Revisão do documento |  Cecilia Dib  |
| 19/04/2017 |   1.8  |  Revisão tópico 2 |  Elmar  |

----

# Índice

[1. Introdução](#1-introdução)

[2. Metodologia](#2-metodologia)

[3. Processo de Gerência de Riscos](#3-processo-de-gerência-de-riscos)

[4. Papéis e Responsabilidades](4#-papéis-e-responsabilidades)

[5. Prazos associados](5#-prazos-associados)

[6. Categoria de Riscos](#6-categoria-de-riscos)

[6.1 Detalhamento da EAR](#61-detalhamento-da-ear)

>[6.1.1 Interno](#611-interno)

>[6.1.2 Externo](#612-externo)

[7. Análise dos Riscos](#7-análise-dos-riscos)

[8. Definições de Probabilidades e Impactos de Riscos](#8-definições-de-probabilidades-e-impactos-de-riscos)

[9. Matriz de Probabilidade e Impacto](#9-matriz-de-probabilidade-e-impacto)

[10. Controle e Rastreabilidade](#10-controle-e-rastreabilidade)

[11. Referências](#11-referências)

# 1. Introdução

<p align="justify">O propósito deste documento é identificar e mapear os riscos e as atividades relacionadas a ele e como estas serão estruturadas e executadas no decorrer do projeto. Essa abordagem se dá por necessária pois, na maioria dos projetos de Desenvolvimento de Software, os riscos são eminentes e devem ser gerenciados e controlados, a fim de garantir o sucesso dos produtos desenvolvidos e minimizar, fortemente, os percentuais de falhas e possíveis fracassos por conta de gestão.</p>

# 2. Metodologia
<p align="justify">&emsp;&emsp;A metodologia para o gerenciamento dos riscos será baseada no modelo espiral definido por Boehm em 2004, onde a cada ciclo da espiral, é feito uma análise de riscos para validação. Neste projeto, será feito uma adaptação do modelo, tanto para a parte inicial quanto para a final do projeto. Na parte inicial, as análises serão realizadas ao final de cada iteração e na parte final, as análises serão feitas ao final de cada sprint.</p> 
<p align="justify">&emsp;&emsp;As ferramentas que serão utilizadas para a gerência dos riscos seguem uma ordem de apoio bem sincronizada, a primeira é o What if, que “é uma técnica qualitativa de cunho geral, de simples aplicação e muito útil como primeira abordagem, na identificação e detecção de riscos, em qualquer fase do projeto ou processo.” [2], esta técnica será usada ao início do projeto para levantar os riscos. Método de utilização:</p> 

* Construir a seguinte tabela em grupo pensando nas atividades mais influenciadoras para sequência do projeto:

|Atividade|O que aconteceria se?|Causas|Consequências|Observações|
|:-------:|:-------------------:|:----:|:-----------:|:---------:|
|-|-|-|-|-|

<p align="justify">&emsp;&emsp;A segunda é o Checklist, onde “trata-se de uma ferramenta de contribuição, uma vez que precisa que os riscos já tenham sido identificados anteriormente em outros processos. Serve para verificar a aplicação das medidas recomendadas em processos de análise de risco anteriores. ”[4], ou seja, é uma ótima técnica para complementar o levantamento e monitoramento de aplicações de medidas contra os riscos. As outras ferramentas para concluir o controle dos riscos estão listadas no PmBok, onde serão detalhadas dentro do processo no tópico seguinte. Método de uso do <i>checklist</i>:</p>

* Após identificado os riscos, usando o <i>What If</i> e o registro dos riscos, deve-se elaborar uma lista com <i>checklists</i> verificando se as respostas ao riscos encontrados surtiram efeito. Então as ações de sucesso ficam guardadas. Exemplo:

|Risco|Situação|Resposta|Resultado|
|:-:|:-:|:-:|:-:|
|RN1 - Falha de domínio da tecnologia|Identificado|Mitigar - aplicar treinamentos|Mitigado|

<p align="justify">&emsp;&emsp;Todos os dados que serão utilizados para definir objetivos, escalas e papéis, são vindos do estudo feito por Cláudio Bezerra e Denis [5], onde no periódico deles são listados riscos comuns em projetos de software baseado no estudo de grandes nomes na área e também em pesquisas feitas por eles próprios e do PmBok. A tabela abaixo advém do estudo do periódico, onde mostra os riscos mais apontados em projetos de TI:</p>

![tab](https://cloud.githubusercontent.com/assets/18271197/25181067/a3a8f2a4-24e6-11e7-8681-d6bb53fc5dde.png)

<p align="justify">&emsp;&emsp;No caso deste projeto, será adaptado desconsiderando a parte do estudo baseada no cálculo dos valores do alfa de <i>Crombach</i>, mostrados na última coluna, considerando apenas o estudo de forma empírica.</p>

# 3. Processo de Gerência de Riscos
<p align="justify">&emsp;&emsp;É definido, ainda no PMBOK, como será realizada a gerência, ou seja, a sequência de atividades que possibilitará o monitoramento dos riscos. Abaixo se encontra um diagrama que demonstra o processo que envolve este plano e logo em seguida é explicado cada etapa e sua associação com as ferramentas e fontes de dados escolhidos. O planejamento da gerência não é listado, pois já está fazendo parte da elaboração deste documento.</p>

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
    * <u>Ferramentas:</u> Reavaliação de riscos, revisão técnica em pares e reuniões.

# 4. Papéis e Responsabilidades
<p align="justify">&emsp;&emsp;Os papéis e responsabilidades do projeto foram determinadas de forma que todos os membros do time de gerência participem em conjunto do processo, nas áreas de identificação, no planejamento de respostas e no monitoramento colocando em prática as ferramentas escolhidas. Apenas no graus de análise qualitativa e quantitativa, o grupo será dividido para realizar essa atividade e assim, deixar partes da equipe para desenvolvimento de outras responsabilidades.</p>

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
<p align="justify">&emsp;&emsp;O trabalho de Cláudio Bezerra e Denis [5] visa apresentar uma classificação alternativa de fatores abrangentes de risco com base em análise fatorial exploratória, utilizando o método PCA (Principal Component Analysis), na área de desenvolvimento de software. Com essa pesquisa, foram encontrados 7 fatores que podem aparecer potenciais riscos, onde 6 são relacionados internamente e um externamente. Para complementar os fatores externos, foi utilizado o PmBok que fornece um exemplo de EAR (Estrutura Analítica de Riscos) com algumas colocações externas.</p> 
<p align="justify">&emsp;&emsp;A escolha da montagem da EAR veio pelo fato de dividir os riscos por meio de categorias facilita a ter uma visão mais ampla dos pontos “fracos” do projeto e que devem possuir uma maior atenção dos gestores. Essa categorização é possível de ser feita utilizando esse modelo, a qual ilustra bem as categorias dos riscos e sua hierarquia.</p>

## 6.1 Detalhamento da EAR

![ear](https://cloud.githubusercontent.com/assets/18271197/24579485/fd56b6ce-16cc-11e7-8368-9d597ecc51ac.png)

### 6.1.1 Interno
<p align="justify">&emsp;&emsp;Fatores internos são atribuições que podem afetar o projeto de dentro do contexto da equipe. São inerentes ao projeto, controlado pelo líder, que utiliza ações e atividades diretas para mitiga-los.[6]</p>
<p align="justify">&emsp;&emsp;Tópicos definidos pela equipe para análise e controle dos riscos: Gerenciamento de Projetos, Equipe de Desenvolvimento, Técnico e Organizacional</p>

### 6.1.2 Externo

<p align="justify">&emsp;&emsp;Fatores externos são atribuições que podem afetar o projeto de fora do contexto da equipe. Podem ser influenciados pelo líder, mas não é possível controlá-los [6]. Sendo assim, são colocadas formas de preveção contra esses tipos de riscos.</p>
<p align="justify">&emsp;&emsp;Tópicos definidos pela equipe para análise e prevenção dos riscos: Cliente, Patrocinador, Mercado, Disciplinas Acadêmicas e Valor/Importância Atribuidos ao Projeto.</p>

# 7. Análise dos Riscos
<p align="justify">&emsp;&emsp;Em um Projeto de Software, os riscos podem causar grande impacto caso não sejam bem mapeados e, visto isso, qualquer tipo de risco deve ser identificado e analisado cautelosamente. Devido essa necessidade, foi definido quatro atributos para analisar os riscos (Probabilidade, Impacto, Peso e Prioridade).</p>

<p align="justify">&emsp;&emsp;Relacionado às possibilidades e chances de acontecer o risco, foram de classificados 5 níveis: Raro, Improvável, Moderado, Provável e Quase Certo. Em relação à impacto e quantificando o efeito potencial sobre o risco no projeto, comumente relacionados a escopo, custo, qualidade e tempo foram definidos outros 5 níveis distintos: Insignificante, Minimo, Moderado, Grande e Catastrófico.</p>
<p align="justify">&emsp;&emsp; Logo após todas as definições, é realizada as de  prioridades, onde foram classificados três níveis distintos: Prevenir, Controlar e Mitigar .</p>

# 8. Definições de Probabilidades e Impactos de Riscos

<p align="justify">&emsp;&emsp;Dentro de todo projeto deve-se haver faixas de valores e definições para assim, planejar a forma de se controlar os possíveis riscos que podem ocorrer. Logo abaixo, foram construídas tabelas para fornecer base ao registro dos riscos.</p>

<p align="justify">&emsp;&emsp;A equipe deve se reunir para, com base nas experiências, nos materiais referências e nas ferramentas propostas, definir qual a probabilidade de determinado risco acontecer e seu impacto no projeto. As escalas de probabilidade são definidas em Raro, Improvável, Moderado, Provável e Quase Certo, e as escalas de impacto são definidas em Insignificante, Baixo, Moderado, Alto e Catastrófico.</p>

**Tabela 1 - Pesos para faixas de Probabilidades**

|Probabilidade (P)|Peso|
|:-:|:-:|
|**Raro (< 10%)**|0.2|
|**Improvável (10% - 25%)**|0.4|
|**Moderado (25% - 50%)**|0.6|
|**Provável (50% - 75%)**|0.8|
|**Quase Certo (> 75%)**|1.0|

**Tabela 2 - Pesos para faixas de Impacto**

|Impacto (I)|Descrição|Peso|
|:-:|:-:|:-:|
|**Insignificante**|Quase que imperceptível ao projeto|0.05|
|**Baixo**|Pouca influência no desenvolvimento do projeto|0.10|
|**Moderado**|Notável ao projeto, mas sem grandes consequências|0.20|
|**Alto**|Dificulta o desenvolvimento do projeto|0.40|
|**Catastrófico**|Impossibilita o prosseguimento do projeto|0.80|

<p align="justify">&emsp;&emsp;A equipe definiu, usando como base no guia PmBok, que os principais objetivos do projeto são Custo, Tempo, Escopo e Qualidade(processo, documentação e código). Com isso, foi construída uma tabela, com base nas escalas de impacto dos riscos, em que é inserido descrições de condições e tolerâncias dentro de cada objetivo de projeto para que assim, se tenha noção do que pode ocorrer caso o risco não seja controlado.</p>

**Tabela 3 - Condições e Tolerâncias para as Escalas de Impacto de um Risco**

|Impacto/Objetivos|Custo|Tempo|Escopo|Qualidade|
|--|:--:|:--:|:--:|:--:|
|**Insignificante**|Aumento insignificante|Aumento dentro do esperado|Diminuição insignificante|Degradação insignificante|
|**Baixo**|Aumento dentro do esperado|Aumento negociável|Áreas secundárias do escopo afetadas|Somente aplicações muito exigentes são afetadas|
|**Moderado**|Aumento negociável|Trabalho lento|Áreas principais do escopo afetadas|Redução da qualidade requer aprovação do patrocinador|
|**Alto**|Recursos com falhas ou defeitos|Produto final incompleto|Redução do escopo inaceitável para o patrocinador|Redução do escopo inaceitável para o patrocinador|
|**Catastrófico**|Recursos inúteis|Produto final do projeto é efetivamente inútil|Produto final do projeto é efetivamente inútil|Produto final do projeto é efetivamente inútil|

# 9. Matriz de Probabilidade e Impacto

<p align="justify">&emsp;&emsp;A tabela abaixo, definida como matriz, e baseada nas tabelas 1 e 2, possibilita a definição de um valor de peso para o risco.</p>

**Tabela 4 - Pesos dos Riscos (PxI)**

|P / I  |0.05|0.10|0.20|0.40|0.80| 
|:-----:|:--:|:--:|:--:|:--:|:--:| 
|**0.2**|0.01|0.02|0.04|0.08|0.16| 
|**0.4**|0.02|0.04|0.08|0.16|0.32| 
|**0.6**|0.03|0.06|0.12|0.24|0.48| 
|**0.8**|0.04|0.08|0.16|0.32|0.64|
|**1.0**|0.05|0.10|0.20|0.40|0.80|

Com base na matriz elaborada, é possível definir o cenário do projeto para cada peso (PxI).

**Tabela 5 - Faixas de cenários**

|P/I|0.05|0.10|0.20|0.40|0.80|
|:-:|:-:|:-:|:-:|:-:|:-:|
|**0.2**|Equilibrado|Equilibrado|Equilibrado|Equilibrado|Crítico|
|**0.4**|Equilibrado|Equilibrado|Equilibrado|Alerta|Crítico|
|**0.6**|Equilibrado|Equilibrado|Alerta|Alerta|Crítico|
|**0.8**|Equilibrado|Alerta|Crítico|Crítico|Crítico|
|**1.0**|Alerta|Crítico|Crítico|Crítico|Crítico|

**Tabela 6 - Faixas de Respostas**

|P / I  |0.05|0.10|0.20|0.40|0.80| 
|:-----:|:--:|:--:|:--:|:--:|:--:| 
|**0.2**|Prevenir|Prevenir|Prevenir|Prevenir|Mitigar| 
|**0.4**|Prevenir|Prevenir|Controlar|Controlar|Mitigar| 
|**0.6**|Prevenir|Controlar|Controlar|Controlar|Mitigar| 
|**0.8**|Prevenir|Controlar|Mitigar|Mitigar|Mitigar|
|**1.0**|Controlar|Mitigar|Mitigar|Mitigar|Mitigar|

<p align="justify">&emsp;&emsp;Caso se tenha que escolher entre dois riscos que tenha o mesmo cenário e a mesma resposta, a prioridade é do com o maior valor de peso, e se esse valor também for igual, os riscos analisados devem ser avaliados ao mesmo tempo.</p>

# 10. Controle e Rastreabilidade
<p align="justify">&emsp;&emsp;Utilizando este documento como base, é possível elaborar o <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Registro-de-Riscos">Registro dos Riscos</a> (RR) para se ter noção de todos os riscos que podem afetar o projeto de forma negativa ou positiva. Os riscos sendo mapeados no RR, é possível ter a noção da prioridade e forma de controle de cada um criando assim, a rastreabilidade de todos. Para garantir a qualidade das atividades de controle sobre os riscos, serão feitas inspeções informais ao final de toda iteração ou sprint elaborando assim, um relatório de controle com situação de combate, prioridade e pedidos de mudanças sobre os riscos monitorados.</p>

# 11. Referências

* [1] PMI (PROJECT MANAGEMENT INSTITUTE). Um Guia do Conhecimento em Gerenciamento de Projetos (Guia PMBOK®) – Quinta Edição. Newtown Square: Project Management Institute, 2009.
* [2] <i>What If</i>, BlogTek - Disponível em: <<http://blogtek.com.br/what-if-ferramenta-identificacao-riscos/>>. Acessado em 28/03/2017.
* [3] Riscos, <i>EasyBok</i> - Disponível em: <<http://www.easybok.com.br/downloads/categorias/11-riscos/>>. Acessado em 28/03/2017.
* [4] Ferramentas de gestão e análise de Riscos, Qualidade Simples - Disponível em: <<http://blog.qualidadesimples.com.br/2016/06/06/6-melhores-ferramentas-de-gestao-e-analise-de -risco/>>. Acessado em 28/03/2017.
* [5] Electronic Document Format(ABNT) LEOPOLDINO, Cláudio Bezerra; BORENSTEIN, Denis. Componentes de risco para a gestão de projetos de software. REAd. Rev. eletrôn. adm. (Porto Alegre),  Porto Alegre ,  v. 17, n. 3, p. 636-659,  Dec.  2011 . Available from <http://www.scielo.br/scielo.php?cript=sci_arttext&pid=S1413-23112011000300003&lng=en&nrm=iso>. access on  30  Mar.  2017.  http://dx.doi.org/10.1590/S1413-23112011000300003.
