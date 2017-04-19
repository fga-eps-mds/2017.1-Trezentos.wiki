# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 28/03/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 01                  | Guilherme Augusto                 |
| 31/03/2017 |   1.1  | Revisão Textual                                                                          | Bruna Pinos                       |
|05/04/2017 |   1.2  | Revisão Textual                                                                          | Bruna Pinos e Guilherme Lacerda                       |
|19/04/2017 |   1.3  | Revisão Textual                                                                          | Bruna Pinos                       |

***

# Sumário

[Cadastro de usuário no aplicativo](#cadastro-de-usuário-no-aplicativo)

 >[1. TC01: Verificação dos dados inseridos](#1-tc01-verificação-dos-dados-inseridos)

 >[2. TC02: Validação dos dados](#2-tc02-validação-dos-dados)
	
 >[3. TC03: Verificação no banco de dados](#3-tc03-verificação-no-banco-de-dados)

[Cadastro de usuário via <i>Facebook</i>](#cadastro-de-usuário-via-facebook)
.
 >[4. TC04: Registro do <i>token</i> no banco de dados](#4-tc04-registro-do-token-no-banco-de-dados)

***

# Cadastro de usuário no aplicativo

## 1. TC01: Verificação dos dados inseridos


### Descrição

<p align="justify"> &emsp;&emsp;O Sistema verificará a inserção de dados para saber se o usuário preencheu todos os campos obrigatórios para o registro.
</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;É necessário que se esteja com o aplicativo iniciado e na aba de cadastro de usuário.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Todos os campos de texto e senha devem estar obrigatoriamente preenchidos. Na condição de não preenchimento, as seguintes mensagens aparecerão:</p>

* Nome do Usuario: "O nome não pode estar vazio".
* Email: "O email não pode estar vazio"".
* Senha:"A senha não pode estar vazia".
* Confirmação de Senha: "Preencha todos os campos!".

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome, email, senha e confirmação da senha.</p>


## 2. TC02: Validação dos dados


### Descrição

<p align="justify"> &emsp;&emsp;O Sistema fará a validação dos dados inseridos nos campos obrigatórios, certificando se os campos correspondentes foram preenchidos corretamente, ou seja, a não ocorrência de  excessividade ou escassez de caracteres e se estes não são inválidos.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;É necessário que se esteja com o aplicativo iniciado e na aba de cadastro de usuário.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Dependendo da opção e da entrada invalida, aparecerão mensagens de erro, especificadas abaixo:</p>

* Nome do Usuario: "O nome deve ter de 3 a 50 caracteres".
* Email: "O email deve ter entre 5 e 50 caracteres válidos"; "Email com caracteres inválidos. Tente novamente".
* Senha: "A senha deve ter entre 6 e 16 caracteres"; "A senha deve ter ao menos um caracter maiusculo".
* Confirmação de Senha: "Senhas não coincidem, tente novamente".


### Dados necessários

<p align="justify"> &emsp;&emsp;Nome, email, senha e confirmação da senha.</p>


## 3. TC03: Verificação no banco de dados


### Descrição

<p align="justify"> &emsp;&emsp;A aplicação apurará os dados, certificando-se no banco de dados se as informações já foram registradas.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;Ter preenchido todos os campos corretamente e ter pressionado o botão “Registrar”.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Mostrar mensagem de erro “Registro inválido! Esses dados já estão cadastrados” ou mensagem de sucesso sendo “Seu cadastro foi efetuado com sucesso!”.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome, email e senha.</p>


# Cadastro de usuário via <i>Facebook</i>

## 4. TC04: Registro do <i>token</i> no banco de dados


### Descrição

<p align="justify"> &emsp;&emsp;O sistema registrará o usuário a partir do <i>token</i> fornecido pelo cadastro no facebook.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;Ter entrado no aplicativo e pressionado o botão “Login com Facebook”.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;O sistema fará o <i>login</i> automaticamente e redirecionará para a tela de menu do aplicativo onde são mostradas as salas vinculadas à ele.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;E-mail e senha do Facebook.</p>
