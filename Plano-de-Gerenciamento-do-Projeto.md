## Histórico de Revisão 

|    Data    | Versão |           Descrição           |                   Autor                   |
|:----------:|:------:|:-----------------------------:|:-----------------------------------------:|
| 17/03/2017 |   1.0  |      Criação do Documento     |               Elmar Roberto               |
| 18/03/2017 |   1.1  |   Tópicos 1, 2, 3, 6, 7, 13   |               Elmar Roberto               |
| 19/03/2017 |   1.2  |          Tópico 10            |               Júlio Xavier                 |
| 20/03/2017 |   1.3  |       Tópicos 4, 5 e 8        |              Maria Carolina               |
| 20/03/2017 |   1.4  |        Tópicos 11 e 12        |                Cecilia Dib                |
| 20/03/2017 |   1.5  |           Tópico 9            |                Júlio Xavier                |
| 20/03/2017 |   1.6  | Elaboração da matriz de responsabilidade        |                   Todos                   |
| 28/03/2017 |   2.0  | Revisão do documento        |             Cecilia Dib                  |

----

## Índice

[1. Introdução](#1-introdução)

 >[1.1 Finalidade](#11-finalidade)

 >[1.2 Definições, Acrônimos e Abreviações](#12-definições-acrônimos-e-abreviações)

 >[1.3 Visão Geral](#14-visão-geral)

[2. Escopo do projeto](#2-escopo-do-projeto)

[3. Ciclo de Vida do Projeto](#3-ciclo-de-vida-do-projeto)

 >[3.1 Ciclo Preditivo](#31-ciclo-preditivo)

 >[3.2 Ciclo Adaptativo](#32-ciclo-adaptativo)

[4. Adequação do Modelo Proposto pelo Pmbok](#4-adequação-do-modelo-proposto-pelo-pmbok)

[5. Organização do Projeto e Matriz de Responsabilidade](#5-organização-do-projeto-e-matriz-de-responsabilidade)

[6. Linha de Base do Cronograma](#6-linha-de-base-do-cronograma)

[7. Linha de Base de Comunicação](#8-linha-de-base-de-comunicação)

[8. Manutenção da Integridade das Linhas de Base](#8-manutenção-da-integridade-das-linhas-de-base)

[9. Como será medido o Progresso do Projeto](#9-como-será-medido-o-progresso-do-projeto)

[10. Plano de Gerenciamento de Configuração](#10-plano-de-gerenciamento-de-configuração)

[11. Gestão de mudança de Escopo](#11-gestão-de-mudança-de-escopo)

[12. Gestão de Riscos e Problemas](#12-gestão-de-riscos-e-problemas)

[13. Planos de Gerenciamento](#13-planos-de-gerenciamento)

[14. Referências](#14-referências)

----

## 1. Introdução

### 1.1 Finalidade

<p align="justify"> &emsp;&emsp; Todo projeto deve ter uma organização prévia para listar atividades, tarefas, objetivos, restrições etc, ou seja, a organização completa do início ao fim, e é exatamente isso que este documento propõe, se transformando então na principal referência de organização para a equipe, nele é descrito em alto nível, em conjunto com os planos auxiliares, como será a execução, o controle, o monitoramento e o encerramentos dos processos e atividades, utilizando principalmente o conhecimento adquirido com o PMBOK.</p>

### 1.2 Definições, Acrônimos e Abreviações

* RUP - <i>Rational Unified Process</i> 
* PMI - <i>Project Management Institute</i>
* SPI - <i>Schedule Performance Index</i>
* CPI - <i>Cost Performance Index</i>
* EAP - Estrutura analítica do projeto

### 1.3 Visão Geral

<p align="justify"> &emsp;&emsp; Este documento apresenta de forma simples e direta as linhas de base para a elaboração e construção do projeto Trezentos, passando o escopo, ciclo de vida escolhida, características de organização e responsabilidades, gestão de cronograma, comunicação, mudanças, progresso e riscos, e principalmente o planejamento geral com os planos auxiliares.</p>

## 2 Escopo do Projeto

<p align="justify"> &emsp;&emsp; O acordo do projeto é que se construa uma aplicação mobile, usando do RUP, XP, <i>Scrum</i> e <i>Kanban</i>, para o apoio à utilização da metodologia Trezentos. O aplicativo será desenvolvido de forma nativa para o sistema <i>Android</i> facilitando o acesso para interessados na ideia, o <i>Java</i> é a linguagem padrão para desenvolvimento e o acesso e gerenciamento ao banco será feito com base na linguagem SQL.</p>

<p align="justify"> &emsp;&emsp; Todas as definições mais aprofundadas de gestão e acordos técnicos referentes ao escopo do projeto estão definidos do <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Escopo">Plano de Gerenciamento do Escopo</a>. As definições de tarefas estão listadas na <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Estrutura-Anal%C3%ADtica-do-Projeto-(EAP)">Estrutura Analítica do Projeto (EAP)</a> onde as informações completas e explicativas estão incorporadas no Dicionário da EAP. </p>

## 3. Ciclo de Vida do Projeto

<p align="justify"> &emsp;&emsp; A definição do ciclo de vida de um projeto é a parte crucial para que se tenha a configuração total da organização, pois tudo depende de como as atividades são distribuídas, entendidas e adaptadas. No caso deste contexto, por questões didáticas, já se é definido a mescla dos ciclos de vida preditivo e adaptativo, onde o primeiro será usado na primeira metade do tempo de trabalho e o segunda no resto. Mesmo havendo esta predefinição de uso, cada um possui seu embasamento literário teórico que traz características fundamentais de apoio suficientemente adaptáveis ao tipo de projeto. Nos tópicos abaixo são justificadas as afirmações.</p>

### 3.1 Ciclo Preditivo

<p align="justify"> &emsp;&emsp; Tomando como base as restrições e necessidades dadas pela patrocinadora do projeto, onde uma das principais características é o rápido fechamento da fase de iniciação, o entendimento do contexto e das necessidades são pontos que devem ser finalizados o mais rápido possível para que se elabore o escopo do projeto o quanto antes, então como MENDES(2016) referenciou baseando-se no PMBOK, “neste ciclo, no início do projeto a equipe de projetos se concentra em definir o escopo do projeto e do produto a ser gerado em curto prazo, depois desenvolve um plano de entrega do produto, e então segue as fases necessárias para a execução do plano. As mudanças, neste caso, são rigorosamente gerenciadas e exigem o re-planejamento do escopo e o aceite formal”, características que se encaixam perfeitamente nas necessidades do contexto atual, não apenas pelo tempo, mas também pela gerência de mudanças.</p>

<p align="justify"> &emsp;&emsp; Agora encaixando as ideias do RUP, ele sendo dividido em quatro fases, Iniciação, Elaboração, Construção e Transição, o tempo determinado para o uso desta metodologia se adapta perfeitamente as duas primeiras fases, Iniciação, onde entram as primeiras propostas citadas do ciclo de vida preditivo, e Elaboração, fase de forte documentação, planejamento e entrega de casos de uso apenas para validação do escopo. Outro ponto importante é referenciado por PRESSMAN(2011) “O processo Unificado reconhece a importância da comunicação com o cliente e enfatiza o papel da arquitetura de <i>software</i>”.</p>

### 3.2 Ciclo Adaptativo

<p align="justify"> &emsp;&emsp; Utilizando novamente as referências de MENDES(2016) sobre ciclo adaptativo e PRESSMAN(2011) sobre metodologia ágil, é definido que este ciclo atende corretamente as necessidades da segunda fase de projeto, se adequa ao alto nível de mudanças, envolvimento contínuo das partes interessadas, iterações muito mais rápidas e requisitos de difícil definição. Outras justificativas para esse uso, podem ser baseadas nas definições de manifesto ágil dadas por (BECK et al, 2001), responder a mudanças é mais importantes que seguir um plano; indivíduos e interações é mais importantes que processos e ferramentas; colaboração com o cliente é mais importantes que negociação de contratos; software em funcionamento é mais importantes que documentação abrangente. Um risco alto que deve ser citado é a necessidade de rápida adaptação de um ciclo para o outro.</p>

## 4. Adequação do Modelo Proposto pelo PMBOK

<p align="justify"> &emsp;&emsp; Em grande parte, o modelo proposto pelo PMBOK será seguido em nosso projeto. A iniciação possui uma fase curta pois o grupo foi bem definido no início da matéria, evitando o atraso relacionado à organização e formação de grupos que geralmente ocorre na disciplina.</p>

<p align="justify"> &emsp;&emsp; Nas fases de Execução e Monitoramento e Controle muitos procedimentos acontecem em paralelo devido ao fato de que o tempo é curto para um grande número de atividades. E observa-se que as Reuniões entram em mais de um processo e são de extrema importância para andamento e monitoramento do projeto.</p>

A Tabela abaixo mostra como o PMBOK foi utilizado em nosso projeto:

![image](https://cloud.githubusercontent.com/assets/8144779/24156634/d6a0fce6-0e35-11e7-9897-8ab5decd54a8.png)

Para maior detalhamento: [Adequação do Modelo Proposto pelo PMBOK](https://docs.google.com/spreadsheets/d/1CvgpWKfZfcXwWbr_yKC2GoAc-b-K39OSOHePADqLp9U/edit?usp=sharing).

## 5. Organização do Projeto e Matriz de Responsabilidade

![image](https://cloud.githubusercontent.com/assets/8144779/24156740/2fab5610-0e36-11e7-99ef-21b4fc74896a.png)

Para acesso detalhado da [Matriz de Responsabilidade](https://docs.google.com/spreadsheets/d/1K8e1t2TIM0yB01UtJYzKu9iPy2GAtSUaRRoWyxQjON4/edit?usp=drive_web).

<p align="justify"> &emsp;&emsp; Para maior detalhamento da organização e responsabilidades do projeto: <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Escopo">Plano de Gerenciamento do Escopo</a>, <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Estrutura-Anal%C3%ADtica-do-Projeto-(EAP)">EAP</a>, Dicionário da EAP e Plano de Gerenciamento das Partes Interessadas.</p>

## 6. Linha de Base do Cronograma

<p align="justify"> &emsp;&emsp; Na necessidade de haver um documento que controle as atividades de forma cronológica para que as entregas sejam feitas sem atraso, tomou-se como atividade a elaboração de um <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Cronograma-do-Projeto">Cronograma</a>, onde o mesmo foi avaliado e acompanhado pelos membros da equipe. O documento está em acordo com as fases de projeto das duas metodologias adotadas, tradicional e adaptativa, e organizado de forma que acompanhe e integre os dois times de projeto, MDS e GPP, então esta base se encaixa bem como apoio no controle de atividades e mudanças de todo o projeto.</p>

## 7. Linha de Base de Comunicação

<p align="justify"> &emsp;&emsp; É de suma importância haver alta qualidade nessa gestão, pois esta área é a que mais influencia no bom compreendimento das necessidades das partes envolvidas, para assim, descrever requisitos condizentes com o contexto, na tomada de decisão de atividades críticas e progressos. O detalhamento da gestão se encontra no <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Comunica%C3%A7%C3%A3o">Plano de Gerenciamento da Comunicação</a> com auxílio estratégico da <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Registro-das-comunica%C3%A7%C3%B5es">Matriz de Comunicação</a>.</p>

## 8. Manutenção da Integridade das Linhas de Base

<p align="justify"> &emsp;&emsp; São estipuladas medidas como meio de garantir que as linhas de base do projeto estejam consistentes e alinhadas ao objetivo, sendo bem administradas durante a execução do projeto.</p>

<p align="justify"> &emsp;&emsp; Toda e qualquer mudança de escopo dever-se-á ser validada com o cliente, necessitando, obrigatoriamente, de sua aprovação, para garantir assim que o projeto esteja de acordo com suas expectativas. O custo será administrado através de medições em planilhas contendo o custo de cada atividade realizada e o cálculo do valor agregado daquela atividade. O tempo será medido através de planilhas de horas em que cada membro do grupo é responsável por registrar o tempo de início e tempo de término ao realizar uma atividade relacionada ao projeto.</p>

## 9. Como será medido o Progresso do Projeto

<p align="justify"> &emsp;&emsp; Medir o progresso do projeto é a tarefa que mais influência no controle de produtividade em relação a custo e prazo, por isso, está definido que essa medição se dará através do Gerenciamento do valor agregado e de seus indicadores de prazo e custo (SPI e CPI). 

<p align="justify"> &emsp;&emsp; Ao término da fase de iniciação, ou seja, a finalização do planejamento geral, será feito o acompanhamento semanal entre o planejado, dados salvos da primeira fase, com o realizado. Os cálculos dos indicadores, definições gerais, acompanhamentos de dados e visualização de informações mais detalhadas, estão contidas no <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-dos-Custos">Plano de Gerenciamento dos Custos</a>.</p>

## 10. Plano de Gerenciamento de Configuração

<p align="justify"> &emsp;&emsp; Este plano tem por finalidade apresentar tecnologias e ferramentas que serão utilizadas no projeto, bem como métodos de controle de versão do <i>software</i> e estratégias adotadas para tangenciar a configuração e atualizações do mesmo. Procurando evitar problemas que gerem aumento do custo e atraso nas entregas, a equipe busca aplicar uma boa gerência de configuração.</p>

### 10.1 Organização e responsabilidades

|                           Atividade                           |                                                 Descrição                                                | Responsável                   |
|:-------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------:|-------------------------------|
| Planejar a configuração do projeto e controle de atualizações |                  Definição de políticas e processos para o gerenciamento de configuração                 |         Equipe de GPP         |
|      Configurar ambientes para a gerência de configuração     | Estabelecer ambiente adequado para criação, manutenção e compartilhamento de dados referentes ao projeto |         Equipe de GPP         |
|         Alterar e disponibilizar itens de configuração        |                  Realizar mudanças nos artefatos e permitir o acesso e compartilhamento                  | Equipe de GPP e Equipe de MDS |
|                 Gerenciar <i>baselines</i> e <i>releases</i>                |                 Assegurar que seja disponibilizado para <i>releases</i> um produto de qualidade                 |         Equipe de GPP         |
|           Monitorar e relatar <i>status</i> de configuração          |            Realizar a validação do produto e garantir a visibilidade dos artefatos elaborados.           |         Equipe de GPP         |
|               Gerenciar solicitações de mudança               |  Assegurar a transparência entre a equipe e consistência no que tange às mudanças realizadas no projeto  | Equipe de GPP e Equipe de MDS |

As descrições mais detalhadas serão encontradas no Plano de Gerenciamento de Configuração.

### 10.2 Ferramentas

<p align="justify"> &emsp;&emsp; Como forma de assegurar a execução das atividades acima, serão utilizadas as seguintes ferramentas e tecnologias:</p>

| Ferramenta/Tecnologia | Versão |                                   Descrição                                  |
|:---------------------:|:------:|:----------------------------------------------------------------------------:|
|          Git          |    -   |                   Sistema de controle de versão distribuído                  |
|         GitHub        |    -   | Serviço <i>web hosting</i> compartilhado que usa a ferramenta de versionamento git. |
|          Chef         |  12.19 |                      Sistema de gestão da configuração.                      |
|       Travis CI       |  17.0  |                      Ferramenta de integração contínua.                      |

### 10.3 Identificação da configuração

<p align="justify"> &emsp;&emsp; Por definição, todos os documentos referentes ao projeto devem ser nomeados de forma que seja adequada e identifique claramente seu conteúdo. Já as classes do produto de software devem ser nomeados de acordo com o padrão <i>Android</i>.</p>

### 10.4.  Controle de configuração e mudança

#### 10.4.1  Processamento e aprovação de solicitações de mudança

<p align="justify"> &emsp;&emsp; Será utilizada uma política de <i>branchs</i>, da seguinte forma: Haverão duas <i>branchs</i> principais, uma contendo o <i>software</i> estável que será entregado ao cliente, chamada de <i>master</i>, e também a <i>branch developer</i>, a qual conterá o <i>software</i> já aprovado pela equipe de GPP, mas ainda não entregue ao cliente. Além dessas duas principais <i>branchs</i>, serão utilizadas diversas outras <i>branchs</i> provisórias a fim de desenvolver novas funcionalidades ou resolver <i>issues</i>. Em cada <i>branch</i> provisória apenas um caso de uso ou estória estará sendo desenvolvido, e, quando aprovado, esta será integrada à <i>branch dev</i>.</p>

#### 10.4.2  Comitê de Controle de Mudança (CCB)

<p algin="justify"> &emsp;&emsp; Após a finalização de um caso de uso ou estória, essa será avaliada pela equipe de GPP no que se refere ao atendimento a requisitos funcionais e de qualidade e se os testes de <i>software</i> foram feitos de acordo com o definido.</p>

### 10.5.  Estimativa do Status de configuração

<p align="justify"> &emsp;&emsp; Os artefatos, incluindo código fonte do produto, estarão disponibilizados em repositório aberto no <i>GitHub</i>, pelo [link](https://github.com/fga-gpp-mds/2017.1-Trezentos). Ao se aproximar da <i>release</i>, o código disponível na <i>branch developer</i> será integrado à <i>branch master</i>.</p>

## 11. Gestão da Mudança de Escopo

<p align="justify"> &emsp;&emsp; No gerenciamento de projetos, é de suma importância definir e controlar o escopo do projeto de maneira apropriada. Geralmente, as mudanças no escopo são adequadas ainda durante a fase de iniciação do ciclo de vida do projeto. Quando implementadas após o fechamento de escopo, o impacto no custo e cronograma será relativamente maior, portanto, é importante que as necessidades e requisitos sejam definidos fielmente antes da mudanças de fase.</p>

<p align="justify"> &emsp;&emsp; Em caso de exigência na mudança do escopo, é necessário analisar, tomando como base as ferramentas e técnicas da gerência de riscos, todos os efeitos causados pela mesma no projeto e garantir que o requerente assine e se responsabilize por escrito por essas mudanças. Deste modo, as mudanças deverão ser solicitadas através do formulário presente no <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Escopo">Plano de Gerenciamento do Escopo</a> e entregues aos gerentes do projeto, estes farão sua avaliação e encaminharão para aprovação do patrocinador do projeto. Em casos de mudanças nas funcionalidades propostas, deve-se obter a aprovação do <i>stakeholder</i> também. Deverão ser registradas todas as mudanças, além da sua avaliação e priorização. Todas as solicitações serão armazenadas, mesmo que sejam rejeitadas.</p>

Basicamente, a gestão da mudança de escopo seguirá os seguintes passos:

![untitled diagram](https://cloud.githubusercontent.com/assets/15203823/25074630/4510906a-22d6-11e7-8837-d8bde4f15aef.png)


* Registro das solicitações de mudança;
* Análises necessárias destas solicitações;
* Garantir o fluxo de informações relativo às mudanças;
* Avaliar o impacto das alterações de escopo no projeto em termos de cronograma, custo, qualidade e risco;
* Incorporar rapidamente cada mudança aprovada do escopo.


## 12. Gestão de Riscos e Problemas

<p align="justify"> &emsp;&emsp; No gerenciamento de projetos em geral, está se tornando cada vez mais comum o uso de técnicas e metodologias sistêmicas para obter os melhores resultados possíveis. Todo projeto está suscetível a eventos negativos que, caso venham a acontecer, podem influenciar significamente nos resultados previstos. Deste modo, quando os gestores dão a devida atenção para a gestão dos riscos envolvidos, é possível atenuar esses possíveis problemas e impactos.</p>

<p align="justify"> &emsp;&emsp; Pensando nisso, a equipe de gerência elicitou os riscos mais presentes e perigosos que poderão estar presentes no projeto. Dentre estes riscos, foram considerados desde o nível de maturidade das equipes, tamanho do escopo e até o abandono e/ou descaso de um membro ou até mesmo do <i>stakeholder</i>. </p>

<p align="justify"> &emsp;&emsp; De acordo com o PMBOK, o plano de gerenciamento de riscos considera as entradas, ferramentas e técnicas e as saídas do processo, além de obter acordo e apoio das partes interessadas, o que resulta em uma execução efetiva neste processo.</p>

<p align="justify"> &emsp;&emsp; Visando evitar perdas e falhas no projeto, a equipe de gestão construirá um plano completo para gerência de riscos, baseando-se nas etapas centrais definidas no PMBOK: planejamento, identificação, análise qualitativa e quantitativa, planejamento de respostas, monitoramento e controle de riscos de um projeto. Portanto, as informações serão detalhadas neste documento chamado <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-dos-Riscos">Plano de Gerenciamento dos Riscos</a>.</p>

## 13. Planos de Gerenciamento

Planos auxiliares em acordo com as áreas de conhecimento do PMBOK:

* [Plano de Gerenciamento do Escopo](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Escopo) (escopo)
* [Plano de Gerenciamento do Cronograma](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Cronograma) (tempo)
* <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-das-Aquisi%C3%A7%C3%B5es">Plano de Gerenciamento das Aquisições</a> (aquisições)
* [Plano de Gerenciamento das Comunicações](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Comunica%C3%A7%C3%A3o) (comunicações)
* Plano de Gerenciamento das Partes Interessadas (partes interessadas)
* Plano de Gerenciamento dos Requisitos (escopo)
* <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-dos-Riscos">Plano de Gerenciamento dos Riscos</a> (risco)
* <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Recursos-Humanos">Plano de Gerenciamento dos Recursos Humanos</a> (recursos humanos)
* Plano de Gerenciamento de Configuração de Software (qualidade)
* Plano de Melhoria de Processos (qualidade)
* <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-de-Qualidade">Plano de Gerenciamento da Qualidade</a> (qualidade)
* <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-dos-Custos">Plano de Gerenciamento dos Custos</a> (custo)

Lembrando que este Plano de Gerenciamento de Projeto está na área de integração.

## 14. Referências

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: <i>Project Management Institute</i>, 2013.

* MONTES, Eduardo. Plano de Gerenciamento do Projeto, 2017. Disponível em <https://escritoriodeprojetos.com.br/plano-de-gerenciamento-do-projeto>. Acesso em: 18 de março 2017.

* HERINGER, Cristiano. Entendendo indicadores de Prazo e Custos de Projeto. Disponível em <http://www.linhadecodigo.com.br/artigo/3318/entendendo-indicadores-de-prazo-e-custo-de-projetos.aspx>. Acesso em: 17 de março 2017.

* PRESSMAN, R. S."Engenharia de <i>software</i>: uma abordagem profissional", 7a edição.

* MENDES, Diego. Ciclo de Vida do Projeto, 2016. Disponível em <https://www.linkedin.com/pulse/ciclo-de-vida-do-projeto-gerenciamento-projetos-mendes-rodrigues>. Acesso em: 18 de março 2017.

* PORTILLO, Cesar. Gerenciamento eficaz do escopo do projeto. Livraria Virtual PMI, 2010.