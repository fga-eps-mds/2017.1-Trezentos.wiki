<!--
# Histórico de Revisão

|    Data    | Versão |                     Descrição                     |             Autor             |
|:----------:|:------:|:-------------------------------------------------:|:-----------------------------:|
| 28/03/2017 |   1.0  |                Estrutura de Tópicos               |          Gabriel Clímaco      |
| 28/03/2017 |   1.1  | Construção do Documento | Gabriel Clímaco e Cecília Dib |
| 28/03/2017 |   1.2  |                   Revisão do Documento                   |      Elmar Roberto     |

----

# Índice

[1. Introdução](#1-introdução)

[2. Metodologia]

[3. Papéis e Responsabilidade]

[4. Prazos associados]

[5. Estratégia para gerenciamento dos riscos]

[6. Identificação dos Riscos](#2-identificação-dos-riscos)

[6.1 Categoria dos Riscos](#21-categoria-dos-riscos)

[6.1.1 Detalhamento da EAR](#211-detalhamento-da-ear)

[6.1.1.1 Técnico](#2111-técnico)

[6.1.1.2 Organizacional](#2112-organizacional)

[6.1.1.3 Gerência](#2113-gerência)

[6.1.1.4 Externo](#2114-externo)

[7. Análise dos Riscos](#3-análise-dos-riscos)

[8. Definições de Probabilidades e impactos de riscos](#4-definições-de-probabilidades-e-impactos-de-riscos)

[9. Matriz de Probabilidade e Impacto](#5-matriz-de-probabilidade-e-impacto)

[10. Registro dos Riscos](#6-registro-dos-riscos)

[10.1 Riscos Negativos](#61-riscos-negativos)

[10.2 Riscos Positivos](#62-riscos-positivos)

[11. Análise e Resposta aos Riscos](#7-análise-e-resposta-aos-riscos)

[11.1 Riscos Negativos](#71-riscos-negativos)

[11.2 Riscos Positivos](#72-riscos-positivos)

----
-->
# 1. Introdução

<p align="justify">O propósito deste documento é identificar e mapear os riscos e as atividades relacionadas a ele e como estas serão estruturadas e executadas no decorrer do projeto. Essa abordagem se dá por necessária pois, na maioria dos projetos de Desenvolvimento de Software, os riscos são eminentes e devem ser gerenciados e controlados, a fim de garantir o sucesso dos produtos desenvolvidos e minimizar, fortemente, os percentuais de falhas e possíveis fracassos por conta de gestão.</p>

# 2. Metodologia

# 3. Papéis e Responsabilidade

# 4. Prazos associados

# 5. Estratégia para gerenciamento dos riscos

# 6. Identificação dos Riscos

<p align="justify">A identificação dos riscos é o processo pelo qual são identificados quais eventos ou condições podem afetar o projeto e onde são registradas as suas características. Como o projeto é dividido em diversas etapas, o processo de identificação de riscos é contínuo e acompanha toda a construção do produto, onde novos eventos podem ocorrer e se tornar-sem candidatos a riscos positivos e/ou negativos para o projeto.</p>

## 6.1 Categoria dos Riscos

<p align="justify">A divisão dos riscos por meio de categorias facilita a ter uma visão mais ampla dos pontos “fracos” do projeto e que devem possuir uma maior atenção dos gestores. Essa categorização é possível de ser feita utilizando a Estrutura Analítica de Riscos (EAR), a qual ilustra as categorias dos riscos e sua hierarquia.</p>



### 6.1.1 Detalhamento da EAR

# 7. Análise dos Riscos

<p align="justify">Em um Projeto de Software, os riscos podem causar grande impacto caso não sejam bem mapeados e, visto isso, qualquer tipo de risco deve ser identificado e analisado cautelosamente. Devido essa necessidade, foi definido três atributos para analisar os riscos (Probabilidade, Impacto e Interesse).</p>

<p align="justify">Relacionado às possibilidades e chances do de acontecer o risco, a probabilidade pode ser classificada em três níveis distintos: Baixa, Média e Alta.</p>

<p align="justify">Quantificando o efeito potencial sobre o risco no projeto, comumente relacionados a escopo, custo e tempo, o impacto pode ser classificado em três: Baixo, Médio e Alto.</p>

<p align="justify">Baseando-se nos dois atributos citados acima e nas chances de ocorrer, há o produto entre a Probabilidade e o Impacto, que é o Interesse. Nele é estipulado o interesse da organização em determinado risco, definidos, também, em três níveis diferentes: Baixo. Médio e Alto. O Interesse pode ser observado pela Matriz Probabilidade/Impacto, que pode ser observada  seguir:</p>

# 8. Definições de Probabilidades e impactos de riscos

A tabela abaixo define os intervalos para o peso de cada risco listado.

| Probabilidade |  Intervalo | Peso |
|:-------------:|:----------:|:----:|
|  Muito Baixa  |  1% - 20%  |   1  |
|     Baixa     |  21% - 40% |   2  |
|     Média     |  41% - 60% |   3  |
|      Alta     |  61% - 80% |   4  |
|   Muito Alta  | 81% - 100% |   5  |

# 9. Matriz de Probabilidade e Impacto

Na matriz abaixo é definido a distribuição de pesos para as atribuições de impacto e probabilidade

| Probabilidade\Impacto | Muito Baixo | Baixo | Médio | Alto | Muito Alto |
|:---------------------:|:-----------:|:-----:|:-----:|:----:|:----------:|
|      Muito Baixa      |      1      |   2   |   3   |   4  |      5     |
|         Baixa         |      2      |   4   |   6   |   8  |     10     |
|         Média         |      3      |   6   |   9   |  12  |     15     |
|          Alta         |      4      |   8   |   12  |  16  |     20     |
|       Muito Alta      |      5      |   10  |   15  |  20  |     25     |

Com base na matriz elaborada é possível definir a faixa de peso para as prioridades.

|  Prioridade |  Peso |
|:-----------:|:-----:|
| Muito Baixa |  1-5  |
|    Baixa    |  6-10 |
|    Média    | 11-15 |
|     Alta    | 16-20 |
|  Muito Alta | 21-25 |
<!--
# 10. Registro dos Riscos

## 10.1 Riscos Negativos

|                               Causa                               | Risco |                                     Descrição                                     |                                   Impacto                                  |
|:-----------------------------------------------------------------:|:-----:|:---------------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
|                   Inexperiência com a linguagem                   |  RN01 |                   Dificuldades na implementação e na arquitetura                  |                     Produtividade e entrega do sistema                     |
|           Falha na percepção de restrições tecnológicas           |  RN02 |                Não saber o que pode realizar futuramente no projeto               |                         Empacar e atrasar a entrega                        |
|       Baixo engajamento por parte dos envolvidos no projeto       |  RN03 |                      Pouco trabalho realizado por integrantes                     |                           Trabalho sobrecarregado                          |
|       Partes envolvidas não cientes dos desafios do projeto       |  RN04 |      Deixar as atividades para o final do tempo por não saber a complexidade      |                      Não conseguir entregar o sistema                      |
|       Responsabilidades da equipe de projeto não delineadas       |  RN05 |                 Atividades sem responsáveis definidos formalmente                 |                       Partes incompletas do trabalho                       |
|                Cancelamento ou Suspensão do projeto               |  RN06 |                        Cancelar o projeto por algum motivo                        |                           Não entregar o sistema                           |
|                        Escopo mal planejado                       |  RN07 |                         Não definir corretamente o escopo                         |                    Mudança de escopo e atraso no projeto                   |
|                   Pouca disponibilidade de tempo                  |  RN08 |               Integrantes com pouco tempo disponível para trabalhar               |         Atraso nos tempos do projeto ou atividades sobrecarregadas         |
|                       Falha no planejamento                       |  RN09 |                  Planejar o projeto de forma ociosa ou desatenta                  |                    Entregas erradas e atraso na entrega                    |
| Falha na comunicação com o cliente e na elicitação dos requisitos |  RN10 |                   Produto não atender as expectativas do cliente                  |                   Produto não ser utilizado pelo cliente                   |
|                            Desmotivação                           |  RN11 |                          Baixo rendimento dos integrantes                         |                         Atraso nas datas cronograma                        |
|                            Desistência                            |  RN12 |                    Integrantes da equipe desistirem da matéria                    | Atividades sobrecarregadas, mudança de planejamento e atraso no cronograma |
|                      Complexidade da solução                      |  RN13 |              Integrantes da equipe não entenderem a lógica da solução             |                      O não cumprimento dos requisitos                      |
|                    Integração do Banco de Dados                   |  RN14 |          Equipe não conseguir integrar o banco da ERP ao sistema proposto         |  A não aquisição dos principais,dados para que o sistema proposto funcione |
|            Falha na comunicação entre o membros do time           |  RN15 | Equipe com baixa comunicação e assim, baixo entendimento de atividades e processo |                            Projeto mal engajado                            |
|                        Greve Universitária                        |  RN16 |                           Paralisação do semestre letivo                          |                              Parada do projeto                             |

## 10.2 Riscos Positivos

|          Causa          | Risco |                       Descrição                      |                         Impacto                         |
|:-----------------------:|:-----:|:----------------------------------------------------:|:-------------------------------------------------------:|
| Produto bem estruturado |  RP01 | O sistema atende perfeitamente todas as necessidades |         Cliente desejar continuidade no projeto         |
|        Motivação        |  RP02 |            Alto rendimento dos integrantes           | Término adiantado de atividades proporcionando revisões |

# 11. Análise e Resposta aos Riscos

## 11.1 Riscos Negativos

| Risco | Probabilidade |   Impacto  |  Prioridade |                            Ação                            |
|:-----:|:-------------:|:----------:|:-----------:|:----------------------------------------------------------:|
|  RN01 |   Muito Alta  |    Médio   |  Muito Alta |                 Mitigar - estudo controlado                |
|  RN02 |   Muito Alta  |    Baixo   |  Muito Alta |                 Mitigar - estudo controlado                |
|  RN03 |   Muito Alta  |    Alto    |  Muito Alta |               Mitigar - técnicas de motivação              |
|  RN04 |   Muito Alta  |    Médio   |  Muito Alta |            Prevenir - estudar projetos parecidos           |
|  RN05 |      Alta     |    Alto    |    Médio    |                Mitigar - Separar atividades                |
|  RN06 |  Muito Baixa  | Muito Alto |  Muito Alta |                          Independe                         |
|  RN07 |      Alta     | Muito Alto |  Muito Alta |              Prevenir - planejar rigorosamente             |
|  RN08 |     Média     |    Alto    |    Média    |            Mitigar - definir tempos de trabalho            |
|  RN09 |   Muito Alta  | Muito Alto |  Muito Alta |              Prevenir - planejar rigorosamente             |
|  RN10 |     Baixa     | Muito Alto |  Muito Alta |             Prevenir - reuniões bem planejadas             |
|  RN11 |      Alta     | Muito Alto |    Média    |               Mitigar - técnicas de motivação              |
|  RN12 |      Alta     | Muito Alto |    Média    | Prevenir - procurar sempre ajudar membros com dificuldades |
|  RN13 |   Muito Alta  | Muito Alto |  Muito Alta |         Mitigar - realizar treinamentos em conjunto        |
|  RN14 |      Alta     | Muito Alto |  Muito Alta |            Mitigar - estudo continuo e rigoroso            |
|  RN15 |  Muito Baixa  |    Alto    |     Alto    |      Prevenir - plano de gerenciamento de comunicações     |
|  RN16 |  Muito Baixa  | Muito Alto | Muito Baixa |                        Independente                        |

## 11.2 Riscos Posistivos

| Risco | Probabilidade | Impacto | Prioridade |               Ação               |
|:-----:|:-------------:|:-------:|:----------:|:--------------------------------:|
|  RN01 |     Média     |   Alto  |    Alta    |   Maximizar - empenho de todos   |
|  RN02 |     Média     |   Alto  |    Média   | Explorar - técnicas de motivação | -->