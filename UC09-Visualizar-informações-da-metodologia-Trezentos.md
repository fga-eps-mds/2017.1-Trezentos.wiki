# Histórico de Revisão

|    Data    | Versão |              Modificação              |               Autor              |
|:----------:|:------:|:-------------------------------------:|:--------------------------------:|
| 25/03/2017 |   1.0  | Criação e elaboração do Caso de Uso 09 | Guilherme Augusto |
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

***

# 1. Descrição


<p align="justify"> &emsp;&emsp;Este Caso de Uso possui o objetivo de mostrar os documentos e vídeos a respeito do método dos Trezentos. Para visualizar, o usuário não tem a necessidade de realizar o cadastro, porém, mesmo com o cadastro e o login feito, os dados relacionados ao método poderão ser visualizados.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator principal  | Usuário |

# 3. Pré-Condições

Usuário deve ter o aplicativo Trezentos instalado em algum dispositivo Android que tenha acesso.

# 4. Fluxo de Eventos

## 4.1 Fluxo básico

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário inicia o aplicativo. |
| P-02  | Usuário visualiza dados a respeito do método Trezentos sem necessidade de login. | RN01 |

## 4.2 Fluxo alternativo

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário inicia o aplicativo. |
| P-02  | Usuário efetua login. |
| P-03  | Usuário visualiza dados a respeito do método Trezentos. | RN02 |

## 4.3 Fluxo de exceção

| Passo | Descrição | Referências |
|:-----:|:---------:|:-----------:|
| P-01  | Usuário não conectado na internet para a visualização de todo o conteúdo do método Trezentos. |

# 5. Regras de negócio

|  ID  | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|:------------------------:|
| RN01 | Deve ser iniciado o aplicativo para mostrar os dados fornecidos em formato de vídeo e em documentação escrita. | P-01 do Fluxo básico |
| RN02 | Feito o login, poderá ser visualizado conteúdos a respeito do método Trezentos em formato de vídeo e documentação escrita. | P-02 do Fluxo alternativo |

# 6. Pós-Condições

Manter o aplicativo aberto e a conexão de internet.