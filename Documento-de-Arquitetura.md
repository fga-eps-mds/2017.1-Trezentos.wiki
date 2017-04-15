# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 22/03/2017 | 1.0 | Criação do documento e elaboração dos tópicos 1, 2 e 4 | Guilherme Lacerda, Weyler Almeida, Ícaro Pereira e Arthur Diniz |
| 22/03/2017 | 1.1 | Finalização do tópico 4.1 e inclusão do Diagrama de Casos de Uso | Guilherme Augusto, Weyler Almeida |
| 24/03/2017 | 1.2 | Finalização de tópicos incompletos e correção ortográfica e gramatical | Guilherme Lacerda, Bruna Pinos |
| 25/03/2017 | 1.3 | Inclusão do Diagrama arquitetural respectivo ao tópico 2 | Weyler Almeida |
| 31/03/2017 | 1.4 | Inclusão do Diagrama de pacotes respectivo ao tópico 5 | Weyler Almeida |
| 31/03/2017 | 1.5 | Inclusão da descrição do Diagrama de pacotes do tópico 5 | Weyler Almeida |
| 01/04/2017 | 1.6 | Finalização do tópico 1.5 | Bruna Pinos, Weyler Almeida, Guilherme Augusto |
| 04/04/2017 | 1.7 | Alterando o Diagrama de Arquitetura e modificando o tópico 3 | Guilherme Guimarães Lacerda |
| 05/04/2017 | 1.8 | Revisão Textual | Bruna Pinos |
| 09/04/2017 | 1.9 | Revisão do documento | Ana Carolina Carvalho |
| 15/04/2017 | 2.0 | Atualização do diagrama de caso de uso | Guilherme Lacerda e Weyler Almeida  | 

# Sumário

[1. Introdução](#1-introdução)

 >[1.1 Finalidade](#11-finalidade)

 >[1.2 Escopo](#12-escopo)

 >[1.3 Visão Geral](#13-visão-geral)

 >[1.4 Definições, Acrônimos e Abreviações](#14-definições,-acrônimos-e-abreviações)

 >[1.5 Referências](#15-referências)

[2. Representação de Arquitetura](#2-representação-de-arquitetura)

[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)

[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)

 >[4.1 Atores](#41-atores)

 >[4.2 Diagrama de Casos de Uso](#42-diagrama-de-casos-de-uso)

 >[4.3 Descrição de Casos de Uso](#43-descrição-de-casos-de-uso)

[5. Visão Lógica](#5-visão-lógica)

 >[5.1 Visão Geral](#51-visão-geral)

 >[5.2 Pacotes de <i>Design</i> Significativos do Ponto de Vista de Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-de-arquitetura)


***

# 1. Introdução

<p align="justify"> &emsp;&emsp;O objetivo deste documento é especificar a arquitetura de <i>software</i> utilizada no desenvolvimento do aplicativo dos Trezentos, implicando em um melhor entendimento dos requisitos e da estrutura por parte dos desenvolvedores.</p>

## 1.1 Finalidade

<p align="justify"> &emsp;&emsp;Este documento apresenta uma visão abrangente da arquitetura do sistema e ilustrar os diversos aspectos deste. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.</p>

## 1.2 Escopo

<p align="justify"> &emsp;&emsp;O aplicativo dos Trezentos é um <i>software</i> projetado para automatização e digitalização da metodologia dos Trezentos, idealizada pelo professor Ricardo Fragelli. A arquitetura utilizada no projeto será especificada neste documento, o qual auxiliará nas decisões e maximizará a objetividade do desenvolvimento.</p>

## 1.3 Visão Geral

<p align="justify"> &emsp;&emsp;O documento trará, em seu escopo, uma abordagem mais detalhada sobre os requisitos e a arquitetura utilizados e declarados no <i>software</i>. Ele esclarece dúvidas e facilita o desenvolvimento.</p>

Segue a estrutura do documento:

 * Introdução; 
 * Representação da Arquitetura;
 * Metas e Restrições de Arquitetura;
 * Visão de Casos de Uso;
 * Visão lógica;

## 1.4 Definições, Acrônimos e Abreviações

 * MVC : Arquitetura <i>Model-View-Controller</i>;
 * DAO : <i>Data Access Object</i>;
 * UC : <i>Use Case</i>;
 * API : <i>Application Programming Interface</i>.


## 1.5 Referências

> MELO, Thalisson; ALVES, Álax; MARTINS, Lucas; RICHARD, Matheus; BERNARDO, Matheus de Sousa; Joranhezon. <b>Owla:</b> Documento de Arquitetura. Disponível em: <https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Documento-de-Arquitetura>. Acesso em: 31 mar. 2017.

> André; Gabriel; Guilherme; ALMEIDA; Weyler. <b>Cidade Democrática:</b> Documento de Arquitetura. Disponível em: <https://github.com/fga-gpp-mds/2016.2-CidadeDemocratica/wiki/Documento-de-Arquitetura>. Acesso em: 31 mar. 2017.

> Universidade Federal do Paraná, FUNPAR. <b>RUP - Especificação de Casos de Uso:</b> Template base para construção do documento de arquitetura. Disponível em: <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm>. Acesso em: 26 mar. 2017.
 
# 2. Representação de Arquitetura

O padrão arquitetural é o MVC <i>(Model-View-Controller)</i>. Será utilizado, também, uma camada <i>DAO</i>.

 * <i>Model</i> é a camada responsável pela manipulação e por definir a estrutura dos dados que serão utilizados pelo sistema. Ela faz a leitura e escrita de dados, além de realizar as validações.
 * <i>View</i> é a camada de interação com o usuário. Incumbida tanto de mostrar ao usuário as informações desejadas, quanto pegar os <i>inputs</i> (entradas) fornecidos pelo mesmo.
 * <i>Controller</i> é a camada encarregada de tratar as entradas fornecidas pelo usuário em ações previamente estabelecidas pelo sistema. Ela também terá a principal ação no gerenciamento das <i>models</i>, sendo a precursora ao fazer as comunicações da <i>model</i> com a <i>DAO</i>.
 * <i>DAO</i> (<i>Data Access Object</i>)  é um padrão de projeto onde um objeto provê de uma interface que abstrai e encapsula os mecanismos de acesso a dados escondendo os detalhes de sua origem dos dados.

![untitled diagram](https://cloud.githubusercontent.com/assets/26297247/24684355/ba82a1f8-197b-11e7-8b85-564ba019cdf5.jpg)

# 3. Metas e Restrições de Arquitetura

As restrições de arquitetura do projeto são:

 * Utilizar  a arquitetura <i>MVC</i> para promover uma boa organização na parte da construção do código, adaptando para uma melhor manutenibilidade durante e após o desenvolvimento.
 * Utilização de um Banco de Dados <i>NoSQL</i>, <i>MONGODB</i>.
 * Conexão com a internet necessária.

As metas do projeto são:

 * Disponibilizar uma interface que seja intuitiva, minimalista e ágil.
 * Automatizar a metodologia dos Trezentos e gerar grupos automaticamente, sua visualização e o gerenciamento das notas e salas.
 * Disponibilizar o sistema 24 horas por dia, durante 7 dias na semana. 


# 4. Visão de Casos de Uso

## 4.1 Atores

 * Usuário: Todo os tipos de usuários dispõem da capacidade de se cadastrar, logar, alterar seus dados, recuperar sua senha, visualizar informações das salas e  sobre o método Trezentos.
 * Professor: O usuário professor é o proprietário da sala. Pode alterar informações da sala, adicionar alunos, definir grupos de estudo e alterar notas.
 * Monitor: Possui as propriedades do usuário professor, porém é incapaz de gerenciar a sala. 
 * Aluno: O aluno é aquele que integra a sala, tendo a capacidade apenas de visualizar os alunos de seu grupo e suas respectivas notas.
 * Sistema:  O sistema é o responsável pelo funcionamento do aplicativo em geral, incluindo o procedimento de registro dos cadastros no banco de dados, a criação de salas quando solicitado pelo usuário, o gerenciamento dos grupos de acordo com as informações fornecidas pelo professor e a atualização a partir das notas anexadas pelo professor e/ou pelos monitores.


## 4.2 Diagrama de Casos de Uso

![diagrama de casos de uso](https://cloud.githubusercontent.com/assets/26297247/25066014/bca4e1c6-21f0-11e7-8b3d-4075dc0b2fa1.png)

## 4.3 Descrição de Casos de Uso

 * UC01: Cadastrar usuário - Gerência dos dados de cadastro do usuário, como <i>username</i> (nome de usuário), senha e <i>email</i>. 
 * UC02: Gerenciar <i>login</i> - Permite ao usuário a realização <i>login>/i> e <i>logout</i>, ou seja, entrar e sair do sistema.
 * UC03: Visualizar dados da sala - Visualização dos dados da sala, como alunos cadastrados, notas e distribuição de grupos.
 * UC04: Gerenciar salas - Este caso de uso permite que o usuário Professor crie e edite as opções para a criação de sala, nota de corte, organização de grupos e pontos de acréscimo para ajudantes.  
 * UC05: Atualização de notas dos ajudados - Os usuários Monitor ou Professor atualiza as notas dos alunos ajudados nas tabelas.
 * UC06: Afiliação de alunos na turma - Compete ao usuário Professor ou Monitor afiliar os alunos que solicitarem participação na sala criada.
 * UC07: Definir grupos de estudo - Autoriza o Professor a modificação ou aceitação da organização dos grupos de estudo previamente sugeridos pelo sistema.
 * UC08: <i>Feedback</i> - Cabe ao usuário atribuir um <i>feedback</i> sobre o desempenho dos integrantes do grupo. Caso a falta de cadastro no sistema por parte de um aluno, o usuário Professor também possui a capacidade de realização deste caso de uso
 * UC09: Visualizar sobre o Trezentos - Este caso de uso permite que o usuário visualize informações sobre a metodologia, como vídeos e artigos publicados. 
 * UC10: Atualização dos ajudantes - O sistema realiza este caso de uso com base no <i>feedback</i> apresentado pelos alunos, alterando as notas dos alunos ajudantes. 


# 5 Visão Lógica

## 5.1 Diagrama de Pacotes

![diagrama de pacotes](https://cloud.githubusercontent.com/assets/26308278/24575617/81346186-1681-11e7-8e9e-22b94584f9d9.jpg)

<p align="justify"> &emsp;&emsp;O modelo <i>MVC</i> pode ser claramente visualizado no pacote <i>java/fga/mds/gpp/trezentos</i>, no qual percebe-se os pacotes <i>Model, View, Controller e DAO</i>. Para melhor esclarecimento, será explicitado os pacotes representados no diagrama de pacotes:</p>

* O pacote <i>Model</i> apresentará as classes que servirão como modelo para as entidades da aplicação e suas respectivas regras de negócio.

* No pacote <i>View</i>, serão apresentadas as classes responsáveis por abranger em códigos os elementos visuais.

* No <i>Controller</i>, temos as classes que definem as regras de negócio do aplicativo, além de fazer uma ligação entre a <i>Model</i> e a <i>View</i>.

* Contém na <i>DAO</i> as classes responsáveis por fazer a ligação entre a aplicação e o banco de dados/<i>API</i>. Realizando funções como <i>requester</i> (sincronização de dados) e <i>persister</i> (persistência de dados).

* No pacote res temos os recursos de visualização utilizados pela aplicação.

* O pacote <i>androidTest</i> apresenta as classes para o teste instrumental.

* Já o pacote <i>test</i> apresenta as classes para o teste unitário.

## 5.2 Pacotes de <i>Design</i> Significativos do Ponto de Vista de Arquitetura




