# Histórico de Revisão



# Sumário


[1 Descrição](#1-descrição)

[2 Atores](#2-atores)

[3 Pré-condições](#3-pré-condições)

[4 Fluxo de Eventos](#4-fluxo-de-eventos)

 >[4.1 Fluxo básico](#41-fluxo-básico)

 >[4.2 Fluxo alternativo](#42-fluxo-alternativo)

 >[4.3 Fluxo de exceção](#43-fluxo-de-exceção)

[5 Regras de negócio](#5-regras-de-negócio)

[6 Pós-condições](#6-pós-condições) 

***

# Descrição


<p align="justify"> &emsp;&emsp;Este caso de uso detem o intuito de dividir os alunos em grupos de estudo para que seja aplicado o método Trezentos. Em primeira instância o sistema irá fazer uma sugestão de grupos, podendo ser modificados depois pelo professor.</p>

# Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor |
| Ator Secundário | Sistema |

# Pré-Condições

O professor deve criar uma sala (UC-04) e adicionar alunos (UC-06) a ela.

# Fluxo de Eventos

## Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema irá fazer uma sugestão de grupos com base nas notas dos alunos. |
| P-02  | O professor tem a liberdade de alterar ou não o grupo sugerido. Podendo aceitar a sugestão do sistema. | FA01 |

## Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor seleciona um aluno para trocá-lo para um outro grupo. |
| P-02  | O sistema valida e atualiza a troca do aluno nos grupos. |

## Fluxo de exceção

Não se aplica.

# Regras de negócio

Não se aplica.

# Pós-Condições

Os grupos para a aplicação do método são criados.
