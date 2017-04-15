# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 24/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 02 | Arthur Diniz e Guilherme Augusto |
| 05/04/2017 |   1.1  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  | 
| 15/04/2017 |   1.2  | Atualização do fluxo alternativo e de exceção | Guilherme Lacerda e Weyler Almeida | 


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

<p align="justify"> &emsp;&emsp;Este Caso de Uso gerencia o login do usuário. Nesse processo, solicita-se o e-mail cadastrado e a senha correspondente ao e-mail. A questão de gerenciamento de login dá-se apenas pela verificação das informações no banco de dados.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

# 3. Pré-Condições

O usuário deve iniciar o aplicativo e realizar o cadastro (UC-01).

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | A tela de login já aparece quando o aplicativo é aberto. |
| P-02  | Nesta tela, o usuário digitará o <i>email</i> e senha. |
| P-03  | O usuário preenche os dados e aperta no botão login. |
| P-04  | O sistema valida os campos digitados. |

## 4.2 Fluxo alternativo

FA01 - Conexão via Facebook

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de “logar” via Facebook. |
| P-02  | O aplicativo redireciona o usuário para a página do Facebook, para que possa ser aceito o termo de cadastro. |
| P-03  | O sistema obtém os dados do Facebook do usuário. |
| P-04  | O sistema valida os dados obtidos. |
| P-05  | O usuário é redirecionado para a tela principal do aplicativo. |

## 4.3 Fluxo de exceção

FE01 - Login inválido

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de “logar” via Facebook. | P-04 do Fluxo básico |
| P-02  | O sistema apresenta uma mensagem de erro ao usuário. |
| P-03  | O aplicativo redireciona o usuário para a página do Facebook, para que possa ser aceito o termo de cadastro. | P-02 do Fluxo básico |


# 5. Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01 | Modelo básico de e-mail sendo: exemplo@dominio. |
| RN02 | O sistema certifica-se que o e-mail e a senha são inválidos ou se o e-mail já consta na base de dados. | P-04 do Fluxo básico |

# 6. Pós-Condições

O usuário é redirecionado para a tela principal do aplicativo.
