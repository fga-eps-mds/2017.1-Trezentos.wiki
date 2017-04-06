# Histórico de Revisão
|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 02 | Guilherme Augusto e Guilherme Lacerda |
| 26/03/2017          | 1.1       |   Alteração nos tópicos 3, 4, 5 e 6                                    |                                  Todos |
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

<p align="justify"> &emsp;&emsp;Este caso de uso deve permitir o usuário visualizar os dados das salas, de acordo com sua permissão. Para o Aluno, os dados da sala serão apenas os nomes e notas dos integrantes correspondentes ao seu grupo, já, para o Professor e o Monitor, os dados de todos os grupos serão mostrados, incluindo a nota e o nome dos integrantes da sala.</p> 

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

# 3. Pré-Condições

<p align="justify"> &emsp;&emsp;O usuário deve iniciar o aplicativo, estar logado (UC-02) e ter pesquisado informações, estar cadastrado como aluno/monitor ou ter criado uma sala, fazendo com que seus dados sejam informados na tela inicial após o login.</p>

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário (professor, aluno e/ou monitor) entra na sala, a qual está cadastrado. |
| P-02  | O sistema, de acordo com a prioridade do tipo de usuário, disponibiliza os dados para tal. |

## 4.2 Fluxo alternativo

Não se aplica.

## 4.3 Fluxo de exceção

Não se aplica.

# 5. Regras de negócio

Não se aplica.

# 6. Pós-Condições

O usuário visualiza os dados da sala.
