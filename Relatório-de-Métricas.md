
# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 19/04/2017 | 1.0 | Criação do documento | Júlio Xavier  |
| 19/04/2017 | 1.1 | Coleta das métricas de código | Júlio Xavier  |
| 19/04/2017 | 1.2 | Coleta das métricas de produtividade | Cecilia Dib  |

----

# Índice

[1. Introdução](#1-introdução)

[2. Acompanhamento das métricas](#2-acompanhamento-das-métricas)

# 1. Introdução

<p align="justify">&emsp;&emsp; O presente documento tem por finalidade documentar as análises das métricas propostas no <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Qualidade">Plano de Gerenciamento de Qualidade</a> realizadas com as ferramentas descritas no mesmo e analisadas pela equipe de gerenciamento do projeto, a fim de tangenciar a qualidade do produto e o desempenho do processo.</p>

# 2. Acompanhamento das métricas

<p align="justify">&emsp;&emsp; Para as métricas de Produtividade, será feito o cálculo de horas planejadas (HP) menos as horas trabalhadas (HT). Os indicadores serão:</p>

* <b>Alta</b>: HT < HP;
* <b>Normal</b>: HT = HP, ou com até 0.75 de diferença (HT-HP);
* <b>Baixa</b>: HT > HP;

<p align="justify">&emsp;&emsp; Para as métricas de Retrabalho, serão utilizados os seguintes indicadores para o percentual de atividades entregues na data:</p>

* <b>Alto</b>: entre 0% e 55%;
* <b>Moderado</b>: 56% a 80%;
* <b>Baixo</b>: 81% a 99%;
* <b>Nenhum</b>: 100;

## 2.1 Iteração 1
### Qualidade do produto: 
<p align="justify">&emsp;&emsp; Por não haver desenvolvimento de código nessa iteração, não houve necessidade de acompanhamento das métricas.</p>

### Desempenho do processo: 

| Atividade             | Horas Planejadas (média) | Horas Trabalhadas (média) |  Produtividade | % Entregue na data | Retrabalho |
|-----------------------|--------------------------|---------------------------|--------------------|---------------|---------------|
| Documento de Visão    | 10                       | 9.75                    | Alta | 93%                | Baixo          |
| Termo de Abertura     | 6.5                      | 4.25                    | Alta | 100%               | Nenhum         |
| Protótipo             | 7                        | 9                       | Baixa | 100%               | Nenhum         |
| Diagrama Casos de Uso | 1.75                     | 2                       | Normal | 100%               | Nenhum         |

## 2.2 Iteração 2
### Qualidade do produto: 
<p align="justify">&emsp;&emsp; Por não haver desenvolvimento de código nessa iteração, não houve necessidade de acompanhamento das métricas.</p>

### Desempenho do processo:

| Atividade                         | Horas Planejadas (média) | Horas Trabalhadas (média) |  Produtividade | % Entregue na data | Retrabalho |
|-----------------------------------|--------------------------|---------------------------|--------------------|---------------|---------------|
| Plano de Gerenciamento de Projeto | 6                        | 7            |      Baixa       | 100%               | Nenhum          |
| EAP                               | 1.75                     | 2.75       |          Baixa     | 100%               | Nenhum          |
| Gerência de Escopo                | 3                        | 3              |      Normal     | 100%               | Nenhum          |
| Gerência de Cronograma            | 7.5                      | 7.25         |       Alta      | 40%                | Alto         |
| Requisitos Não Funcionais         | 4                        | 5.25          |        Baixa    | 63%                | Moderado      |
| Arquitetura                       | 14                       | 4.5            |       Alta    | 78%                | Moderado      |
| Partes Interessadas               | 4.5                      | 3                  |    Alta   | 75%                | Moderado      |
| Gerência de Requisitos            | 7.5                      | 4                   |   Alta   | 98%                | Baixo          |
| Casos de Uso                      | 5                        | 5.75              |      Normal  | 90%                | Baixo          |
| Casos de Teste                    | 7                        | 9                     |  Baixa  | 0%                 | Alto         |
| Gerência da Comunicação           | 1                        | 1.25                |    Normal  | 100%               | Nenhum          |

## 2.3 Iteração 3
### Qualidade do produto: 
<p align="justify">&emsp;&emsp; Apesar de nessa iteração ter ocorrido a primeira etapa de desenvolvimento, não se pode realizar o acompanhamento das métricas devido à problemas encontrados pela equipe de gerência do projeto. </p>

### Desempenho do processo:
| Atividade             | Horas Planejadas (média) | Horas Trabalhadas (média) |  Produtividade | % Entregue na data | Retrabalho |
|-----------------------|--------------------------|---------------------------|--------------------|---------------|---------------|
| Configuração          | 9.75                     | 10                  |   Normal   | 96%                | Baixo          |
| UC 1                  | 13.5                     | 9.5                    |  Alta | 35%                | Alto         |
| UC 2                  | 13.5                     | 12.5                    | Alta | 57.50%             | Moderado      |
| API                   | 20                       | 20                   |   Normal  | 100%               | Nenhum          |
| Gerência da Aquisição | 3                        | 6                    |   Baixa  | 100%               | Nenhum          |
| Gerência dos Riscos   | 12                       | 12                   |  Normal   | 96%                | Baixo          |
| Gerência de RH        | 3                        | 1.5                  |   Alta  | 100%               | Nenhum         |

## 2.4 Iteração 4
### Qualidade do produto: 
<p align="justify">&emsp;&emsp; De acordo com a análise do produto e seu código-fonte utilizando o SonarQube, apesar do código apresentar boa manutenibilidade, podemos elicitar como aspectos negativos: </p> 

- 429 potenciais defeitos no código (Code Smells)
- 22.1% de código duplicado
- 32 vulnerabilidades 
- 99 bugs
- Complexidade alta em alguns arquivos de View e Model
- Necessidade de melhora na confiabilidade do software

### Desempenho do processo:

| Atividade             | Horas Planejadas (média) | Horas Trabalhadas (média) | Produtividade | % Entregue na data | Retrabalho |
|-----------------------|--------------------------|---------------------------|--------------------|---------------|---------------|
| UC 9                  | 9                        | 14                    |  Baixa  | 50%                | Alto         |
| UC 4                  | 13.5                     | 12                    |   Alta | 20%                | Alto         |
| Gerência de Custos    | 8.5                      | 11.75                 |  Baixa  | 100%               | Nenhum          |
| Gerência da Qualidade | 7.25                     | 8.75                  |  Baixa  | 4%                 | Alto         |