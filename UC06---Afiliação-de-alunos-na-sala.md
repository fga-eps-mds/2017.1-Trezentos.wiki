# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 05 | Guilherme Augusto e Guilherme Lacerda |
| 26/03/2017          | 1.1       |   Alteração nos tópicos 3, 4, 5 e 6                                    |                                  Todos |
| 05/04/2017 |   1.1  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  | 
| 15/04/2017 |   1.2  | Alteração do nome do caso de uso | Guilherme Lacerda e Weyler Almeida  | 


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

<p align="justify"> &emsp;&emsp;Neste caso de uso, por meio de uma senha, o aluno entra na sala criada pelo Professor e este confirma a entrada.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor, Aluno |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O usuário professor tem que estar logado e tem que ter criado a sala para gerenciá-la.

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Professor cria a sala com uma senha e passa para os alunos. |
| P-02  | O aluno procura a sala e afilia-se à turma com a senha. |
| P-03  | O professor aceita ou não os alunos que filiaram-se à sala. |
| P-04  | O sistema aceita os alunos aceitos pelo professor. |

## 4.2 Fluxo alternativo

Não se aplica.

## 4.3 Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema identifica que a senha inserida é inválida. |
| P-02  | O sistema retorna para o P-02 do Fluxo básico. | P-02 do Fluxo básico |

# 5. Regras de negócio

Não se aplica

# 6. Pós-Condições

Os alunos serão aceitos/cadastrados a partir da senha fornecida pelo professor.
