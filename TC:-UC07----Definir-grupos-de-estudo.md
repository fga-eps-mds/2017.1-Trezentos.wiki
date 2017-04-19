Casos de teste do UC07

# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 02/04/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 07                  | Guilherme Augusto                 |
| 05/04/2017 |   1.1  | Revisão Textual                 | Bruna Pinos e Guilherme Lacerda                 |
| 19/04/2017 |   1.2  | Revisão de Markdown                 | Guilherme Lacerda                 |

# Sumário

 >[1. TC01: Apuração das notas dos alunos](#1-tc01-apuração-das-notas-dos-alunos)

 >[2. TC02: Confirmação da ordenação pré-definida pelo sistema](#2-tc02-confirmação-da-ordenação-pré-definida-pelo-sistema)

 >[3. TC03: Alteração dos integrantes dos grupos](#3-tc03-alteração-dos-integrantes-dos-grupos)

# 1. TC01: Apuração das notas dos alunos

## Descrição

<p align="justify"> &emsp;&emsp;O sistema fará a apuração das notas dos alunos para a formação dos grupos, ratificado-se que todas as notas são válidas de acordo com o que foi pré-definido pelo professor.</p>

## Pré-condições

<p align="justify"> &emsp;&emsp;Todos os alunos devem pertencer a sala e o professor deve ter preenchido as notas destes.</p>

## Pós-condições

<p align="justify"> &emsp;&emsp;Em caso de sucesso, o sistema irá para o UC07-TC02 para prosseguir com a ordenação dos grupos, caso contrário, receberá a mensagem “Nota inválida”.</p>

## Dados necessários

<p align="justify"> &emsp;&emsp;Notas de todos os alunos pertencentes a sala.</p>


# 2. TC02: Confirmação da ordenação pré-definida pelo sistema

## Descrição

<p align="justify"> &emsp;&emsp;O sistema confirmará a ordenação dos grupos a partir da aprovaçãoo do professor.</p>

## Pré-condições

<p align="justify"> &emsp;&emsp;O professor deve ter criado uma sala, criado uma prova e ter todos os alunos afiliados à sala.</p>

## Pós-condições

Os grupos 

## Dados necessários


# 3. TC03: Alteração dos integrantes dos grupos 

## Descrição

<p align="justify"> &emsp;&emsp;A aplicação fará a alteração dos integrantes dos grupos, validando a troca dos alunos proposta pelo usuário Professor. Ele selecionará dois integrantes de grupos diferente para mudar, dando liberdade de edição dos grupos ao dono da sala.</p>

## Pré-condições

<p align="justify"> &emsp;&emsp;O usuário deve ser do tipo Professor, estar logado, ter criado uma sala e feito a predefinição exigida pelo sistema para sorteio dos alunos.</p>

## Pós-condições

<p align="justify"> &emsp;&emsp;Será apresentada uma mensagem do tipo “Alteração de integrante feita com sucesso”.</p>

## Dados necessários

<p align="justify"> &emsp;&emsp;Nome dos indivíduos para a troca entre grupos.</p>
