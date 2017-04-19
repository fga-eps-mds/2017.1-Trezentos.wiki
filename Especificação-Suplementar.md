# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 22/03/2017 |   1.0  | Criação e elaboração do documento de especificação suplementar                        | Ana Carolina Carvalho e Bruna Pinos|
| 05/04/2017 |   1.0  | Alteração no formato textual e inclusão de informações no tópico 1.3                                   | Bruna Pinos e Guilherme Lacerda |
| 09/04/2017 |   1.0  | Revisão do documento | Ana Carolina Carvalho |
| 19/04/2017 |   1.0  | Revisão do tópico 8.3 | Ana Carolina Carvalho |
***

# Sumário

[1. Introdução](#1-introdução)

 >[1.1 Finalidade](#11-finalidade)
 
 >[1.2 Escopo](#12-escopo) 
 
 >[1.3 Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
 
 >[1.4 Referências](#14-referências)
 
 >[1.5 Visão Geral](#15-visão-geral)
 
[2. Funcionalidade](#funcionalidade)

 >[2.1 Cadastrar usuário](#21-cadastrar-usuário)

 >[2.2 Realizar login](#22-realizar-login)

 >[2.3 Gerenciar salas](#23-gerenciar-salas)

 >[2.4 Afiliação de alunos da turma](#24-afiliação-de-alunos-da-turma)

 >[2.5 Definir grupos de estudo](#25-definir-grupos-de-estudo)

 >[2.6 Definir valores de acréscimo](#26-definir-valores-de-acréscimo)

 >[2.7 Atualização de notas dos ajudados](#27-atualização-de-notas-dos-ajudados)

 >[2.8 <i>Feedback</i>](#28-feedback)

 >[2.9 Atualização dos ajudantes](#29-atualização-dos-ajudantes)

 >[2.10 Mostrar resultado da turma](#210-mostrar-resultado-da-turma)

 >[2.11 Disponibilizar material](#211-disponibilizar-material)

[3. Usabilidade](#3-usabilidade)

[4. Confiabilidade](#4-confiabilidade)

[5. Suportabilidade](#5-suportabilidade)

[6. Restrições de Design](#6-restrições-de-design)

[7. Requisitos de Sistema de Ajuda e de Documentação de Usuário on-line](#7-requisitos-de-sistema-de-ajuda-e-de-documentação-de-usuário-on-line)

[8 Interfaces](#8-interfaces)

 >[8.1 Interfaces de usuário](#81-interfaces-de-usuário)

 >[8.2 Interfaces de <i>Hardware</i>](#82-interfaces-de-hardware)

 >[8.3 Interfaces de <i>Software</i>](#83-interfaces-de-software)

 >[8.4 Interfaces de Comunicação](#84-interfaces-de-comunicação)

***

# 1. Introdução

<p align="justify"> &emsp;&emsp;A especificação suplementar apresenta os requisitos do sistema que não foram previamente apresentados no caso de uso. </p>

## 1.1 Finalidade

<p align="justify"> &emsp;&emsp;A finalidade do documento de especificação suplementar é, principalmente, listar os requisitos não-funcionais que não foram expostos de forma clara nos documentos de visão, arquitetura e na especificação de caso de uso.</p>

## 1.2 Escopo

<p align="justify"> &emsp;&emsp;As especificações apresentadas neste documento referem-se ao projeto Trezentos. O aplicativo visa automatizar a metodologia criada e desenvolvida pelo professor Ricardo Fragelli da Universidade de Brasília (UnB) - Campus Gama (FGA). Por isso, o objetivo é melhorar a interação entre os alunos e facilitar a organização para o professor.</p>

## 1.3 Definições, Acrônimos e Abreviações

 * UnB - Universidade de Brasília;
 * MDS - Métodos de Desenvolvimento de <i>Software</i>;
 * GPP - Gestão de Portfólios e Projetos;
 * API - <i>Application Programming Interface</i>; 
 * DAO - <i>Data Access Object</i>: padrão de persistência de dados; 
 * MongoDB - Banco de dados baseado em <i>NoSQL</i>.

## 1.4 Referências

> FUNPAR, Fundação da Universidade Federal do Paraná. <b>Especificação Suplementar</b>. Disponível em: <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm>. Acesso em: 24 mar. 2017.

> AUGUSTO, Marcelo; OLIVEIRA, Rodrigo; FREIRE, Thiago. <b>WikiLegis:</b> Especificação Suplementar. Disponível em: <https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki/Especificação-suplementar>. Acesso em: 24 mar. 2017.

> HENRIQUE, Bernardo; FRANÇA, Diego; ALVES, Isaque; MENDES, Mariana. <b>Jardim Botânico Web:</b> Especificação Suplementar. Disponível em: <https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/Especificação-Suplementar>. Acesso em: 24 mar. 2017.

> JEFREY, Allan; ALVES, Hugo; GABRIEL, Igor; PAULO, João; LENKE, Roger; HENRIQUE, Ronyell. <b>Missão Nascente:</b> Especificação Suplementar. Disponível em: <https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Especificação-Suplementar>. Acesso em: 23 mar. 2017.

> DONATO, Ruan. <b>Bring to me:</b> Especificação Suplementar. Disponível em: <https://github.com/filiperibeiro77/bring_to_me/wiki/Especificação-Suplementar>. Acesso em: 23 mar. 2017.

## 1.5 Visão Geral

<p align="justify"> &emsp;&emsp;O atual documento levanta os requisitos não-funcionais do sistema desenvolvido, sendo este o principal objetivo, são requisitos como a funcionalidade, usabilidade, confiabilidade, suportabilidade, dentre outros.</p>

# 2. Funcionalidade

## 2.1 Cadastrar usuário

<p align="justify"> &emsp;&emsp;Tem como finalidade cadastrar os usuários que desejam utilizar o aplicativo, podendo fazer o cadastro direto pela aplicação ou via <i>Facebook</i>.</p>

## 2.2 Realizar login

<p align="justify"> &emsp;&emsp;Sua função é realizar o <i>login</i> do usuário que já esteja cadastrado no aplicativo ou cadastrado no <i>Facebook</i>.</p>

## 2.3 Gerenciar salas

<p align="justify"> &emsp;&emsp;Tem como função fazer todo tipo de gerenciamento na sala, como criar, excluir, editar dados e informações. E, para o usuário Professor, organizar alunos e grupos à sua preferência.</p>

## 2.4 Afiliação de alunos na turma

<p align="justify"> &emsp;&emsp;Sua finalidade é adicionar alunos à sala por meio de uma senha previamente fornecida pelo professor da sala.</p>

## 2.5 Definir grupos de estudo

<p align="justify"> &emsp;&emsp;A partir de uma lista dos alunos integrantes à sala, esta funcionalidade definirá os grupos de estudo a partir das notas de todos os alunos.</p>

## 2.6 Definir valores dos acréscimos

<p align="justify"> &emsp;&emsp;Será feito a definição do valor mínimo e valor máximo do acréscimo que será dado ao estudante que auxiliou os que tiveram um desempenho pior que a nota de corte estipulada. <

## 2.7 Atualização de nota dos ajudados

<p align="justify"> &emsp;&emsp;Tem como funçao atualizar a nota dos ajudados a partir do rendimento da prova repositiva dada pelo professor.</p>

## 2.8 Avaliação da ajuda

<p align="justify"> &emsp;&emsp;Esta avaliação funciona como uma espécie de julgamento, fazendo com que o usuário avalie o nível de auxílio que ele deu ou teve em relação a outro aluno, fazendo com que a avaliação seja restringida apenas ao grupo que o usuário pertencen.</p>

## 2.9 Atualização dos estudantes

<p align="justify"> &emsp;&emsp;Esta funcionalidade visa atualizar as notas de todos os estudantes dos grupos, incluindo o acréscimo da avaliação dos estudantes e a nota atualizada da nova prova.</p>

## 2.10 Mostrar resultados da turma

<p align="justify"> &emsp;&emsp;Tem como função mostrar as notas finais atualizadas de todos os alunos.</p>

## 2.11 Disponibilizar material 

<p align="justify"> &emsp;&emsp;Esta funcionalidade tem como proposta disponibilizar materiais sobre a metodologia Trezentos.</p>

# 3. Usabilidade

 * Para o uso da aplicação, o usuário não necessita de treinamento prévio;
 * Sua utilização deve ser autoexplicativa e de fácil entendimento;
 * Mensagem de erro e sua solução, no caso de acesso ao aplicativo de maneira errônea, deverão aparecer;
 * A linguagem utilizada pelo aplicativo deverá ser acessível ao usuário.

# 4. Confiabilidade

 * O aplicativo deverá prevenir erros e possibilitar suas respectivas soluções, de maneira rápida;
 * Somente o usuaŕio do tipo Professor terá acesso às informações pessoais do usuário tipo Aluno, somente se este estiver na área criada pelo Professor;
 * Todos os dados estatísticos gerados pelo aplicativo será armazenado em um servidor de acesso restrito ao cliente do produto prof. Ricardo Ramos Fragelli;
 * As informações fornecidas pelos usuários serão asseguradas e não poderão ser disponibilizadas em ambientes externos ao software, entretanto, os dados estatísticos gerados serão enviados para o servidor do cliente prof. Ricardo Ramos Fragelli para fins de estudos e aprimoramento do método.

# 5. Suportabilidade

 * O sistema tem suporte no sistema operacional Android versão 4.0.3 (<i>Ice Cream Sandwich</i>);
 * Algumas funcionalidades suporta acesso <i>offline</i>, como a seção de informações sobre o método;
 * Para a manutenção do aplicativo, haverá uma folha de estilo padronizando a codificação;

# 6. Restrições de Design

<p align="justify"> &emsp;&emsp;O <i>software</i> será desenvolvido exclusivamente para o sistema operacional Android versão API 15 e superiores, tendo como linguagem de programação Java JDK 8, voltada para a criação de aplicações similares a proposta. </p>
<p align="justify"> &emsp;&emsp;Sua elaboração deve ser feita em IDEs com ferramentas específicas para a geração de aplicativos Android, tais como Eclipse e Android Studio.</p>
<p align="justify"> &emsp;&emsp;A arquitetura restrita para essa aplicação foi a MVC (<i>Model - View - Controller</i>) com o emprego do padrão <i>Data Access Object</i> (DAO) de persistência de dados e o banco de dados MongoDB.</p>

# 7. Requisitos de Sistema de Ajuda e de Documentação de Usuário <i>On-line</i>

<p align="justify"> &emsp;&emsp;O <i>software</i> contará com um tutorial com o intuito de ajudar o usuário na utilização correta do aplicativo, sendo apresentadas imagens ou vídeos para facilitar sua experiência.</p>

# 8. Interfaces

## 8.1 Interfaces de Usuário

 * Interface de <i>Login</i> : Caso o usuário já tenha se cadastrado no aplicativo, essa tela o permite acessar as demais aplicações disponibilizadas na plataforma, via seu <i>login</i>. Caso contrário, terá a opção de se cadastrar no aplicativo, ou via <i>Facebook</i>;
 * Interface de Cadastramento : Permite o cadastro de um novo usuário;
 * Interface de Recuperação de Senha : Permite ao usuário já cadastrado mandar um <i>email</i> requerendo uma nova senha; 
 * Interface de materiais sobre os Trezentos : Disponibilizará documentos, vídeos, palestras sobre o método dos Trezentos;
 * Tela Inicial : Visualização dos grupos em que o usuário está participando, como professor, monitor ou aluno.


## 8.2 Interfaces de <i>Hardware</i>

 * <i>Smartphone</i>.

## 8.3 Interfaces de <i>Software</i>

 * <i>Facebook</i> - O <i>login</i> pode ser feito atráves de validação do <i>Facebook</i>;
 * Servidor Fragelli - Os dados estatísiticos gerados serão armazenados no servidor do professor Ricardo Fragelli.

## 8.4 Interfaces de Comunicação

 * <i>Wi-Fi;</i>
 * Rede móvel.
