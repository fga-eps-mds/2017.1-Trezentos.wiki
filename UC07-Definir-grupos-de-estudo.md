# Histórico de Revisão
|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 07 | Arthur Diniz, Guilherme Augusto e Weyler Almeida |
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

***

# 1. Descrição


<p align="justify"> &emsp;&emsp;Este caso de uso detem o intuito de dividir os alunos em grupos de estudo para que seja aplicado o método Trezentos. Em primeira instância o sistema irá fazer uma sugestão de grupos, podendo ser modificados depois pelo professor.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O professor deve criar uma sala (UC-04) e adicionar alunos (UC-06) a ela.

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema irá fazer uma sugestão de grupos com base nas notas dos alunos. |
| P-02  | O professor tem a liberdade de alterar ou não o grupo sugerido. Podendo aceitar a sugestão do sistema. | FA01 |

## 4.2 Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor seleciona um aluno para trocá-lo para um outro grupo. |
| P-02  | O sistema valida e atualiza a troca do aluno nos grupos. |

## 4.3 Fluxo de exceção

Não se aplica.

# 5. Regras de negócio

Não se aplica.

# 6. Pós-Condições

Os grupos para a aplicação do método são criados.
