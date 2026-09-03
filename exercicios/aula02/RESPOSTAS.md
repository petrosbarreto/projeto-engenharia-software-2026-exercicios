# Aula 02 — Escopo, EAP e Controle de Mudanças

## Parte A — Escopo do produto e escopo do projeto

### A1 — Classificação dos itens

| Item                                               | Classificação     | Justificativa                                                                                              |
| -------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------- |
| a) Tela de registro de empréstimo                  | Escopo do produto | É uma funcionalidade que fará parte do sistema entregue.                                                   |
| b) Migração dos 12.000 títulos do sistema antigo   | Escopo do projeto | É um trabalho necessário para colocar o sistema em funcionamento, mas não é uma funcionalidade do produto. |
| c) Compra de leitores de código de barras          | Escopo do projeto | É uma aquisição necessária para a implantação, não uma funcionalidade do software.                         |
| d) Treinamento das 3 servidoras                    | Escopo do projeto | É uma atividade de implantação e preparação dos usuários.                                                  |
| e) Relatório de obras em atraso                    | Escopo do produto | É uma funcionalidade que o sistema deverá oferecer.                                                        |
| f) Manutenção do sistema no ano seguinte à entrega | Exclusão          | O projeto termina com a entrega e não inclui manutenção após o período contratado.                         |
| g) Etiquetagem física dos 12.000 exemplares        | Exclusão          | A atividade física de etiquetagem não faz parte da entrega do sistema.                                     |
| h) Cálculo de multa por atraso                     | Escopo do produto | É uma regra de negócio que deverá ser implementada no sistema.                                             |
| i) Contratação de uma quarta servidora             | Exclusão          | A contratação de pessoal não faz parte do desenvolvimento ou implantação do sistema.                       |
| j) Backup automatizado da base                     | Escopo do produto | É um recurso técnico que deverá fazer parte da solução.                                                    |

### A2 — Decisões pendentes

**1. Compra dos leitores de código de barras**

A decisão pendente é definir se os leitores serão adquiridos pelo projeto ou se a biblioteca já possui equipamentos compatíveis.

**Responsável pela decisão:** coordenação da biblioteca/patrocinador do projeto.

**2. Etiquetagem física dos exemplares**

A decisão pendente é definir quem será responsável pela etiquetagem dos 12.000 exemplares: a equipe do projeto ou os servidores da biblioteca.

**Responsável pela decisão:** coordenação da biblioteca/patrocinador do projeto.

## Parte C3 — Verificação da EAP

### Teste 1 — Responsável por cada pacote de trabalho

A EAP foi verificada para garantir que cada pacote de trabalho possui um responsável definido. Os responsáveis estão registrados no dicionário da EAP para os quatro pacotes selecionados. Para os demais pacotes, a responsabilidade pode ser atribuída conforme a função de cada integrante da equipe durante a execução do projeto.

**Resultado:** O teste foi considerado atendido, pois cada pacote pode ser associado a um responsável pela execução e acompanhamento.

### Teste 2 — Verificação concreta da conclusão

A EAP também foi verificada para garantir que cada pacote de trabalho possui uma forma objetiva de confirmar sua conclusão. Os critérios de conclusão estão definidos no dicionário da EAP e permitem verificar se a entrega foi realizada.

**Resultado:** O teste foi considerado atendido, pois os pacotes possuem critérios verificáveis, como execução de testes, validação dos dados migrados, realização do treinamento e aceite do sistema.

### Correções realizadas

Não foram necessárias correções estruturais na EAP após a aplicação dos dois testes, pois os pacotes foram definidos de forma verificável e os responsáveis e critérios de conclusão foram previstos no planejamento.

## Parte D — Escopo crescente

### D1 — Horas adicionais e duração

Os pedidos adicionais aprovados durante o projeto totalizaram:

| Semana    | Mudança                                          |   Horas |
| --------- | ------------------------------------------------ | ------: |
| 3         | Campo de observação no cadastro de exemplar      |      3h |
| 5         | Exportar lista de empréstimos para Excel         |     10h |
| 7         | Filtro por área de conhecimento                  |     14h |
| 9         | Etiqueta de lombada com logo da instituição      |      8h |
| 11        | Histórico de empréstimos anteriores do usuário   |     22h |
| 13        | Aviso por e-mail três dias antes do vencimento   |     26h |
| 16        | Relatório de obras mais emprestadas por semestre |     12h |
| **Total** |                                                  | **95h** |

Considerando 30 horas efetivas de trabalho por semana, as 95 horas correspondem a aproximadamente **3,17 semanas**, ou cerca de **3 semanas e 1 dia** de trabalho de uma pessoa.

### D2 — Por que o conjunto das mudanças causou problema

Cada mudança isoladamente parecia pequena e, por isso, era fácil aprová-la rapidamente. Porém, o problema surgiu pelo efeito acumulado das alterações. Ao longo do projeto, as novas funcionalidades consumiram horas que não estavam previstas no planejamento original. Além disso, algumas mudanças exigiram alterações em funcionalidades já desenvolvidas e novos testes. Como as solicitações foram aprovadas individualmente, não houve uma visão imediata do impacto total no prazo. Quando a coordenação questionou o atraso na semana 18, o conjunto das mudanças já representava 95 horas adicionais de trabalho. Portanto, o principal problema foi a falta de análise acumulada do impacto das mudanças no escopo.

### D3 — Registro das mudanças

| ID  | Semana | Mudança                                          | Esforço | Situação |
| --- | -----: | ------------------------------------------------ | ------: | -------- |
| M01 |      3 | Campo de observação no cadastro de exemplar      |      3h | Aprovada |
| M02 |      5 | Exportação da lista de empréstimos para Excel    |     10h | Aprovada |
| M03 |      7 | Filtro por área de conhecimento                  |     14h | Aprovada |
| M04 |      9 | Etiqueta de lombada com logo da instituição      |      8h | Aprovada |
| M05 |     11 | Histórico de empréstimos anteriores do usuário   |     22h | Aprovada |
| M06 |     13 | Aviso por e-mail três dias antes do vencimento   |     26h | Aprovada |
| M07 |     16 | Relatório de obras mais emprestadas por semestre |     12h | Aprovada |

Na conversa da semana 18, a coordenação questionou o atraso porque cada mudança havia sido aprovada separadamente e parecia pequena no momento da decisão. O registro de mudanças permite visualizar o impacto acumulado de **95 horas**, mostrando que o atraso não foi causado por uma única solicitação, mas pelo crescimento gradual do escopo.

## Parte E — Solicitação de Mudança (Change Request)

### E1 — Solicitação de mudança

**Data:** 02/09/2026

**Solicitante:** Coordenação da Pós-Graduação

**Descrição da mudança:**
Solicita-se que o sistema da Biblioteca do Campus também permita controlar empréstimos entre a biblioteca do campus e outras instituições. A funcionalidade deverá permitir registrar as instituições envolvidas, prazos próprios de empréstimo e devolução e regras específicas para cada empréstimo interbibliotecário.

**Justificativa:**
A mudança tem como objetivo ampliar o controle do acervo compartilhado e organizar empréstimos realizados com outras instituições, reduzindo o controle manual dessas operações.

**Item de escopo afetado:**
I3 — Registro de empréstimos e devoluções.

### Análise de impacto

| Dimensão            | Impacto                                                                                                                      |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Esforço             | Alto, pois será necessário criar novas funcionalidades, regras e testes.                                                     |
| Prazo               | O prazo original deverá ser ampliado para permitir análise, desenvolvimento e testes da nova funcionalidade.                 |
| Custo               | Haverá aumento do custo devido às horas adicionais de desenvolvimento, testes e implantação.                                 |
| Outros itens        | Poderá afetar cadastro de instituições, regras de empréstimo, relatórios e documentação do sistema.                          |
| Riscos introduzidos | Podem surgir erros no controle de prazos e regras diferentes entre instituições, além de aumento da complexidade do sistema. |
| Requisitos afetados | Os requisitos relacionados a empréstimos e devoluções precisarão ser revisados e novos requisitos deverão ser definidos.     |

### Recomendação da equipe

A equipe recomenda **não incorporar a mudança ao escopo atual sem uma revisão formal do projeto**, pois ela possui impacto significativo no esforço, prazo, custo, requisitos e riscos. Recomenda-se registrar a solicitação e realizar uma nova estimativa antes de decidir pela sua inclusão.

### E2 — Responsável pela decisão

A decisão deve ser tomada pelo **patrocinador do projeto em conjunto com a coordenação responsável pela biblioteca**, pois a mudança altera uma funcionalidade importante do produto e pode exigir alteração do prazo, orçamento e escopo originalmente aprovado.

Como a solicitação amplia significativamente o escopo original, recomenda-se também reavaliar o termo de abertura e os compromissos do projeto antes da aprovação.

## Parte F — Investigação

Foi analisado o projeto **Infraestrutura de Dados Geoespaciais da Secretaria do Patrimônio da União (SPU)**, disponível em documento oficial do Governo Federal. O projeto apresenta uma Estrutura Analítica do Projeto (EAP) com diferentes níveis de decomposição. Entre as principais entregas estão planejamento, infraestrutura, banco de dados geoespacial, geosserviços, visualizador, administração dos dados espaciais, conversão cartográfica e integração com sistemas da SPU. A EAP também apresenta itens de infraestrutura, aquisições, treinamento e apoio administrativo, mostrando que o projeto não é composto apenas por desenvolvimento de software. Há também atividades relacionadas à conversão e preparação de bases de dados, além da integração com sistemas existentes. O documento demonstra a utilização da EAP para organizar e dividir o trabalho do projeto em componentes menores e gerenciáveis. Um dos pontos mais complexos é a grande quantidade de componentes técnicos e a necessidade de integração entre diferentes partes da solução. A estrutura pode ser consultada no documento oficial da SPU.

**Fonte:** Plano de Projeto da Infraestrutura de Dados Geoespaciais da SPU — Governo Federal.
**Link:** https://www.gov.br/economia/pt-br/assuntos/patrimonio-da-uniao/arquivos-anteriores-privados/programa-de-modernizacao/linha-do-tempo/arquivos-e-publicacoes/plano-de-projeto-da-infraestrutura-de-dados-geoespaciais-da-spu.pdf
