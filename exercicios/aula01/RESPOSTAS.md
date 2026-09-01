
# Respostas — Aula 01
**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2
**Unidade de Aprendizagem 1:** Gerenciamento de Projetos de Software
**Entrega:** até a véspera da aula 02 · pull request `[Aula 01] Reisileny Reis`

## Parte A1 — Projeto e Operação
- a) Manter o site da prefeitura no ar: Operação (continuidade, não é temporário).
- b) Migrar o site da prefeitura para nova plataforma: Projeto (único e temporário).
- c) Atender chamados de suporte da secretaria: Operação (rotina contínua).
- d) Implantar sistema de chamados na secretaria → Projeto (único, com início e fim).
- e) Emitir mensalmente folha de pagamento: Operação (atividade recorrente).
- f) Substituir sistema da folha de pagamento: Projeto (único, temporário).
- g) Digitalizar 3.200 fichas de endereço: Projeto (atividade única, com fim definido).
- h) Conferir trimestralmente prestação de contas: Operação (atividade recorrente).

**A2 - Itens g e h:**

- g) Digitalizar fichas → depende se é único esforço (projeto) ou se há fichas novas sempre (operação).

- h) Conferir prestação de contas → se for atividade contínua (operação), mas se for uma auditoria única (projeto).
---

## Parte B — As causas do fracasso
**B1. Quatro causas e contramedidas:**

1. **Estimativas irreais**  
   - Manifestação: o prazo foi definido antes de existir informação suficiente para estimar.  
   - Contramedida: realizar uma fase de levantamento com cronograma provisório, consolidando o prazo apenas após informações reais.  
   - Verificação: cronogramas revisados e aprovados com base em dados levantados.  

2. **Escopo crescente sem controle**  
   - Manifestação: pedidos novos entram sem que prazo e custo sejam ajustados.  
   - Contramedida: implementar formulário oficial de solicitação de mudança, para ser registrada, avaliada e aprovada antes de incorporada.  
   - Verificação: todas as mudanças documentadas e aprovadas em atas ou backlog.  

3. **Comunicação deficiente**  
   - Manifestação: informação relevante não circula, ou circula tarde.  
   - Contramedida: adotar quadro Kanban digital (Trello, Planner), centralizando tarefas, status e responsáveis.  
   - Verificação: acompanhamento das tarefas em tempo real por todos os envolvidos.  

4. **Falta de comprometimento dos interessados**  
   - Manifestação: quem deveria participar não comparece às reuniões ou não acompanha o andamento.  
   - Contramedida: cronograma com presença obrigatória e registro de participação.  
   - Verificação: lista de presença e atas de reuniões.  

**B2. Texto (10–15 linhas):**  
É verdade que a maior parte das causas de fracasso em projetos de software não é técnica, mas sim ligada à gestão, comunicação e organização. Isso mostra que problemas como estimativas irreais, escopo crescente sem controle ou comunicação deficiente podem comprometer o andamento do projeto antes mesmo da implementação. Ainda assim, disciplinas técnicas como UML, arquitetura e padrões de projeto são fundamentais. Elas garantem que, uma vez superados os desafios de gestão, o sistema entregue seja sustentável, compreensível e evolutivo. UML ajuda a alinhar o entendimento entre equipe e usuários, arquitetura assegura escalabilidade e confiabilidade, e padrões de projeto oferecem soluções reutilizáveis para problemas recorrentes. Sem essas práticas, mesmo projetos bem geridos podem resultar em sistemas frágeis, caros de manter e difíceis de adaptar. Portanto, o curso de engenharia de software precisa equilibrar gestão e técnica: a gestão evita o fracasso inicial, e a técnica assegura a qualidade e longevidade do produto entregue. 

---

# Parte C — Requisitos mensuráveis
**C1. Reformulação:**

- a) Sistema fácil e intuitivo, que pelo menos **95% dos usuários o operem sem ajuda após treinamento**.  
  - Fonte da informação: **usuários finais da secretaria** 

- b) Relatórios gerados em até **20 segundos**.  
  - Fonte da informação: **secretaria de educação** 

- c) O sistema deve executar corretamente suas funções em pelo menos **99% das operações realizadas**, sem apresentar falhas ou perda de dados.  
  - Fonte da informação: **logs de operação e equipe de TI** 

- d) Sincronização funcional em áreas rurais com conexão instável, garantindo **100% de sincronização**.  
  - Fonte da informação: **escolas da zona rural**

**C2.**

Escolhendo o item **“O sistema deve ser fácil de usar pelas servidoras da secretaria”**:

Se o requisito permanecesse na formulação original, haveria interpretações diferentes. O desenvolvedor diria que o objetivo foi atingido porque considera a interface simples. As servidoras, porém, poderiam discordar, relatando dificuldades em realizar tarefas sem ajuda. A gestão ficaria sem critério objetivo para decidir, já que “fácil de usar” é subjetivo. A discussão terminaria sem consenso, pois cada parte teria sua própria percepção. Isso mostra a importância de transformar requisitos vagos em metas mensuráveis, como “95% das servidoras devem operar o sistema sem ajuda após treinamento”.

---

# Parte D — Atraso e estimativa

**D1.**

No terceiro mês do projeto Rota Escolar, a equipe informa que a etapa de levantamento de requisitos, estimada em seis semanas, levará dez.

**Explicações da equipe:**

a) *"Descobrimos que os endereços dos estudantes estão em fichas de papel; ninguém sabia disso."*  
- Classificação: **apareceu trabalho novo**.  
- Resposta da gestão: renegociar prazo e ajustar cronograma, já que surgiu uma atividade não prevista.  

b) *"As entrevistas estão rendendo menos do que esperávamos; achamos que uma reunião de duas horas resolveria cada escola, mas está levando duas reuniões."*  
- Classificação: **a estimativa estava errada**.  
- Resposta da gestão: revisar cronograma e corrigir estimativas para refletir a realidade.  

c) *"A servidora que conhece as regras entrou em férias por 20 dias e não havia substituta."*  
- Classificação: **ambígua**.  
   - Se as férias eram previsíveis e não foram consideradas, trata-se de **estimativa errada**.  
   - Se foram inesperadas ou não informadas, trata-se de **apareceu trabalho novo**.  
- Resposta da gestão: depende da análise, pois pode ser necessário renegociar prazo ou reforçar planejamento para prever ausências.  

**D2.**
Essa decisão pode agravar o atraso, pois incluir novos membros sem informações claras sobre o esforço necessário exige tempo de integração e adaptação, reduzindo a produtividade pois, em projetos de software, mais pessoas não significam mais rapidez. O ideal seria replanejar o cronograma e o escopo do projeto.
---


## E2 - Leitura crítica

- **Premissa crítica:** A adesão dos agentes ao uso do sistema. Se falsa, o aplicativo não seria utilizado e o projeto perderia sentido.  
- **Seção mais difícil:** Marcos previstos, pois definir prazos realistas depende de informações detalhadas sobre cronograma, disponibilidade da equipe e complexidade técnica, que ainda não domino totalmente.  
- **Pergunta ao patrocinador:** Existe orçamento previsto para treinamento contínuo dos agentes e suporte técnico após a implantação?  
---
# Parte F — Investigação
## Caso: Plataforma de processo eletrônico do TJ-SP

- **Projeto:** Desenvolvimento de uma nova plataforma de processo eletrônico para o Tribunal de Justiça de São Paulo (TJ-SP), com migração da infraestrutura para a nuvem da Microsoft.  
- **Valor e prazo previstos:** Contrato assinado em fevereiro de 2019, no valor de **R$ 1,32 bilhão**, com execução prevista em **5 anos**.  
- **Desfecho:** Um dia após a assinatura, o **CNJ suspendeu o contrato** por irregularidades (dispensa de licitação, risco de dados sigilosos em servidor estrangeiro e falta de aprovação prévia). Em junho de 2019, o CNJ proibiu a execução e, em maio de 2020, o TJ-SP rescindiu formalmente o acordo. O tribunal manteve os sistemas existentes (PJe, e-SAJ) e continuou usando apenas ferramentas da Microsoft como o Teams.  
- **Causas recorrentes identificadas:**  
  - **Estimativas irreais:** planejamento de grande porte sem viabilidade jurídica.  
  - **Escopo mal definido:** migração ampla sem clareza sobre segurança de dados.  
  - **Comunicação deficiente:** ausência de aprovação prévia e transparência.  
  - **Falta de comprometimento dos interessados:** CNJ não envolvido desde o início.  
- **Fonte:** https://g1.globo.com/sp/sao-paulo/noticia/2019/06/25/cnj-proibe-tj-sp-de-executar-contrato-de-r-132-bilhao-com-a-microsoft.ghtml
