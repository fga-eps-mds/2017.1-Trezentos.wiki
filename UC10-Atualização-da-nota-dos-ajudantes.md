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

# Descrição

<p align="justify"> &emsp;&emsp;Este caso de uso representa a atualização final das notas dos alunos, após a prova e o feedback feito pelos integrantes de todos os grupos. Sua finalidade é atualizar as notas com os acréscimos aos alunos ajudantes de acordo com o rendimento e o <i>feedback</i> dados por parte dos ajudados.</p>

# Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Sistema |
| Ator Secundário | Professor, Monitor |

# Pré-Condições

O aluno ajudado que vai avaliar o aluno ajudante, tem que ter feito a prova correspondente ao acréscimo, além de ter feito o feedback relacionado ao seu respectivo líder de grupo. Além disso, levando em conta o aplicativo, o usuário deve estar logado (UC-02) e deve ter estar cadastrado já em uma sala em seu grupo específico.

# Fluxo de Eventos

## Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor entrará na sala desejada. |
| P-02  | Professor entrará em cada grupo e fará a alteração das notas dos ajudados, fazendo com que consequentemente, seguindo o sistema de acréscimo predefinido, a nota dos ajudantes também se altere. |

## Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Monitor entrará na sala desejada. |
| P-02  | Monitor entrará em cada grupo e fará a alteração das notas dos ajudados, fazendo com que consequentemente, seguindo o sistema de acréscimo predefinido, a nota dos ajudantes também se altere. |

## Fluxo de exceção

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

# Regras de negócio

Não se aplica.

# Pós-Condições

As notas dos ajudados estão atualizadas e disponíveis.
