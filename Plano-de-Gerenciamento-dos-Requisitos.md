# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 24/03/2017 |  1.0   |  Estrutura de Tópicos   |  Elmar Roberto  |
| 25/03/2017 |  1.1   |  Tópicos 1 e 2   |  Elmar Roberto  |
| 25/03/2017 |  1.2   |  Tópico 2.3   |  Elmar Roberto  |
| 26/03/2017 |  1.3   |  Finalizando tópico 2   |  Elmar Roberto  |

# Índice

[1. Introdução](#1-introdução)

[2. Processo de coleta e de documentação dos requisitos](#2-processo-de-coleta-e-de-documentação-dos-requisitos)

>[2.1 Elicitação de Requisitos](#21-elicitação-de-requisitos)

>[2.2 Análise e Negociação de Requisitos](#22-análise-e-negociação-de-requisitos)

>[2.3 Documentação dos Requisitos](#23-documentação-dos-requisitos)

>[2.4 Validação de Requisitos](#24-validação-de-requisitos)

[3. Referências bibliográficas](3-referências-bibliográficas)

# 1. Introdução

<p align="justify">&emsp;&emsp;A engenharia de requisitos sendo a primeira fase para desenvolver um produto e que, define de forma significativa as características gerais de projeto, com isso, é de substancial importância haver um planejamento sólido e conciso para essa área. Para atender essa questão, o plano desenvolvido tem como objetivo descrever os requisitos, suas formas de análise, gerenciamento e documentação.</p>

# 2. Processo de coleta e de documentação dos requisitos

<p align="justify">&emsp;&emsp;Será utilizado as etapas da engenharia de requisitos para gerenciar os requisitos do projeto Trezentos de forma eficaz a evitar agravamento de futuros riscos, o processo é definido na imagem abaixo:</p>

![engreq](https://cloud.githubusercontent.com/assets/18271197/24838242/c8353386-1d1a-11e7-9e03-e895e376b458.png)

## 2.1 Elicitação de Requisitos

<p align="justify">&emsp;&emsp;A elicitação de requisitos tem por finalidade identificar e entender as necessidades do usuário a ponto de endereçá-las posteriormente como os requisitos funcionais e não-funcionais da solução proposta. Logo abaixo estão listadas e detalhadas as técnicas escolhidas para este projeto.</p>

* **Entrevista Aberta**

<p align="justify">&emsp;&emsp;Vários membros da equipe já tiveram contatos passados pessoais com o cliente, com isso, foi possível debater e perceber que ele possui personalidade aberta e muitas vezes informal, facilitando a comunicação direta na "linguagem" de alunos, e que mesmo sem a disponibilidade de encontros físicos, é possível desenvolver atividades remotamente de forma dinâmica, então foi escolhida a técnica de entrevista aberta por possuir as seguintes carcterísticas, segundo (LEFFINGWELL; WIDRIG, 2000): <u>É uma técnica simples e direta</u> e <u>Perguntas livres de contexto</u>, onde se encaixa exatamente no contexto requerido.</p>

* **<i>Brainstorming</i>**

<p align="justify">&emsp;&emsp;A técnica de <i>brainstorming</i> abrange com técnicas de interação, a boa relação entre membro de equipe, por conta das carcterísticas imposta deste estilo de reunião, mais informal e interativa, que define uma "alta produção de ideias". Esta técnica se encaixa perfeitamente no contexto das reuniões de equipe, onde os membros devem sempre expôr ideias e soluções, muitas vezes "jogadas" de forma desorganizada para molda-la ao longo da reunião.</p>

<p align="justify">&emsp;&emsp;Com a utilização das técnicas citadas, será seguida a ordem de levantamento de informações: entender o problema do cliente,  avaliar as necessidades, derivar as características e então, definir os requisitos.

## 2.2 Análise e Negociação de Requisitos

<p align="justify">&emsp;&emsp;Tendo todos os requisitos levantados, esta é a fase que serve para analisar a consistência de toda essa informação, se o requisito realmente é necessário, se não há ambíguidade, se não há conflitos etc. Para iniciar a análise, deve-se começar reavaliando desde o primeiro ponto da elicitação, confirmar novamente os problemas, utilizando a documentação disponibilizada pelo próprio cliente e realizando nova reunião, até derivar novamente as características para confirmar se manteram o mesmo escopo a partir das necessidades. A inicialização da construção da matriz de rastreabilidade será uma ótima ferramentas para facilitar esse processo. Nesta fase também haverá a negociação de escopo, pois a quantidade de necessidades a serem atendidas depende do grau de produtividade da equipe e do tempo disponibilizado, então é esperado compreensão mútua por parte dos interessados.</p>

## 2.3 Documentação dos Requisitos

<p align="justify">&emsp;&emsp;Dentro desta etapa é construído o <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Documento-de-Vis%C3%A3o">documento de visão</a> com os requisitos de qualidade, a matriz de rastreabilidade com os requisitos funcionais e a <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Especifica%C3%A7%C3%A3o-Suplementar">especificação suplementar</a> descrevendo as especificações do sistema, ou seja, os requisitos não funcionais. Logo abaixo se encontra a matriz de rastreabildade que guiou o grupo na definição dos casos de uso.</p>

* P = Problema
* N = Necessidade
* C = Característica
* R = Requisito
* UC = _User Case_ ou Caso de Uso

![matriz de rastreabilidade](https://cloud.githubusercontent.com/assets/18271197/25071316/3c04b9ca-228a-11e7-85fb-2ea4d7b0eee8.png)

[Para visão mais detalhada.](https://cloud.githubusercontent.com/assets/18271197/25071316/3c04b9ca-228a-11e7-85fb-2ea4d7b0eee8.png)

### 2.3.1 Descrição da Matriz

<p align="justify">&emsp;&emsp;Logo embaixo se encontram as tabelas descritivas referentes a matriz de rastreabilidade:</p>

|      ID     |                                          Problema                                         |                                                                                                                           Descrição                                                                                                                           |
|:-----------:|:-----------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|      P1     | Trabalho manual excessivo na aplicação do método Trezentos                                | É necessário um trabalho manual bastante volumoso com planilhas e listas para organizar os alunos na aplicação da metodologia.                                                                                                                                |
|      P2     | Alta quantidade de tempo para aprender a usar a metodologia para então, aplica-la em sala | Professores que queiram usar a metodologia precisam pesquisar artigos referentes ao assunto, para então interpretá-los e adaptar a ideia ao contexto que se será inserido.                                                                                    |
|     N1.1    | Automatização da metodologia                                                              | Por enquanto não existe forma automatizada que facilite o uso e adaptação da metodologia a qualquer meio acadêmico.                                                                                                                                           |
|     N2.1    | Disseminação da Metodologia                                                               | A distribuição da ideia é realizada por meio de palestras feitas pelo cliente e por artigos publicados fazendo que se restrinja o acesso a pessoas que não tenham contato frequente com a leitura de artigos ou que nunca tenham assistido a alguma palestra. |
|    C1.1.1   | Possibilitar geração de salas virtuais                                                    | Uma forma de ajudar o professor a organizar uma sala, seria ter em mãos um representação virtual daquela sala que facilite a visualização do todo de forma mais rápida e simples.                                                                             |
|    C1.1.2   | Atualização automática de notas                                                           | O ponto chave da metodologia é a melhora da nota dos alunos, então é requerível que se tenha atualizações automática de tais.                                                                                                                                 |
|    C1.1.3   | Geração automática de grupos de alunos                                                    | Um aspecto que demanda tempo do professor para aplicação da metodologia é organizar os alunos m grupos, e isso fica mais árduo se a turma for muito grande, então é importante haver essa organização de forma automática.                                    |
|    C1.1.4   | Identificar usuário                                                                       | Controlar ações do usuários por meio do fornecimento de seus dados.                                                                                                                                                                                           |
|    C2.1.1   | Facilitar contato com a metodologia                                                       | Fornecer ao usuários fonte de fácil acesso que contenham informações sobre a metodologia.                                                                                                                                                                     |
|   R1.1.1.1  | Acesso a informações                                                                      | Acessar informações gerais sobre as salas que estão sendo aplicadas a metodologia                                                                                                                                                                             |
|   R1.1.1.2  | Automatização das configurações                                                           | Facilitar configurações das salas virtuais                                                                                                                                                                                                                    |
|   R1.1.2.1  | Avaliação da ajuda do ajudante                                                            | Todo ajudante deve ser submetido a uma avaliação sobre seu grau de ajuda sobre o aluno ajudado, para assim permitir o calculo de sua nova nota.                                                                                                               |
|   R1.1.2.2  | Definir acréscimos as notas                                                               | A partir das avaliações de ajuda e do empenho dos ajudados, é determinado um cálculo para, talvez, acrescentar a nota.                                                                                                                                        |
|   R1.1.3.1  | Organizar alunos em grupos                                                                | O sistema deverá gerar a divisão automática dos grupos de estudo.                                                                                                                                                                                             |
|   R1.1.4.1  | Autenticar usuário                                                                        | Deve ser possível ao usuário criar um login para facilitar suas configurações de acesso ao sistema.                                                                                                                                                           |
|   R2.1.1.1  | Disponibilizar material                                                                   | É requerível que com a construção do sistema seja mais fácil o acesso a informações sobre a metodologia.                                                                                                                                                      |
| UC1.1.1.1.1 | Visualizar dados da sala                                                                  | [Visualizar dados da sala](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC03---Visualizar-dados-da-sala)                                                                                                                                                                                                                                  |
| UC1.1.1.2.1 | Gerenciar salas                                                                           | [Gerenciar salas](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC04---Gerenciar-salas)                                                                                                                                                                                                                                           |
| UC1.1.1.2.2 | Afiliação de alunos nas salas                                                             | [Afiliação de alunos na sala](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC06---Afilia%C3%A7%C3%A3o-de-alunos-na-sala)                                                                                                                                                                                                                               |
| UC1.1.2.1.1 | Avaliar ajuda                                                                             | [Avaliar a ajuda](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC08-Avaliar-a-ajuda)                                                                                                                                                                                                                                           |
| UC1.1.2.2.1 | Atualização de nota dos ajudados                                                          | [Atualização de notas dos ajudados](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC05---Atualiza%C3%A7%C3%A3o-de-notas-dos-ajudados)                                                                                                                                                                                                                         |
| UC1.1.2.2.2 | Atualização da nota dos ajudantes                                                         | [Atualização da nota dos ajudantes](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC10-Atualiza%C3%A7%C3%A3o-da-nota-dos-ajudantes)                                                                                                                                                                                                                         |
| UC1.1.3.1.1 | Definir grupos de estudo                                                                  | [Definir grupos de estudo](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC07-Definir-grupos-de-estudo)                                                                                                                                                                                                                                  |
| UC1.1.4.1.1 | Cadastrar usuário                                                                         | [Cadastrar Usuário](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC01---Cadastrar-usu%C3%A1rio)                                                                                                                                                                                                                                         |
| UC1.1.4.1.2 | Gerenciar login                                                                           | [Gerenciar login](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC02---Gerenciar-Login)                                                                                                                                                                                                                                           |
| UC2.1.1.1.1 | Visualizar informações da metodologia Trezentos                                           | [Visualizar informações da metodologia Trezentos](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC09-Visualizar-informa%C3%A7%C3%B5es-da-metodologia-Trezentos)                                                                  
## 2.4 Validação de Requisitos

<p align="justify">&emsp;&emsp;A validação dos requisitos devem ser realizadas junto ao patrocinador e ao cliente. A priorização para desenvolvimento será realizada pela equipe. Tomando como base a matriz, é visível a equipe que o mais importante primeiro à construção de um aplicativo desse escopo, é iniciar pela tela principal com a Gerência de Login e o Cadastramento de Usuário que possibilitaram a abertura as outras funcionalidades do sistema. Feito isso, a decição é de construir as disponibilidade das configurações referentes as salas virtuais e a visualização sobre a metodologia, pois é um caso de uso mais simples e que já permiti ao usuário o entendimento sobre o contexto.</p>

Sequência de Priorização

* Iteração 3 - [Gerenciar login](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC02---Gerenciar-Login) e [Cadastrar Usuário](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC01---Cadastrar-usu%C3%A1rio).
* Iteração 4 - [Gerenciar salas](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC04---Gerenciar-salas) e [Visualizar informações da metodologia Trezentos](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC09-Visualizar-informa%C3%A7%C3%B5es-da-metodologia-Trezentos).
* Iteração 5 - Continuação do [Gerenciar salas](https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/UC04---Gerenciar-salas).

## 3. Referências bibliográficas

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013

* GitHub, Missão Nascente - Disponível em: <https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Plano-de-Gerenciamento-dos-Requisitos>. Acessado em: 25 de abril de 2017.

