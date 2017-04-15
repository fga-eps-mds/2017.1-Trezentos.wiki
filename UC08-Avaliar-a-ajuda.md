# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 09 | Ana Carolina Carvalho |
| 05/04/2017 |   1.1  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  | 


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

<p align="justify"> &emsp;&emsp;Neste Caso de Uso, os alunos integrados a sala e, respectivamente, em seus grupos realizam uma avaliação de desempenho para cada ajudante ou ajudado integrante no grupo. Os alunos que receberam ajuda avaliam seus tutores e estes fazem uma auto-avaliação. Dessa forma, os tutores receberão uma nota de acordo com a avaliação do estudante.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Aluno   |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O usuário deve ter uma conta criada (UC-01) e deve estar logado no aplicativo (UC-02).

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Aluno é notificado para realizar o análise de ajuda a respeito dos integrantes ajudantes de seu grupo. |
| P-02  | Aluno avalia os demais integrantes ajudantes e submete a avaliação ao sistema. |

## 4.2 Fluxo alternativo

FA01 -  Professor ou monitor realiza a avaliação do aluno

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor ou o monitor realiza o login. |
| P-02  | Professor ou o monitor seleciona o aluno que não conseguiu ou não pode fazer a avaliação dos integrantes do grupo. |
| P-03  | Professor ou o monitor realiza a avaliação da ajuda em relação aos integrantes ajudantes do seu grupo. |

## 4.3 Fluxo de exceção

FE01 - Avaliação não realizada

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Aluno realiza o login. |
| P-02  | Aluno não avalia o(s) ajudante(s). | P-01 do Fluxo básico |
| P-03  | O sistema ignora a avaliação não realizada pelo aluno para o cálculo de acréscimo. |

# 5. Regras de negócio

Não se aplica.

# 6. Pós-Condições

As variáveis para o cálculo estão definidas.
