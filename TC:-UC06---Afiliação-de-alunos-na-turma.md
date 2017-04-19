# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 31/03/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 06                  | Guilherme Augusto                 |
| 04/04/2017 |   1.1  | Revisão Textual                                                                          | Guilherme Augusto                 |

# Sumário

 >[1. TC01: Verificação do dado preenchido](#1-tc01-verificação-do-dado-preenchido)


 >[2. TC02: Verificação da senha da sala](#2-tc02-verificação-da-senha-da-sala)



## 1. TC01: Verificação do dado preenchido

### Descrição

<p align="justify"> &emsp;&emsp;O sistema validará a senha preenchida no campo de texto para a afiliação na turma.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;É necessário que o aluno que queira entrar na sala tenha preenchido o campo de texto disponível.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Será retornado uma mensagem informando se a senha está incorreta ou se a afiliação foi feita com sucesso.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Senha fornecida pelo professor relacionada a sala.</p>


## 2. TC02: Verificação da senha da sala

### Descrição

<p align="justify"> &emsp;&emsp;O sistema verificará a senha digitada pelo usuário que queira entrar na sala pré-existente. A partir disso, suas permissões passarão a ser do tipo aluno, a não ser que o administrador da sala, o Professor, o altere para o tipo Monitor.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário deve estar logado, deve ter feito a procura da sala e ter escrito o campo da senha.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Será apresentada uma mensagem de erro caso a senha esteja incorreta. Em caso de sucesso o usuário receberá uma notificação de que este pertence a sala desejada.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Senha fornecida pelo professor relacionada a sala.</p>
