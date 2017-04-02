# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 23/03/2017 | 1.0 | Criação do documento e finalização do tópico 1 e início do tópico 4 | Guilherme Augusto |
| 24/03/2017 | 1.1 | Inclusão de informações no primeiro e segundo Caso de Uso | Arthur Diniz |
| 24/03/2017 | 1.2 | Inclusão de informações no quarto Caso de Uso | Weyler Almeida |
| 25/03/2017 | 1.3 | Finalização do nono Caso de Uso | Guilherme Augusto |
| 25/03/2017 | 1.4 | Finalização do primeiro Caso de Uso e inclusão de informações nos casos 5, 7 e 10 | Arthur Diniz, Guilherme Augusto, Guilherme Lacerda, Weyler Almeida |
| 26/03/2017 | 1.5 | Finalização do tópico 2 e 4 nos casos de uso de 1 a 9 | Todos |
| 31/03/2017 | 1.6 | Finalização do tópico 4 e inclusão do diagrama de casos de uso | Guilherme Augusto | 
| 31/03/2017 | 1.7 | Revisão do documento e adaptação de dados incorretos | Guilherme Augusto, Bruna Pinos |

***

# Sumário

[1 Introdução](#1-introdução)

[2 Referências](#2-referências)

[3 Diagrama de Casos de Uso](#3-diagrama-de-casos-de-uso)

[4 Especificação de Casos de Uso](#4-especificação-de-casos-de-uso)

 >[4.1 UC01 - Cadastrar Usuário](#41-UC01---cadastrar-usuário)

 >[4.2 UC02 - Gerenciar login](#42-UC02---gerenciar-login)

 >[4.3 UC03 - Visualizar dados da sala](#43-UC03---visualizar-dados-da-sala)

 >[4.4 UC04 - Gerenciar salas](#44-UC04---gerenciar-salas)

 >[4.5 UC05 - Atualização de notas dos ajudados](#45-UC05---atualização-de-notas-dos-ajudados)

 >[4.6 UC06 - Afiliação de alunos na turma](#46-UC06---afiliação-de-alunos-na-turma)

 >[4.7 UC07 - Definir grupos de estudo](#47-UC07---definir-grupos-de-estudo)

 >[4.8 UC08 - Avaliação da ajuda](#48-UC08---Avaliação-da-ajuda)

 >[4.9 UC09 - Visualizar informações da metodologia Trezentos](#49-UC09---visualizar-informações-da-metodologia-trezentos)

 >[4.10 UC10 - Atualização da nota dos ajudantes](#410-UC10---atualização-da-nota-dos-ajudantes)


***

# 1 Introdução
<p align="justify"> &emsp;&emsp;Este documento tem como objetivo apresentar, detalhadamente, cada processo das funcionalidades do aplicativo Trezentos. Para isso, será utilizado os métodos de descrição de caso de uso, que irá descrever todo o comportamento do sistema de acordo com as interações dos usuários.</p> 

# 2 Referências

> MELO, Thalisson; ALVES, Álax; MARTINS, Lucas; RICHARD, Matheus; BERNARDO, Matheus de Sousa; Joranhezon. Owla: Documento de especificação de casos de uso.
Disponível em: <https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso>. Acesso em: 26 mar. 2017.

> SANT’ANA, Guilherme; SALES, Pedro. Cidade Democrática: Documento de especificação de casos de uso. Disponível em: <https://github.com/fga-gpp-mds/2016.2-CidadeDemocratica/wiki/Especifica%C3%A7%C3%A3o-de-Caso-de-Uso>. Acesso em: 26 mar. 2017.

> Universidade Federal do Paraná, FUNPAR. RUP - Especificação de Casos de Uso: Template base para construção do documento de especificação de casos de uso. Disponível em: <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_ucspec.htm>. Acesso em: 26 mar. 2017.

> Universidade Federal do Paraná, FUNPAR. RUP - Diretrizes: Regras de Negócios.
Disponível em: <http://www.funpar.ufpr.br:8080/rup/process/modguide/md_brule.htm>. Acesso em: 26 mar. 2017.

# 3 Diagrama de Casos de Uso

![diagrama de casos de uso](https://cloud.githubusercontent.com/assets/21064965/24588304/285f9cd0-179c-11e7-88fa-541ce29d42d5.jpg)

# 4 Especificação de Casos de Uso

## 4.1 UC01 - Cadastrar Usuário

### Descrição

<p align="justify"> &emsp;&emsp;Este Caso de Uso tem como finalidade cadastrar qualquer tipo de usuário, permitindo o acesso às funcionalidades do aplicativo Trezentos, exigindo dados básicos como nome completo, e-mail, senha e confirmação da senha, para ser efetuado o registro dos dados no banco de dados.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

### Pré-Condições

O usuário deve iniciar o aplicativo.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar, e é redirecionado para a tela de cadastro. | 
| P-02  | Nesta tela será então pedido para o usuário digitar o e-mail, nome e senha e confirmar sua senha em campos de texto. |
| P-03  | O usuário preenche os dados e aperta no botão registrar. |
| P-04  | O sistema valida os campos digitados. |

#### Fluxo alternativo

FA01 - Conexão via Facebook

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar-se via <i>Facebook</i>. |
| P-02  | O aplicativo redireciona o usuário para a página do <i>Facebook</i>, para que possa ser aceito o termo de cadastro. |
| P-03  | O sistema obtém os dados do <i>Facebook</i> do usuário. |
| P-04  | O sistema valida os dados obtidos. | 

#### Fluxo de exceção

FA02 - Cadastro inválido

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema verifica se o e-mail e a senha são inválidos ou se o e-mail já consta na base de dados. |
| P-02  | O sistema retorna ao passo P-02 do Fluxo básico. | P-02 do fluxo básico |

### Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01  | Modelo básico de e-mail sendo: exemplo@dominio | P-02 do Fluxo básico |
| RN02  | Senha padronizada com um campo de texto com no mínimo 6 caracteres e no máximo 16, contendo pelo menos uma letra maiúscula. | P-02 do Fluxo básico |
| RN03  | Confirmação de senha padronizada com um campo de texto contendo exatamente a mesma senha digitada no campo senha. | P-02 do Fluxo básico |

### Pós-Condições

O usuário está cadastrado.

## 4.2 UC02 - Gerenciar login

### Descrição

<p align="justify"> &emsp;&emsp;Este Caso de Uso gerencia o login do usuário. Nesse processo, será feita a solicitação do e-mail cadastrado e da senha correspondente ao e-mail. A questão de gerenciamento de login dá-se apenas a verificação dos dados do e-mail e da senha com os conteúdos do banco de dados.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

### Pré-Condições

O usuário deve iniciar o aplicativo e realizar o cadastro (UC-01).

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | A tela de login já aparece quando o aplicativo é aberto. |
| P-02  | Nesta tela será então pedido para o usuário digitar o <i>email</i> e senha. |
| P-03  | O usuário preenche os dados e aperta no botão login. |
| P-04  | O sistema valida os campos digitados. |

#### Fluxo alternativo

Não se aplica

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema verifica que o e-mail e a senha são inválidos ou que o e-mail já consta na base de dados. | P-02 do Fluxo básico |
| P-02  | O sistema retorna ao passo P-02 do Fluxo básico. | P-02 do Fluxo básico |


### Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01 | Modelo básico de e-mail sendo: exemplo@dominio. |
| RN02 | O sistema verifica se o e-mail e a senha são inválidos ou se o e-mail já consta na base de dados. | P-04 do Fluxo básico |

### Pós-Condições

O usuário é redirecionado para a tela principal do aplicativo.

## 4.3 UC03 - Visualizar dados da sala

### Descrição

<p align="justify"> &emsp;&emsp;Este caso de uso deve permitir o usuário visualizar os dados das salas referente a permissão de cada tipo de usuário. Para o Aluno, os dados da sala serão apenas os nomes e notas dos integrantes correspondentes ao seu grupo, já, para o Professor e o Monitor, os dados de todos os grupos serão mostrados, incluindo a nota e o nome dos integrantes da sala.</p> 

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

### Pré-Condições

O usuário deve iniciar o aplicativo, estar logado (UC-02) e ter pesquisado informações, estar cadastrado como aluno/monitor ou ter criado uma sala, fazendo com que seus dados sejam informados na tela inicial após o login.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário (professor, aluno e/ou monitor) entra na sala, a qual está cadastrado. |
| P-02  | O sistema, de acordo com a prioridade do tipo de usuário, disponibiliza os dados para tal. |

#### Fluxo alternativo

Não se aplica.

#### Fluxo de exceção

Não se aplica.

### Regras de negócio

Não se aplica.

### Pós-Condições

O usuário visualiza os dados da sala.

## 4.4 UC04 - Gerenciar salas

### Descrição

<p align="justify"> &emsp;&emsp;Neste caso de uso ocorre a gerência de uma sala, ou seja, criá-la, editá-la ou excluí-la. Na criação de uma sala, será solicitado nome e o número de alunos por grupo, e além disso, contém um sistema de ordenação de provas, para a ocorrência de várias avaliações em uma única disciplina. Neste sistema de ordenação, o professor elabora um campo prova, onde decide a nota de corte e à ser acrescida, que pode ser modifica a necessidade.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor |
| Ator Secundário | Sistema |

### Pré-Condições

O aplicativo deve ser iniciado, o professor deve estar cadastrado (UC-01) e logado (UC-02) no sistema.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a criação de uma nova sala. |
| P-02  | É solicitado a inserção do nome da sala, o número de alunos por grupo. |
| P-03  | O sistema valida os dados e cria a sala. |
| P-04  | O professor pode criar novas provas. | FA02 |
| P-05  | O professor pode editar informações das provas. | FA03 |
| P-06  | O professor pode editar as informações da sala. | FA01 |
| P-07  | O professor pode excluir a sala. | FA04 |

#### Fluxo alternativo

FA01 - Edição de informações da sala

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a edição de informações da sala. |
| P-02  | Uma página de edição com as informações da sala é aberta. |
| P-03  | O professor realiza as devidas modificações. |
| P-04  | O sistema valida as modificações. |

FA02 - Criação de novas prova

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a criação de uma nova prova para a sala. |
| P-02  | É solicitado a inserção do nome da prova, a nota de corte e a nota de acréscimo. |
| P-03  | O sistema valida os dados e cria a prova. |

FA03 - Edição de informações da prova

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a edição de informações da prova. |
| P-02  | Uma página de edição com as informações da prova é aberta. |
| P-03  | O professor realiza as devidas modificações. |
| P-04  | O sistema valida as modificações. |

FA04 - Exclusão da sala

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita para que o sistema exclua  sua sala. |
| P-02  | O sistema pede a confirmação da ação. |
| P-03  | O professor confirma a ação. |
| P-04  | O sistema exclui a sala. |

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema verifica que os dados inseridos para a criação da sala são inválidos ou insuficientes. |
| P-02  | O sistema volta para o P-02 do fluxo básico. |

### Regras de negócio

Não se aplica.

### Pós-Condições

A sala é criada, podendo ser editada ou excluída.

## 4.5 UC05 - Atualização de notas dos ajudados

### Descrição

<p align="justify"> &emsp;&emsp;Este caso de uso tem como propósito a atualização das notas de estudantes  que foram ajudados após a realização do método trezentos. Após pelo menos uma prova efetuada com as notas lançadas e o método aplicado, uma segunda prova será aplicada pelo professor que logo após irá atualizar a nota da primeira prova lançada.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor, Monitor |
| Ator Secundário | Sistema |

### Pré-Condições

O professor deve estar cadastrado (UC-01), logado (UC-02) no sistema, ter criado uma sala(UC-04), colocado estudantes dentro da sala e realizado pelo menos uma prova.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor ou monitor solicita a atualização da nota de um aluno. |
| P-02  | O sistema pede a nova nota do aluno.|
| P-03  | O professor ou monitor digita a nova nota do aluno e aperta no botão de atualizar. |
| P-04  | O sistema valida a nova nota. |
| P-05  | O sistema atualiza no banco de dados a nota do aluno e mostra na tela as notas atualizadas. |

#### Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema identifica dados inválidos no P-04 do Fluxo básico. |
| P-02  | O sistema volta para o P-02 do Fluxo básico. |

### Regras de negócio

Não se aplica.

### Pós-Condições

As notas serão atualizadas.

## 4.6 UC06 - Afiliação de alunos na turma

### Descrição


<p align="justify"> &emsp;&emsp;Neste caso de uso, por meio de uma senha, o aluno entra na sala criada pelo Professor e este confirma a entrada.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor, Aluno |
| Ator Secundário | Sistema |

### Pré-Condições

O usuário professor tem que estar logado e tem que ter criado a sala para gerenciá-la.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor cria a sala com uma senha e passa para os alunos. |
| P-02  | O aluno procura a sala e afilia-se à turma com a senha. |
| P-03  | O professor aceita ou não os alunos que filiaram-se à sala. |
| P-04  | O sistema aceita os alunos aceitos pelo professor. |

#### Fluxo alternativo

Não se aplica.

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema identifica que a senha inserida é inválida. |
| P-02  | O sistema retorna para o P-02 do Fluxo básico. | P-02 do Fluxo básico |

### Regras de negócio

Não se aplica

### Pós-Condições

Os alunos serão aceitos/cadastrados a partir da senha fornecida pelo professor.

## 4.7 UC07 - Definir grupos de estudo

### Descrição


<p align="justify"> &emsp;&emsp;Este caso de uso detem o intuito de dividir os alunos em grupos de estudo para que seja aplicado o método Trezentos. Em primeira instância o sistema irá fazer uma sugestão de grupos, podendo ser modificados depois pelo professor.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor |
| Ator Secundário | Sistema |

### Pré-Condições

O professor deve criar uma sala (UC-04) e adicionar alunos (UC-06) a ela.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema irá fazer uma sugestão de grupos com base nas notas dos alunos. |
| P-02  | O professor tem a liberdade de alterar ou não o grupo sugerido. Podendo aceitar a sugestão do sistema. | FA01 |

#### Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor seleciona um aluno para trocá-lo para um outro grupo. |
| P-02  | O sistema valida e atualiza a troca do aluno nos grupos. |

#### Fluxo de exceção

Não se aplica.

### Regras de negócio

Não se aplica.

### Pós-Condições

Os grupos para a aplicação do método são criados.

## 4.8 UC08 - Avaliação da ajuda

### Descrição


<p align="justify"> &emsp;&emsp;Neste Caso de Uso os alunos integrados a sala e respectivamente em seus grupos realizam uma avaliação para cada ajudante ou ajudado integrante no grupo. Os alunos que receberam ajuda avaliam seus tutores, da mesma forma os tutores fazem uma auto-avaliação. Dessa forma, os tutores receberão uma nota de acordo com o <i>feedback</i>.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Aluno   |
| Ator Secundário | Sistema |

### Pré-Condições

O usuário deve ter uma conta criada (UC-01) e deve estar logado no aplicativo (UC-02).

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Aluno é notificado para realizar o feedback a respeito dos integrantes ajudantes de seu grupo. |
| P-02  | Aluno avalia os demais integrantes ajudantes e submete o feedback ao sistema. |

#### Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor ou o monitor realiza o login. |
| P-02  | Professor ou o monitor seleciona o aluno que não conseguiu ou não pode fazer o feedback. |
| P-03  | Professor ou o monitor realiza o feedback em que o aluno optou em relação aos integrantes ajudantes do seu grupo. |

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Aluno realiza o login. |
| P-02  | Aluno ignora o aviso de feedback e finaliza o aplicativo. |

### Regras de negócio

Não se aplica.

### Pós-Condições

As variáveis para o cálculo estão definidas.

## 4.9 UC09 - Visualizar sobre os Trezentos

### Descrição


<p align="justify"> &emsp;&emsp;Este Caso de Uso possui o objetivo de mostrar os documentos e vídeos a respeito do método dos Trezentos. Para visualizar, o usuário não tem a necessidade de realizar o cadastro, porém, mesmo com o cadastro e o login feito, os dados relacionados ao método poderão ser visualizados.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |

### Pré-Condições

Usuário deve ter o aplicativo Trezentos instalado em algum dispositivo Android que tenha acesso.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário inicia o aplicativo. |
| P-02  | Usuário visualiza dados a respeito do método Trezentos sem necessidade de login. | RN01 |

#### Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário inicia o aplicativo. |
| P-02  | Usuário efetua login. |
| P-03  | Usuário visualiza dados a respeito do método Trezentos. | RN02 |

#### Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário não conectado na internet para a visualização de todo o conteúdo do método Trezentos. |

### Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01 | Deve ser iniciado o aplicativo para mostrar os dados fornecidos em formato de vídeo e em documentação escrita. | P-01 do Fluxo básico |
| RN02 | Feito o login, poderá ser visualizado conteúdos a respeito do método Trezentos em formato de vídeo e documentação escrita. | P-02 do Fluxo alternativo |

### Pós-Condições

Continuar mantendo o aplicativo aberto e a conexão de internet.

## 4.10 UC10 - Atualização da nota dos ajudantes

### Descrição


<p align="justify"> &emsp;&emsp;Este caso de uso representa a atualização final das notas dos alunos, após a prova e o feedback feito pelos integrantes de todos os grupos. Sua finalidade é atualizar as notas com os acréscimos aos alunos ajudantes de acordo com o rendimento e o <i>feedback</i> dados por parte dos ajudados.</p>

### Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Sistema |
| Ator Secundário | Professor, Monitor |

### Pré-Condições

O aluno ajudado que vai avaliar o aluno ajudante, tem que ter feito a prova correspondente ao acréscimo, além de ter feito o feedback relacionado ao seu respectivo líder de grupo. Além disso, levando em conta o aplicativo, o usuário deve estar logado (UC-02) e deve ter estar cadastrado já em uma sala em seu grupo específico.

### Fluxo de Eventos

#### Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor entrará na sala desejada. |
| P-02  | Professor entrará em cada grupo e fará a alteração das notas dos ajudados, fazendo com que consequentemente, seguindo o sistema de acréscimo predefinido, a nota dos ajudantes também se altere. |

#### Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Monitor entrará na sala desejada. |
| P-02  | Monitor entrará em cada grupo e fará a alteração das notas dos ajudados, fazendo com que consequentemente, seguindo o sistema de acréscimo predefinido, a nota dos ajudantes também se altere. |

#### Fluxo de exceção

FE01 - Professor atualizando as notas

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor entrará na sala desejada. |
| P-02  | Professor entrará em cada grupo e fará a alteração das notas, porém, talvez, por inexperiência com o aplicativo, pode alterar a nota de um outro aluno que não corresponde a nota que devia ser alterada mantendo a nota incorreta. |

FE02 - Monitor atualizando as notas

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Monitor entrará na sala desejada. |
| P-02  | Monitor entrará em cada grupo e fará a alteração das notas, porém, talvez, por inexperiência com o aplicativo, pode alterar a nota de um outro aluno que não corresponde a nota que devia ser alterada mantendo a nota incorreta. |

### Regras de negócio

Não se aplica.

### Pós-Condições

As notas dos ajudados estão atualizadas e disponíveis.
