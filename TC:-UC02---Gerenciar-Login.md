# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 28/03/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 02                  | Guilherme Augusto                 |
| 05/04/2017 |   1.1  | Revisão Textual                  | Bruna Pinos Guilherme Lacerda                 |
| 19/04/2017 |   1.2  | Atualização                  | Weyler Almeida                 |

# Sumário

>[ 1. TC01: Verificação dos dados inseridos](#1-tc01-verificação-dos-dados-inseridos)

>[ 2. TC02: Validação no banco de dados](#2-tc02-validação-no-banco-de-dados)

>[ 3. TC03: Registro do token no banco de dados](#3-tc03-registro-do-token-no-banco-de-dados)


## 1. TC01: Verificação dos dados inseridos

### Descrição

<p align="justify"> &emsp;&emsp;O sistema certifica-se da inserção de dados todos os campos válidos.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;Ter realizado o cadastro no aplicativo.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Mostrar mensagem de aviso: “Preencha todos os campos!” em caso de insuficiência de informações, ou mostrar mensagem de sucesso: “Login efetuado com sucesso!”.
Em situação de fracasso aparecerá: "Ocorreu um erro ao entrar" ou "Login Cancelado"</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;E-mail e senha.</p>

## 2. TC02: Validação no banco de dados

### Descrição

<p align="justify"> &emsp;&emsp;Cabe ao sistema comparar as informações fornecidas com as que constam no banco de dados.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;Ter realizado o cadastro no aplicativo e preenchido os campos corretamente.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Mostrar mensagem de erro informando: “Dados incorretos”, ou, no caso de mensagem de sucesso, o sistema passará para o próximo passo do aplicativo.</p>  

### Dados necessários

<p align="justify"> &emsp;&emsp;E-mail e senha.</p>

# Login de usuário via <i>Facebook</i>

## 3. TC03: Registro do <i>token</i> no banco de dados


### Descrição

<p align="justify"> &emsp;&emsp;O sistema registrará o usuário a partir do <i>token</i> fornecido pelo login no facebook.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;Ter entrado no aplicativo e pressionado o botão “Login com Facebook”.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;O sistema fará o <i>login</i> automaticamente e redirecionará para a tela de menu do aplicativo onde são mostradas as salas vinculadas à ele.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;E-mail e senha do Facebook.</p>
