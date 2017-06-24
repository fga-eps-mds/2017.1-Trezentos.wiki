------
[1. Indicadores de Qualidade do Processo](#1-indicadores-de-qualidade-do-processo)

* [1.1 Fechamento da _Sprint_](#11-fechamento-da-sprint)

* [1.2 _Burndown_](#12-burndown)

* [1.3 _Velocity_](#13-velocity)

* [1.4 Retrospectiva](#14-retrospectiva)

* [1.5 Quadro de Conhecimento](#15-quadro-de-conhecimento)

[2. Indicadores de Qualidade do Código](#2-indicadores-de-qualidade-do-código)

* [2.1 Métricas](#21-métricas)

* [2.2 Análise](#22-análise)

[3. EVM](#3-evm)

* [3.1 Análise do _Scrum Master_](#31-análise-do-scrum-master)

------

## 1. Indicadores de Qualidade do Processo

### 1.1 Fechamento da _Sprint_

![image](https://user-images.githubusercontent.com/8144779/27415614-4b2195c6-56de-11e7-9e4c-f8eefa1cc224.png)

**Pontos planejados:** 102

**Pontos entregues:** 104

### 1.2 _Burndown_

![chart 1](https://user-images.githubusercontent.com/8144779/27415544-e4c786b4-56dd-11e7-9448-129d6846cc7a.png)

### 1.3 _Velocity_

![chart](https://user-images.githubusercontent.com/8144779/27414710-5acd81d8-56d9-11e7-98a9-806c590dfbef.png)

### 1.4 Retrospectiva

![image](https://user-images.githubusercontent.com/8144779/27414683-3df846ba-56d9-11e7-98e9-74bb24d18561.png)

### 1.5 Quadro de Conhecimento

#### Inicial

![image](https://cloud.githubusercontent.com/assets/8144779/25564660/80eeb5cc-2d8e-11e7-8bcd-06caf89e405d.png)

#### Final

![image](https://user-images.githubusercontent.com/8144779/27414649-0c4c48d2-56d9-11e7-9296-a2e14e4ef53f.png)

## 2. Indicadores de Qualidade do Código

### 2.1 Métricas

#### _Model_

![image](https://user-images.githubusercontent.com/8144779/27511662-83b3b3be-5900-11e7-8e2b-9ad425e3ced8.png)

#### _Controller_

![image](https://user-images.githubusercontent.com/8144779/27511654-5d13c9d8-5900-11e7-8ce4-afad5daebaa8.png)

#### _DAO_

![image](https://user-images.githubusercontent.com/8144779/27511668-9a0f3886-5900-11e7-9080-f9d889fea1ba.png)

#### _View_

![image](https://user-images.githubusercontent.com/8144779/27511672-bf0f0bc0-5900-11e7-9015-48536d7f8118.png)

### 2.2 Análise

#### Cobertura
<p align="justify">A cobertura apresentada apresentada é fruto de uma ferramenta de coleta de cobertura de código e não condiz o mínimo exigido pela disciplina. No entanto, a mesma também não reflete a cobertura atual do código, uma vez que a ferramenta teve problemas em identificar Activities aninhadas ao colher a cobertura.</p>

<p align="justify">Nota-se que há uma classe de teste para quase qualquer classe da aplicação, então ainda que não seja possível evidenciar através de uma ferramenta, é possível garantir que a cobertura de código da aplicação obtida através dos testes é maior do que 90%.</p>

<p align="justify">Algumas métricas do projeto não puderam ser coletadas com a maior precisão possível devido à relação com a necessidade de refatoração funcionalidades/trechos de código que não eram interessantes na fase atual do projeto, ou seja, acabariam por acrescentar tempo e custo ao projeto e ainda devido à padrões arquiteturais de APIs ou complexidade de código. Logo, a equipe, visando a relação custo x benefício, optou por deixar algumas métricas com tal imprecisão, que não se apresenta tão significativa, em prol do andamento e saúde do projeto, tanto de escopo como de custo.</p>

## 3. EVM
#### Análise
O valor planejado e o custo real de cada <i>sprint</i> são os mesmos valores durante todas <i>sprints</i>, sendo um valor x para com duração de uma semana e 2*x para <i>sprints</i> com duração de duas semanas.
##### Uma semana
* PV e AC: R$1,897.20.

##### Duas semanas
*  PV e AC: R$3,794.40.

#####  Sprint 0:

* EV: R$1,264.80;
* CV e SV: -R$632.40;
* CPI e SPI: 0.67.

#####  Sprint 1:

* EV: R$3,276.98;
* CV e SV: R$1,379.78;
* CPI e SPI: 1.73.

#####  Sprint 2:

* EV: R$603.65;
* CV e SV: -R$1,293.55;
* CPI e SPI: 0.32.

#####  Sprint 3:

* EV: R$3,035.52;
* CV e SV: -R$758.88;
* CPI e SPI: 0.80.

#####  Sprint 4:

* EV: R$13,280.40;
* CV e SV: R$11,383.20;
* CPI e SPI: 7.00.

#####  Sprint 5:

* EV: R$632.40;
* CV e SV: -R$1,264.80;
* CPI e SPI: 0.33.

#####  Valores Acumulados da Release 2:

| Sprints |      PV     |      AC     |      EV     |
|:-------:|:-----------:|:-----------:|:-----------:|
|    0    | R$1,897.20  | R$1,897.20  | R$1,264.80  |
|    1    | R$3,794.40  | R$3,794.40  | R$4,541.78  |
|    2    | R$5,691.60  | R$5,691.60  | R$5,145.44  |
|    3    | R$9,486.00  | R$9,486.00  | R$8,180.96  |
|    4    | R$11,383.20 | R$11,383.20 | R$21,461.36 |
|    5    | R$13,280.40 | R$13,280.40 | R$22,093.76 |

##### Custo Planejado
![custo_planejado](https://user-images.githubusercontent.com/17866549/27494352-e2b11dc6-5823-11e7-9f9e-67c2849e0acb.png)

##### Valor Agregado
![valor_agregado](https://user-images.githubusercontent.com/17866549/27493890-e31ab2ce-5821-11e7-81b8-d5f75db63a2a.png)

#### Gráficos
#### EVM Acumulado
![evm_acumulado](https://user-images.githubusercontent.com/17866549/27500738-1d868a50-5840-11e7-97f2-d5d6f87a39c8.png)

#### CV x SV
![cvxsv](https://user-images.githubusercontent.com/17866549/27493888-e30107a2-5821-11e7-91aa-21ae06b4973c.png)

#### CPI x SPI
![chart 1](https://user-images.githubusercontent.com/17866549/27502013-5caa9e04-5847-11e7-8792-fa84fc47d67d.png)

## 4. Considerações finais

<p align="justify">Ainda que todo a metodologia do trezentos ainda não tenha sido adaptada ao aplicativo, a equipe considera obtido êxito no projeto uma vez que, além de alcançados mais de 100% do escopo planejado como aponta o <a href="#3-evm">EVM</a>, o aplicativo deixou pendente apenas a última fase da metodologia, podendo ser aplicada em todo as etapas anteriores, tendo assim valor significativo para o cliente.</p>