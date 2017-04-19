# Histórico de Revisão

|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 30/03/2017 |   1.0  | Criação da Especificação dos Casos de Teste referente ao caso de uso 04                  | Weyler Almeida                    |
| 05/04/2017 |   1.1  | Revisão Textual                 | Bruna Pinos e Guilherme Lacerda                    |
| 19/04/2017 |   1.2  | Revisão Textual                 | Bruna Pinos                    |


# Sumário

 >[ 1 TC01 - Criação de salas](#1-tc01-criação-de-salas)

 >[ 2 TC02 - Criação de provas](#2-tc02-criação-de-provas)

 >[ 3 TC03 - Edição de salas](#3-tc03-edição-de-salas)

 >[ 4 TC04 - Edição de provas](#4-tc04-edição-de-provas)

 >[ 5 TC05 - Exclusão de salas](#5-tc05-exclusão-de-salas)

 >[ 6 TC06 - Exclusão de provas](#6-tc06-exclusão-de-provas)


## 1. TC01: Criação de salas

### Descrição

<p align="justify"> &emsp;&emsp;O sistema verifica se o usuário preencheu corretamente todos os dados para a criação de uma sala. Apenas o campo destinado a instituição poderá ficar em branco para que se tenha o sucesso na criação. Todos as informações apresentam restrições quanto tamanho e quantidade.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário precisa estar logado no sistema.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Segue descrito abaixo as mensagens de erro em caso de insucesso no cadastro da sala. Em caso de sucesso, esta entrará no banco de dados da aplicação.</p>

* Nome da Sala: "O nome da sala deve ter de 3 a 20 caracteres."
* Instituição: "O nome da instituicao deve ter de 3 a 20 caracteres."
* Senha da sala: "A senha deve ter entre 6 e 16 caracteres"
* Nota de corte: "A nota de corte nao pode ser zero."
* Tamanho dos grupos: "O tamanho do grupo nao pode ser zero."
* Acréscimo: "O acrescimo nao pode ser zero." 
<p align="justify"> &emsp;&emsp; Exceto o campo da instituição, em caso de não preenchimento aparecerá a seguinte mensagem: "Preencha todos os campos!" 
</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome da sala, nome a instituição(opcional), senha da sala, nota de corte, acréscimo de notas aos ajudantes e número de alunos por grupo.</p>


## 2. TC02: Criação de provas

### Descrição

<p align="justify"> &emsp;&emsp;Verificação do preenchimento correto de todos os dados para a criação de uma prova.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário precisa estar logado e já ter criado uma sala.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Serão apresentadas mensagens de erro como “Nome inválido”, “Limite de caracteres excedido” ou “Nota Inválida”. Em caso de sucesso, o usuário será levado de volta para o menu de provas.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome da prova, nota de corte e nota de acréscimo.</p>


## 3. TC03: Edição de salas

### Descrição

<p align="justify"> &emsp;&emsp;O sistema certifica-se do total preenchimento dos campos exibidos.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário precisa estar logado, ter criado uma sala.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Serão apresentadas mensagens de erro como “Nome Inválido”,  “Limite de caracteres excedido” ou “Número Inválido”. Caso a ação seja bem sucedida, o usuário será levado de volta para o menu da sala.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome da sala e número de alunos por grupo.</p>


## 4. TC04: Edição de provas

### Descrição

<p align="justify"> &emsp;&emsp;A aplicação verifica se todos os campos estão corretamente preenchidos.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário precisa estar logado, ter criado uma sala e uma prova.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;Serão apresentadas mensagens de erro como “Nome inválido”, “Limite de caracteres excedido” ou “Dado Inválido”. Em caso de sucesso, volta-se ao menu de provas.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Nome da prova, nota de corte e nota de acréscimo.</p>


## 5. TC05: Exclusão de salas

### Descrição

<p align="justify"> &emsp;&emsp;O professor (proprietário da sala) exclui a sala.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;É necessário <i>logado</i> e ter a sala existir.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;O usuário será levado para o menu inicial do aplicativo, além de ser apresentada uma mensagem informando a confirmação da exclusão.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Não se aplica.</p>


## 6. TC06: Exclusão de provas

### Descrição

<p align="justify"> &emsp;&emsp;O professor (proprietário da sala) exclui a prova.</p>

### Pré-condições

<p align="justify"> &emsp;&emsp;O usuário precisa estar logado, ter criado uma sala e uma prova.</p>

### Pós-condições

<p align="justify"> &emsp;&emsp;O usuário será levado para o menu de provas, além de ser apresentada uma mensagem informando a confirmação da exclusão.</p>

### Dados necessários

<p align="justify"> &emsp;&emsp;Não se aplica.</p>
               