# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 23/03/2017 | 1.0 | Inclusão do tópico 1, 2 e 3. | Guilherme Augusto |
| 24/03/2017 | 1.1 | Inclusão do tópico 4 e 5. | Arthur Diniz |
| 25/03/2017 | 1.2 | Inclusão do tópico 6 e adaptação das informações. | Guilherme Augusto |


# UC01 - Cadastrar Usuário

# Sumário

[1 Descrição](#1-descrição)

[2 Atores](#2-atores)

[3 Pré-condições](#3-pré-condições)

[4 Fluxo de Eventos](#4-fluxo-de-eventos)

 >[4.1 Fluxo básico](#41-fluxo-básico)

 >[4.2 Fluxo alternativo](#42-fluxo-alternativo)

  >>[FA01 - Conexão via <i>Facebook</i>](#FA01---conexão-via-facebook)

 >[4.3 Fluxo de exceção](#33-fluxo-de-exceção)

  >>[FE01 - Cadastro inválido](#FE01---cadastro-inválido)

[5 Regras de negócio](#4-regras-de-negócio)

[6 Pós-condições](#5-pós-condições) 

***

## 1 Descrição

<p align="justify"> &emsp;&emsp;Este Caso de Uso tem como finalidade cadastrar qualquer tipo de usuário, permitindo o acesso às funcionalidades do aplicativo Trezentos, exigindo dados básicos como nome completo, e-mail, senha e confirmação da senha, para ser efetuado o registro dos dados no banco de dados.</p>

## 2 Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

## 3 Pré-Condições

O usuário deve iniciar o aplicativo.

## 4 Fluxo de Eventos

### 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar, e é redirecionado para a tela de cadastro. | 
| P-02  | Nesta tela será então pedido para o usuário digitar o e-mail, nome e senha e confirmar sua senha em campos de texto. |
| P-03  | O usuário preenche os dados e aperta no botão registrar. |
| P-04  | O sistema valida os campos digitados. |

### 4.2 Fluxo alternativo

> FA01 - Conexão via Facebook

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar-se via <i>Facebook</i>. |
| P-02  | O aplicativo redireciona o usuário para a página do <i>Facebook</i>, para que possa ser aceito o termo de cadastro. |
| P-03  | O sistema obtém os dados do <i>Facebook</i> do usuário. |
| P-04  | O sistema valida os dados obtidos. | 

### 4.3 Fluxo de exceção

> FE01 - Cadastro inválido

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema verifica se o e-mail e a senha são inválidos ou se o e-mail já consta na base de dados. |
| P-02  | O sistema retorna ao passo P-02 do Fluxo básico. | P-02 do Fluxo básico |

## 5 Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01  | Modelo básico de e-mail sendo: exemplo@dominio | P-02 do Fluxo básico |
| RN02  | Senha padronizada com um campo de texto com no mínimo 6 caracteres e no máximo 16, contendo pelo menos uma letra maiúscula. | P-02 do Fluxo básico |
| RN03  | Confirmação de senha padronizada com um campo de texto contendo exatamente a mesma senha digitada no campo senha. | P-02 do Fluxo básico |

## 6 Pós-Condições

O usuário está cadastrado.
