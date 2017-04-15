# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 05 | Arthur Diniz, Guilherme Augusto e Weyler Almeida |
| 05/04/2017 |   1.1  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  |
| 15/04/2017 |   1.2  | Atualização do fluxo de exceção | Guilherme Lacerda e Weyler Almeida | 
 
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

<p align="justify"> &emsp;&emsp;Este caso de uso tem como propósito a atualização das notas de estudantes  que foram ajudados após a realização do método trezentos. Após pelo menos uma prova efetuada com as notas lançadas e o método aplicado, uma segunda prova será aplicada pelo professor que logo após irá atualizar a nota da primeira prova lançada.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Professor, Monitor |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O professor deve estar cadastrado (UC-01), logado (UC-02) no sistema, ter criado uma sala(UC-04), colocado estudantes dentro da sala e realizado pelo menos uma prova.

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O professor ou monitor solicita a atualização da nota de um aluno. |
| P-02  | O sistema pede a nova nota do aluno.|
| P-03  | O professor ou monitor digita a nova nota do aluno e aperta no botão de atualizar. |
| P-04  | O sistema valida a nova nota. |
| P-05  | O sistema atualiza no banco de dados a nota do aluno e mostra na tela as notas atualizadas. |

## 4.2 Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
|       | Não se aplica. |

## 4.3 Fluxo de exceção

FE01 - Dados inválidos	

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema identifica dados inválidos. | P-04 do Fluxo básico |
| P-02  | O sistema volta para o P-02 do Fluxo básico. | P-02 do Fluxo básico |

# 5. Regras de negócio

| ID | Descrição | Passo do Fluxo Associado |
|:-----:|:---------:|:-----------:|
|       | Não se aplica. |

# 6. Pós-Condições

As notas serão atualizadas.

