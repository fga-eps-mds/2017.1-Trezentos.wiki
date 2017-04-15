# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 24/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 03 | Weyler Almeida |
| 25/03/2017 |   1.1  | Alteração no Fluxo de Exceção         | Ana Carolina Carvalho            |
| 26/03/2017 |   1.2  | Alteração nos tópicos 3, 4, 5 e 6 | Todos |
| 05/04/2017 |   1.3  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  |
| 15/04/2017 |   1.4  | Atualização das referências do fluxo alternativo | Guilherme Lacerda e Weyler Almeida  | 
 

# Sumário


[1. Descrição](#1-descrição)

[2. Atores](#2-atores)

[3. Pré-condições](#3-pré-condições)

[4. Fluxo de Eventos](#4-fluxo-de-eventos)

 >[4.1 Fluxo básico](#41-fluxo-básico)

 >[4.2 Fluxo alternativo](#42-fluxo-alternativo)

 >[4.3 Fluxo de exceção](#43-fluxo-de-exceção)

[5. Regras de negócio](#5-regras-de-negócio)

[6. Pós-condições](#6-pós-condições) 

# 1. Descrição

<p align="justify"> &emsp;&emsp;Neste caso de uso ocorre a gerência de uma sala, ou seja, criá-la, editá-la ou excluí-la. Na criação de uma sala, será solicitado nome e o número de alunos por grupo, e além disso, contém um sistema de ordenação de provas, para a ocorrência de várias avaliações em uma única disciplina. Neste sistema de ordenação, o professor elabora um campo prova, onde decide a nota de corte e à ser acrescida, que pode ser modifica a necessidade.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O aplicativo deve ser iniciado, o professor deve estar cadastrado (UC-01) e logado (UC-02) no sistema.

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a criação de uma nova sala. |
| P-02  | É solicitado a inserção do nome da sala, o número de alunos por grupo. |
| P-03  | O sistema valida os dados e cria a sala. |
| P-04  | O professor pode criar novas provas. | FA02 |
| P-05  | O professor pode editar informações das provas. | FA03 |
| P-06  | O professor pode editar as informações da sala. | FA01 |
| P-07  | O professor pode excluir a sala. | FA04 |

## 4.2 Fluxo alternativo

FA01 - Edição de informações da sala

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a edição de informações da sala. | P-06 do Fluxo básico |
| P-02  | Uma página de edição com as informações da sala é aberta. | 
| P-03  | O professor realiza as devidas modificações. |
| P-04  | O sistema valida as modificações. |

FA02 - Criação de novas prova

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a criação de uma nova prova para a sala. | P-04 do Fluxo básico |
| P-02  | É solicitado a inserção do nome da prova, a nota de corte e a nota de acréscimo. |
| P-03  | O sistema valida os dados e cria a prova. |

FA03 - Edição de informações da prova

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita a edição de informações da prova. | P-05 do Fluxo básico |
| P-02  | Uma página de edição com as informações da prova é aberta. |
| P-03  | O professor realiza as devidas modificações. |
| P-04  | O sistema valida as modificações. |

FA04 - Exclusão da sala

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor solicita para que o sistema exclua  sua sala. | P-07 do Fluxo básico |
| P-02  | O sistema pede a confirmação da ação. |
| P-03  | O professor confirma a ação. |
| P-04  | O sistema exclui a sala. |

## 4.3 Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema ratifica que os dados inseridos para a criação da sala são inválidos ou insuficientes. |
| P-02  | O sistema volta para o P-02 do fluxo básico. |

# 5. Regras de negócio

| ID | Descrição | Passo do Fluxo Associado |
|:-----:|:---------:|:-----------:|
|       | Não se aplica. |

# 6. Pós-Condições

A sala é criada e pode-se edita-lá ou excluí-lá.
