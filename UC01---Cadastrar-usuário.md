# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 24/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 01 | Arthur Diniz e Guilherme Augusto |
| 05/04/2017 |   1.1  | Alteração no formato textual | Bruna Pinos e Guilherme Lacerda  | 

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

<p align="justify"> &emsp;&emsp;Este Caso de Uso cadastra qualquer tipo de usuário, permitindo o acesso às funcionalidades do aplicativo Trezentos, e para isso, exige dados básicos como nome completo, e-mail, senha e confirmação da senha.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |
| Ator Secundário | Sistema |

# 3. Pré-Condições

<p align="justify"> &emsp;&emsp;O usuário deve iniciar o aplicativo.</p>

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar, e é redirecionado para a tela de cadastro. | 
| P-02  | Nesta tela será pedido o preenchimento dos campos referentes ao e-mail, nome, senha e sua confirmação |
| P-03  | O usuário preenche os dados e aperta no botão registrar. |
| P-04  | O sistema valida os campos digitados. |

## 4.2 Fluxo alternativo

FA01 - Conexão via Facebook

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O usuário clica no botão de registrar-se via <i>Facebook</i>. |
| P-02  | O aplicativo redireciona o usuário para a página do <i>Facebook</i>, para que possa ser aceito o termo de cadastro. |
| P-03  | O sistema obtém os dados do <i>Facebook</i> do usuário. |
| P-04  | O sistema valida os dados obtidos. | 

## 4.3 Fluxo de exceção

FA02 - Cadastro inválido

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | O sistema verifica se o e-mail e a senha são inválidos ou se o e-mail já consta na base de dados. |
| P-02  | O sistema retorna ao passo P-02 do Fluxo básico. | P-02 do fluxo básico |

# 5. Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01  | Modelo básico de e-mail sendo: exemplo@dominio | P-02 do Fluxo básico |
| RN02  | Senha padronizada com um campo de texto com no mínimo 6 caracteres e no máximo 16, contendo pelo menos uma letra maiúscula. | P-02 do Fluxo básico |
| RN03  | Confirmação de senha padronizada com um campo de texto contendo exatamente a mesma senha digitada no campo senha. | P-02 do Fluxo básico |

# 6. Pós-Condições

<p align="justify"> &emsp;&emsp;O usuário está cadastrado.</p>