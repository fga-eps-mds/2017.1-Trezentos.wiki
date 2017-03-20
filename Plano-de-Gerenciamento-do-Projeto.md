## Histórico de Revisão 

|    Data    | Versão |           Descrição           |                   Autor                   |
|:----------:|:------:|:-----------------------------:|:-----------------------------------------:|
| 17/03/2017 |   1.0  |      Criação do Documento     |               Elmar Roberto               |
| 18/03/2017 |   1.1  |   Adiciona Tópicos Restantes  |               Elmar Roberto               |
| 18/03/2017 |   1.2  |   Tópicos 1, 2, 3, 6, 8, 14   |               Elmar Roberto               |
| 19/03/2017 |   1.3  | Tópicos 4, 5, 9, 11, 12, e 13 | Cecília Dib, Maria Carolina e Júlio César |

----

## Índice

[1. Introdução](#1-introdução)

[1.1 Finalidade](#11-finalidade)

[1.2 Definições, Acrônimos e Abreviações](#12-definições-acrônimos-e-abreviações)

[1.3 Referências](#13-referências)

[1.4 Visão Geral](#14-visão-geral)

[2. Escopo do projeto](#2-escopo-do-projeto)

[3. Ciclo de Vida do Projeto](#3-ciclo-de-vida-do-projeto)

[3.1 Ciclo Preditivo](#31-ciclo-preditivo)

[3.2 Ciclo Adaptativo](#32-ciclo-adaptativo)

[4. Adequação do Modelo Proposto pelo Pmbok](#4-adequação-do-modelo-proposto-pelo-pmbok)

[5. Organização do Projeto e Matriz de Responsabilidade](#5-organização-do-projeto-e-matriz-de-responsabilidade)

[6. Linha de Base do Cronograma](#6-linha-de-base-do-cronograma)

[7. Cronograma de Execução e Orçamento do Projeto](#7-cronograma-de-execução-e-orçamento-do-projeto)

[8. Gestão da Comunicação](#8-gestão-da-comunicação)

[9. Manutenção da Integridade das Linhas de Base](#9-manutenção-da-integridade-das-linhas-de-base)

[10. Como será medido o Progresso do Projeto](#10-como-será-medido-o-progresso-do-projeto)

[11. Plano de Gerenciamento de Configuração](#11-plano-de-gerenciamento-de-configuração)

[12. Gestão de mudança de Escopo](#12-gestão-de-mudança-de-escopo)

[13. Gestão de Riscos e Problemas](#13-gestão-de-riscos-e-problemas)

[14. Plano de Gerenciamento](#14-plano-de-gerenciamento)

----

## 1. Introdução

### 1.1 Finalidade

<p align="justify">Todo projeto deve ter uma organização prévia para listar atividades, tarefas, objetivos, restrições etc, ou seja, a organização completa do início ao fim, e é exatamente isso que este documento propõe, se transformando então na principal referência de organização para a equipe, nele é descrito em alto nível, em conjunto com os planos auxiliares, como será a execução, o controle, o monitoramento e o encerramentos dos processos e atividades, utilizando principalmente o conhecimento adquirido com o PMBOK.</p>

### 1.2 Definições, Acrônimos e Abreviações

* RUP - Rational Unified Process 
* PMI - Project Management Institute
* SPI - Schedule Performance Index
* CPI - Cost Performance Index
* EAP - Estrutura analítica do projeto

### 1.3 Referências

* |PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

* MONTES, Eduardo. Plano de Gerenciamento do Projeto, 2017. Disponível em <https://escritoriodeprojetos.com.br/plano-de-gerenciamento-do-projeto>. Acesso em: 18 de março 2017.

* HERINGER, Cristiano. Entendendo indicadores de Prazo e Custos de Projeto. Disponível em <http://www.linhadecodigo.com.br/artigo/3318/entendendo-indicadores-de-prazo-e-custo-de-projetos.aspx>. Acesso em: 17 de março 2017.

* PRESSMAN, R. S."Engenharia de software: uma abordagem profissional", 7a edição.

* MENDES, Diego. Ciclo de Vida do Projeto, 2016. Disponível em <https://www.linkedin.com/pulse/ciclo-de-vida-do-projeto-gerenciamento-projetos-mendes-rodrigues>. Acesso em: 18 de março 2017.

### 1.4 Visão Geral

<p align="justify">Este documento apresenta de forma simples e direta as linhas de base para a elaboração e construção do projeto Trezentos, passando o escopo, ciclo de vida escolhida, características de organização e responsabilidades, gestão de cronograma, comunicação, mudanças, progresso e riscos, e principalmente o planejamento geral com os planos auxiliares.</p>

## 2 Escopo do Projeto

<p align="justify"> O acordo do projeto é que se construa uma aplicação mobile, usando do RUP, XP, Scrum e Kanban, para o apoio à utilização da metodologia Trezentos. O aplicativo será desenvolvido de forma nativa para o sistema Android facilitando o acesso para interessados na ideia, o Java é a linguagem padrão para desenvolvimento e o acesso e gerenciamento ao banco será feito com base na linguagem SQL.</p>

<p align="justify">Todas as definições mais aprofundadas de gestão e acordos técnicos referentes ao escopo do projeto estão definidos do Plano de Gerenciamento de Projeto. As definições de tarefas estão listadas na Estrutura Analítica do Projeto (EAP) onde as informações completas e explicativas estão incorporadas no Dicionário da EAP. </p>

## 3. Ciclo de Vida do Projeto

<p align="justify">A definição do ciclo de vida de um projeto é a parte crucial para que se tenha a configuração total da organização, pois tudo depende de como as atividades são distribuídas, entendidas e adaptadas. No caso deste contexto, por questões didáticas, já se é definido a mescla dos ciclos de vida preditivo e adaptativo, onde o primeiro será usado na primeira metade do tempo de trabalho e a segunda no resto. Mesmo havendo esta predefinição de uso, cada um possui seu embasamento literário teórico que traz características fundamentais de apoio suficientemente adaptáveis ao tipo de projeto. Nos tópicos abaixo são justificadas as afirmações.</p>

### 3.1 Ciclo Preditivo

<p align="justify">Tomando como base as restrições e necessidades dadas pela patrocinadora do projeto, onde uma das principais características é o rápido fechamento da fase de iniciação, o entendimento do contexto e das necessidades são pontos que devem ser finalizados o mais rápido possível para que se elabore o escopo do projeto o quanto antes, então como MENDES(2016) referenciou baseando-se no PMBOK, “neste ciclo, no início do projeto a equipe de projetos se concentra em definir o escopo do projeto e do produto a ser gerado em curto prazo, depois desenvolve um plano de entrega do produto, e então segue as fases necessárias para a execução do plano. As mudanças, neste caso, são rigorosamente gerenciadas e exigem o re-planejamento do escopo e o aceite formal”, características que se encaixam perfeitamente nas necessidades do contexto atual, não apenas pelo tempo, mas também pela gerência de mudanças.</p>

<p align="justify">Agora encaixando as ideias do RUP, ele sendo dividido em quatro fases, Iniciação, Elaboração, Construção e Transição, o tempo determinado para o uso desta metodologia se adapta perfeitamente as duas primeiras fases, Iniciação, onde entra as primeiras propostas citadas do ciclo de vida preditivo, e Elaboração, fase de forte documentação, planejamento e entrega de casos de uso apenas para validação do escopo. Outro ponto importante é referenciado por PRESSMAN(2011) “O processo Unificado reconhece a importância da comunicação com o cliente e enfatiza o papel da arquitetura de software”.</p>

### 3.2 Ciclo Adaptativo

<p align="justify">Utilizando novamente as referências de MENDES(2016) sobre ciclo adaptativo e PRESSMAN(2011) sobre metodologia ágil, é definido que este ciclo atende corretamente as necessidades da segunda fase de projeto, se adequa ao alto nível de mudanças, envolvimento contínuo das partes interessadas, iterações muito mais rápidas e requisitos de difícil definição. Outras justificativas para esse uso, podem ser baseadas nas definições de manifesto ágil dadas por (BECK et al, 2001), responder a mudanças é mais importantes que seguir um plano; indivíduos e interações é mais importantes que processos e ferramentas; colaboração com o cliente é mais importantes que negociação de contratos; software em funcionamento é mais importantes que documentação abrangente. Um risco alto que deve ser citado é a necessidades de rápida adaptação de um ciclo para o outro.</p>

## 4. Adequação do Modelo Proposto pelo PMBOK

## 5. Organização do Projeto e Matriz de Responsabilidade

## 6. Linha de Base do Cronograma

<p align="justify">Na necessidade de haver um documento que controle as atividades de forma cronológica para que as entregas sejam feitas sem atraso, tomou-se como atividade a elaboração de um Cronograma, onde o mesmo foi avaliado e acompanhado pelos membros da equipe. O documento está em acordo com as fases de projeto das duas metodologias adotadas, tradicional e adaptativa, e organizado de forma que acompanhe e integre os dois times de projeto, MDS e GPP, então esta base se encaixa bem como apoio no controle de atividades e mudanças de todo o projeto.</p>

## 7. Cronograma de Execução e Orçamento do Projeto

## 8. Gestão da Comunicação

<p align="justify">É de suma importância haver alta qualidade nessa gestão, pois esta área é a que mais influencia no bom compreendimento das necessidades das partes envolvidas, para assim, descrever requisitos condizentes com o contexto, no tomada de decisão de atividades críticas e progressos. O detalhamento da gestão se encontra no Plano de Gerenciamento das Comunicações  com auxílio estratégico da Matriz de Comunicação.</p>

## 9. Manutenção da Integridade das Linhas de Base

## 10. Como será medido o Progresso do Projeto

## 11. Plano de Gerenciamento de Configuração

<p align="justify">Este plano tem por finalidade apresentar tecnologias e ferramentas que serão utilizadas no projeto, bem como métodos de controle de versão do software e estratégias adotadas para tangenciar a configuração e mudança do mesmo. Procurando evitar problemas que gerem aumento do custo e atraso nas entregas, a equipe busca aplicar uma gerência de configuração adequada.</p>

### 11.1 Organização e responsabilidades

### 11.2 Ferramentas

<p align="justify">Como forma de assegurar a execução das atividades acima, serão utilizadas as seguintes ferramentas e tecnologias:</p>

### 11.3 Identificação da configuração

### 11.4.  Controle de configuração e mudança

#### 11.4.1  Processamento e aprovação de solicitações de mudança

<p align="justify">Será utilizada uma política de branchs, da seguinte forma: Haverão duas branchs principais, uma contendo o software estável que será entregado ao cliente, chamada de master, e também a branch developer, a qual conterá o software já aprovado pela equipe de GPP, mas ainda não entregue ao cliente. Além dessas duas principais branchs, serão utilizadas diversas outras branchs provisórias a fim de desenvolver novas funcionalidades ou resolver issues. Em cada branch provisória apenas um caso de uso ou estória estará sendo desenvolvido, e, quando aprovado, esta será integrada à branch developer.</p>

#### 11.4.2  Comitê de Controle de Mudança (CCB)

<p algin="justify">Após a finalização de um caso de uso ou estória, essa será avaliada pela equipe de GPP no que se refere ao atendimento a requisitos funcionais e de qualidade e se os testes de software foram feitos de acordo com o definido.</p>

### 11.5.  Estimativa do Status de configuração

<p align="justify">Os artefatos, incluindo código fonte do produto, estarão disponibilizados em repositório aberto no GitHub, pelo [link](https://github.com/fga-gpp-mds/2017.1-Trezentos). Ao se aproximar da release, o código disponível na branch developer será integrado à branch master.</p>

## 12. Gestão da Mudança de Escopo

## 13. Gestão de Riscos e Problemas

<p align="justify">De acordo com o PMBOK, planejar o gerenciamento dos riscos é o processo de definição de como conduzir as atividades de gerenciamento dos riscos de um projeto. Este plano considera as entradas, ferramentas e técnicas e as saídas do processo, além de obter acordo e apoio das partes interessadas, o que resulta em uma execução efetiva no processo de gerenciamento de riscos.</p>

## 14. Planos de Gerenciamento

Planos auxiliares em acordo com as áreas de conhecimento do PMBOK:

* Plano de Gerenciamento da Qualidade (qualidade)
* Plano de Gerenciamento das Aquisições (aquisições)
* Plano de Gerenciamento das Comunicações (comunicações)
* Plano de Gerenciamento das partes interessadas (partes interessadas)
* Plano de Gerenciamento do Cronograma (tempo)
* Plano de Gerenciamento do Escopo (escopo)
* Plano de Gerenciamento dos Custos (custo)
* Plano de Gerenciamento dos Recursos Humanos (recursos humanos)
* Plano de Gerenciamento dos Requisitos (escopo)
* Plano de Gerenciamento dos Riscos (risco)
* Plano de Gerenciamento de Configuração de Software (qualidade)
* Plano de Melhoria de Processos (qualidade)

Lembrando que este Plano de Gerenciamento de Projeto está na área de integração.