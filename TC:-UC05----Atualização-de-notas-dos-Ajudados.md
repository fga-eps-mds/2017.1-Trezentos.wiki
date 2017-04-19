# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 31/03/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 05                  | Weyler Almeida                    |
| 05/04/2017 |   1.1  | Revisão Textual                  | Bruna Pinos e Guilherme Lacerda                    |

# Sumário

 >[ 1. TC01: Verificação dos dados](#1-tc01-verificação-dos-dados)

 >[ 2. TC02: Validação no banco de dados](#2-tc02-validação-no-banco-de-dados)


## 1. TC01: Verificação dos dados

### Descrição

<p align="justify"> &emsp;&emsp;O sistema verifica se o usuário preencheu corretamente o campo para a atualização de notas.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário deve estar logado, ter criado uma sala e uma prova.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Em caso de entrada errada, mensagens como “Dado Inválido” aparecerão. Em caso de sucesso, será feito o teste TC02.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nota.</p>

## 2. TC02: Validação no banco de dados

### Descrição

<p align="justify"> &emsp;&emsp;O sistema irá fazer a validação da nova nota com o banco de dados</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário deve estar logado, ter criado uma sala, uma prova e ter inserido uma nova nota para o ajudado.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;“Requisição não concluída”, ou outros tipos de mensagens de erro poderá surgir. Em caso de êxito, aparecerá uma mensagem de confirmação da atualização da nota.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Não se aplica.</p>