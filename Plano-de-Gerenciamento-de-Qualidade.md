# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 06/04/2017 |  1.0   |  Estrutura de Tópicos e definição da Metodologia   | Júlio Xavier |
| 13/04/2017 | 1.0 | Atualização e introdução sobre PSM | Júlio Xavier |

----

# Índice

[1. Metodologia](#1-metodologia)

[2. GQM](#2-gqm)

[3. Inspeção e Validação dos Artefatos](#3-inspeção-e-validação-dos-artefatos)

[4. Métricas de código](#4-métricas-de-código)

[5. Ferramentas](#5-ferramentas)

[6. Referências](#6-referências)


# 1. Metodologia

<p align="justify">&emsp;&emsp; É necessário para a realização do monitoramento e controle de qualidade a coleta de dados relevantes e alinhados à realidade do projeto, possibilitando que os gerentes tracem estratégias e tomem ações para manter o projeto dentro do tempo, custo e escopo planejados. </p>
<p align="justify">&emsp;&emsp; Segundo Mills, um melhor uso de <i>métricas de software</i> contribui diretamente para uma gerência de processos mais eficaz, que por sua vez, auxilia na melhoria das estimativas de prazo e custo, qualidade do software e produtividade.  </p>
<p align="justify">&emsp;&emsp; As métricas de software proporcionam uma maneira quantitativa de avaliar a qualidade dos atributos internos do produto, possibilitando avaliar a qualidade antes que ele seja criado. As métricas proporcionam as informações necessárias para criar requisitos eficazes e modelos de projeto, código sólido e testes completos. (Pressman, 2011) </p>
<p align="justify">&emsp;&emsp;  Para ser útil na prática, uma métrica de software deve ser simples e computável, persuasiva, consistente e objetiva. Ela deve ser independente da linguagem de programação e fornecer um retorno eficaz. (Pressman, 2011) </p>
<p align="justify">&emsp;&emsp;   </p>

# 2. PSM

<p align="justify">&emsp;&emsp; Practical Software and Systems Measurement (PSM) é uma abordagem que surgiu a partir de uma iniciativa do Departamento da Defesa norte-americano, é destinada aos gerentes de projetos de software e utilizada para o gerenciamento a partir de fatos. Tem como alvo especificar uma série de práticas, ferramentas e serviços. </p>
<p align="justify">&emsp;&emsp; Segundo Barry Boehm, o PSM é baseado em décadas de experiência de dezenas de organizações, no aprendizado da melhor forma de implementação de um programa de medição de software. Seus princípios e práticas tem sido usados, com sucesso, em uma ampla variedade de projetos com ênfase em software. </p>
<p align="justify">&emsp;&emsp; O PSM é um guia de implementação para ISO/IEC 15939 e Medição e Análise nos níveis 2/3 da CMMI. </p>


# 3. Métricas de código
	
<p align="justify">&emsp;&emsp;   Com base nas medidas sugeridas pelo PSM, foram listados indicadores que serão medidos no projeto, apresentados na Tabela 1. </p>

| Objetivo               | Categoria                          | Indicadores                                  |
|------------------------|------------------------------------|----------------------------------------------|
| Qualidade do produto   | Com relação às funcionalidades     | 1. Defeitos 2. Código duplicado              |
|                        | Suportabilidade e manutenibilidade | 3. Complexidade ciclomática                  |
|                        | Portabilidade                      | 4. Aderência a padrões                       |
|                        | Eficiência                         | 5. Tempo 6. Desempenho técnico               |
|                        | Dependência e confiabilidade       | 7. Bugs 8. Public API 9. Cobertura de código |
|                        | Documentação                       | 10. Linhas comentadas                        |
| Desempenho de processo | Eficiência                         | 11. Produtividade                            |
|                        | Efetividade                        | 12. Retrabalho                               |

# 3. Inspeção e Validação dos Artefatos
<p align="justify">&emsp;&emsp;</p>


# 4. Métricas
	


# 5. Ferramentas

## 4.1 SonarQube 
<p align="justify">&emsp;&emsp; SonarQube é uma plataforma <i>open-source</i> utilizada para gerenciar a qualidade do código-fonte, possibilitando um grande número de métricas de software, e ainda apontando uma série possível de <i>bugs</i>.</p>



# 6. Referências

https://umovme.cc/2013/09/02/analise-de-codigo-utilizando-sonarqube/