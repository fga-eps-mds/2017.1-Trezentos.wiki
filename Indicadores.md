## 1. Indicadores de qualidade do processo

### 1.1 Fechamento da Sprint

<p align="justify">O fechamento da sprint aponta quais histórias dentre as planejadas para a sprint foram concluídas. Esse indicador permite acompanhar o progresso do valor agregado do projeto em relação ao que foi planejado até o momento. O melhor valor para esse indicador é que todas as histórias planejadas foram dadas como concluídas concluídas, caso contrário, é necessário adicioná-la no planejamento da sprint seguinte como débito técnico.</p>

Exemplo:

![image](https://user-images.githubusercontent.com/8144779/27413901-7d51a9f0-56d4-11e7-8434-bb0c9d71689d.png)

### 1.2 Burndown

<p align="justify">O Burndown sinaliza a frequência de trabalho durante uma iteração de desenvolvimento. Para isso, o burndown apresenta o total de pontos planejados para aquela iteração na coluna vertical e o tempo total da iteração. O gráfico é constituído de duas linhas, uma que indica os pontos planejados e que deve diminuir de forma gradativa e constante ao longo do tempo. A outra linha apresenta o progresso real da equipe e deve diminuir a medida que os pontos planejados são entregues. O valor desse indicador permite que a equipe tome conhecimento a respeito da constância dos pontos concluídos e poder planejar melhor as próximas iterações.</p>

Exemplo:

![burndown](https://user-images.githubusercontent.com/8144779/27413488-061e568c-56d2-11e7-8be5-6dddd84cd87f.png)

### 1.3 Velocity

<p align="justify">O Velocity indica a média de pontos que a equipe tem capacidade de realizar no período de uma sprint. O gráfico é constituído de uma coluna que indica os pontos que foram planejados, outra coluna que indica os pontos que foram concluídos -ambos divididos por sprint- e uma linha(velocity) que indica média de pontos que a equipe é capaz de queimar com base naquela sprint e nas anteriores. Esse indicador permite que a equipe tenha conhecimento de sua própria capacidade na hora de planejar os pontos a serem concluídos naquela sprint.</p>

Exemplo:

![velocity](https://user-images.githubusercontent.com/8144779/27314209-c469f442-5548-11e7-8e09-bcd8a5c7dd38.png)

### 1.4 Retrospectiva

<p align="justify">O quadro de retrospectiva apresenta questões levantadas pela equipe durante a última sprint, levando sempre em consideração também o que foi levantado nas sprints passadas. Essas questões estão divididas em 3 categorias: pontos positivos, pontos negativos, pontos a melhorar. Para que um ponto seja classificado em uma das 3 categorias previamente descritas, é necessário que o mesmo seja discutido dentro do grupo e que haja uma concordância de sua classificação. Os pontos positivos indicam o que há de bom no projeto e deve ser mantido; os pontos negativos devem ser atacados o mais rápido possível pois são tópicos que estão prejudicando o projeto; os pontos a melhorar são pontos que não chegam a prejudicar o projeto tanto quanto um ponto negativo, mas que devem ser melhorados para que isso seja evitado. Esse indicador, como já explicado, serve para auxiliar o planejamento da sprint no que diz respeito a melhorar a qualidade do projeto.</p>

Exemplo:

![captura de tela 2017-06-19 as 23 49 35](https://user-images.githubusercontent.com/8144779/27314409-0e7eda92-554a-11e7-91e5-8808b1304711.png)

### 1.5 Quadro de conhecimento

<p align="justify">O quadro de conhecimento aponta o conhecimento de cada membro da equipe de acordo com as tecnologias utilizadas no projeto e outros conhecimentos relevantes(e.g. Metodologia). A legenda abaixo indica o nível de conhecimento que cada membro pode obter em uma tecnologia ou conhecimento:</p>

![image](https://user-images.githubusercontent.com/8144779/27416150-f3c85fd6-56e1-11e7-8126-150c46ae39f0.png)

<p align="justify">Esse indicador serve para mapear o conhecimento da equipe e permitir que o planejamento seja feito de modo a disseminar esse conhecimento entre os membros.</p>

Exemplo:

![quadroconhecimento](https://user-images.githubusercontent.com/8144779/27011564-4f58b27a-4e94-11e7-8316-3a7b287ad993.png) 

## 2. Indicadores de Qualidade do Código

### 2.1 Métricas

Esse indicador permite o mais alto grau de avaliação de código, onde todas as informações advindas deles são utilizadas no final de toda <i>sprint</i> para o planejamento da equipe referente à refatoração. Logo abaixo seguem as métricas usadas no projeto: 

* <b><i>Afferent Connections per Class</i> (ACC):</b> Conexões aferentes de uma classe.
* <b><i>Average Method LOC</i> (AMLOC):</b> Média do número de linhas de código por método.
* <b><i>Average Cyclomatic Complexity per Method</i> (ACCM):</b> Média da Complexidade Ciclomática por método, onde essa métrica pode ser representada através de um grafo de fluxo de controle, onde os nós representam uma ou mais instruções sequenciais e os arcos orientados indicam o sentido do fluxo de controle entre várias instruções.
* <b><i>Number of Methods</i> (NOM):</b> Número de métodos, onde é usado para medir o tamanho das classes em termos das suas operações implementadas.
* <b><i>Coupling Between Objects</i> (CBO):</b> Acoplamento entre objetos, onde é a recíproca da métrica ACC. Mede quantas classes são utilizadas pela classe analisada
* <b><i>Lack of Cohesion in Methods</i> (LCOM4):</b> Ausência de coesão em métodos, onde Para calcular LCOM4 de um módulo, é necessário construir um gráfico não-orientado em que os nós são os métodos e atributos de uma classe. Para cada método, deve haver uma aresta entre ele e um outro método ou variável que ele usa. O valor da LCOM4 é o número de componentes fracamente conectados nesse gráfico.

Legenda das métricas:

![e](https://cloud.githubusercontent.com/assets/18271197/26284083/5da7d266-3e09-11e7-9be4-eb17b9f2744f.png)

Exemplo:

![w](https://cloud.githubusercontent.com/assets/18271197/26284088/753d9078-3e09-11e7-9057-3cbe375cbae9.png)

## 3. EVM 

Todas as informarções relacionadas ao EVM podem ser encontradas no [link](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Earned-Value-Management)