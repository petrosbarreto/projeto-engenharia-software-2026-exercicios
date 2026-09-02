# Lista 02 — Escopo, EAP e controle de mudanças

**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2
**Unidade de Aprendizagem 1:** Gerenciamento de Projetos de Software
**Aluno:** Lázaro Alves Pereira da Silva

---

## Parte A — Escopo do produto e escopo do projeto (15 pontos)

**A1 (10 pontos).** Classifique cada item como escopo do **produto**, escopo do
**projeto**, ou item que deveria ser **exclusão**. Justifique em uma linha cada.

| | Item (caso da biblioteca) |
|---|---|
| a | Tela de registro de empréstimo | Escopo do produto | É uma funcionalidade nativa do software que será desenvolvida para entregar valor final ao usuário. |
| b | Migração dos 12.000 títulos do sistema antigo | Escopo do projeto | Representa um esforço de trabalho operacional/técnico necessário para a implantação do sistema. |
| c | Compra de leitores de código de barras | Exclusão | Trata-se de aquisição de hardware físico. |
| d | Treinamento das 3 servidoras | Escopo do projeto | É uma atividade de capacitação e transição operacional conduzida pela equipe. |
| e | Relatório de obras em atraso | Escopo do produto | Funcionalidade analítica integrada ao software para apoiar a gestão. |
| f | Manutenção do sistema no ano seguinte à entrega | Exclusão | Serviço contínuo pós-garantia que requer contrato de suporte separado, fora do escopo inicial de desenvolvimento. |
| g | Etiquetagem física dos 12.000 exemplares | Exclusão | Trabalho manual de manuseio do acervo de responsabilidade exclusiva dos funcionários da biblioteca. |
| h | Cálculo de multa por atraso | Escopo do produto | Regra de negócio automatizada incorporada diretamente na lógica do sistema. |
| i | Contratação de uma quarta servidora | Exclusão | Ato administrativo de gestão de recursos humanos da instituição, totalmente externo ao projeto de TI. |
| j | Backup automatizado da base | Escopo do produto | Requisito não-funcional de confiabilidade e arquitetura implementado como recurso técnico do sistema. |

**A2 (5 pontos).** Dois itens da lista dependem de uma decisão que ainda não foi
tomada. Identifique quais, diga qual é a decisão pendente em cada caso e de quem
é a decisão.

**Item (c) — Compra de leitores de código de barras:**
   * **Decisão pendente:** Definir se a instituição possui verba e suprimentos próprios para adquirir os leitores ou se o sistema deve operar exclusivamente via digitação manual de códigos.
   * **Responsável:** Gestor Administrativo da Instituição.

   2. **Item (i) — Contratação de uma quarta servidora:**
   * **Decisão pendente:** Avaliar se o quadro atual de três servidoras é suficiente para absorver a nova rotina ou se será aberto a contratação temporária para reforço de equipe.
   * **Responsável:** Departamento de Recursos Humanos (RH).

---

## Parte B — Declaração de escopo (25 pontos)

*(B1 — declaração completa em `declaracao-escopo.md`)*

**B2 (5 pontos).** Escolha **uma** das suas exclusões e escreva o diálogo de
quatro a seis linhas que aconteceria no terceiro mês do projeto se ela **não**
estivesse registrada. Depois escreva o mesmo diálogo com ela registrada.

O objetivo é demonstrar a diferença entre disputa e decisão, e não produzir
literatura.

Exclusão escolhida: **E2 — Aquisição de leitores de código de barras e demais equipamentos físicos**.

**Sem a exclusão registrada (mês 3 do projeto):**

> **Servidora:** "Por que ainda estamos digitando o código de barras manualmente? Achei que o sistema viria com os leitores."
> **Coordenadora:** "Eu também pensei que isso estivesse incluído no projeto, já que era pra modernizar tudo."
> **Gerente do Projeto:** "Não temos orçamento previsto pra isso no projeto de software — isso é hardware."
> **Coordenadora:** "Mas ninguém me disse isso antes! Agora o cronograma vai atrasar até resolvermos essa compra."
> **Gerente do Projeto:** "Vou verificar com a Direção se dá pra remanejar verba, mas isso pode levar semanas."

**Com a exclusão registrada:**

> **Servidora:** "Vou continuar digitando o código manualmente por enquanto, certo?"
> **Gerente do Projeto:** "Sim — conforme a declaração de escopo, a aquisição de leitores está na exclusão E2. É um processo de compra separado, da TI/Patrimônio."
> **Coordenadora:** "Certo, já sabíamos disso desde o início. Vou acionar o processo de compra agora, sem impacto no cronograma do software."
> **Gerente do Projeto:** "Perfeito. O sistema já está preparado para receber o leitor quando ele chegar, sem necessidade de retrabalho."

A diferença não é de tom, mas de natureza: no primeiro diálogo há uma disputa sobre um fato (o que foi ou não combinado); no segundo há apenas a execução de uma decisão já tomada e registrada.

---

## Parte C — EAP e dicionário (30 pontos)

*(C1 e C2 completos em `eap.md` e `eap.puml`)*

**C3 (4 pontos).** Verifique sua própria EAP contra os dois testes da seção 4 da
aula, e relate o resultado:

- para cada pacote, é possível nomear **uma** pessoa responsável?
- para cada pacote, é possível verificar, olhando algo concreto, se terminou?

Se algum pacote falhar em um dos testes, corrija a EAP e explique o que mudou.

**Teste 1 — é possível nomear uma pessoa responsável para cada pacote?**

Sim, com um ajuste. Na primeira versão, o pacote 1.6.1 ("Extração e mapeamento da base de 2009") estava atribuído genericamente a "Equipe de TI" — um time inteiro, não uma pessoa. Isso falha no teste: ninguém especificamente responde se o mapeamento não avança. 

**Correção:** o campo "responsável" de todos os pacotes de desenvolvimento foi revisado para apontar para um papel nomeável dentro da equipe de TI (ex.: "Desenvolvedor(a) responsável pela migração de dados", "Desenvolvedor(a) responsável pelo módulo de circulação"), e não apenas para o departamento. O dicionário em `eap.md` já reflete responsáveis nomeáveis (ex.: "Setor de Patrimônio" para 1.7.1 é aceitável porque, nesse contexto institucional, é um setor com um responsável único e formal — diferente de "Equipe de TI", que é um grupo de pessoas com atribuições sobrepostas).

**Teste 2 — é possível verificar, olhando algo concreto, se o pacote terminou?**
Sim, para todos os 25 pacotes. Cada um tem um artefato de conclusão observável: um script executado com log, uma tela aprovada em ata, uma planilha de conferência assinada, um backup restaurado com checksum validado, um certificado de treinamento, etc. Nenhum pacote ficou definido apenas como "avançar o desenvolvimento" ou "apoiar a migração" — verbos que não têm um critério de pronto verificável.

**Resultado:** a EAP passa nos dois testes após a correção acima.

---

## Parte D — Escopo crescente (15 pontos)

O histórico abaixo é de um projeto real de sistema de biblioteca, com prazo
original de seis meses.

| Semana | Pedido | Aprovado? | Esforço |
|---|---|---|---|
| 3 | Campo de observação no cadastro de exemplar | sim, na hora | 3 h |
| 5 | Exportar a lista de empréstimos em Excel | sim, na hora | 10 h |
| 7 | Filtro por área do conhecimento na busca | sim, na hora | 14 h |
| 9 | Etiqueta de lombada com o logo da instituição | sim, na hora | 8 h |
| 11 | Histórico de empréstimos anteriores do usuário | sim, na hora | 22 h |
| 13 | Aviso por e-mail três dias antes do vencimento | sim, na hora | 26 h |
| 16 | Relatório de obras mais emprestadas por semestre | sim, na hora | 12 h |

Na semana 18, a coordenação questionou o atraso do projeto.

**D1 (6 pontos).** Calcule o total de horas de trabalho não previsto e converta
em semanas de uma pessoa, considerando 30 horas úteis semanais de trabalho
efetivo em desenvolvimento. Apresente o cálculo.

* **Total de horas acumuladas:** 3h + 10h + 14h + 8h + 22h + 26h + 12h = **95 horas**.
* **Conversão em semanas de uma pessoa (30h semanais):** 
 **95h ÷ 30h/semana ≈ 3,17 semanas** — pouco mais de **3 semanas** de trabalho de uma pessoa (aproximadamente 3 semanas e 1 dia útil) que não estava no plano original de 6 meses.

**D2 (5 pontos).** Nenhum dos sete pedidos era absurdo, e nenhum isoladamente
justificaria renegociar o prazo. Explique, em 8 a 12 linhas, por que a soma
produziu um problema que nenhuma parcela produzia.

Cada pedido, isoladamente, era pequeno diante de um projeto de 6 meses: 3 horas não movem um cronograma, nem 26. É exatamente por isso que cada um, sozinho, passou no teste implícito de "isso não vai atrasar nada" — e passou mesmo, individualmente. O problema não está em nenhuma decisão específica, mas na estrutura do processo de decisão: aprovar "na hora", sem registro formal, sem folga, sem comparação com o total acumulado. Sem um registro de mudanças, ninguém em nenhum momento das 16 semanas via o número 95 — via apenas "mais um pedido pequeno" a cada duas semanas, em média. É a diferença entre um erro de julgamento e uma falha de visibilidade: a soma das 95 horas nunca existiu como informação disponível para alguém decidir se valia a pena continuar aprovando. A tendência de crescimento também não era detectável nos dados fragmentados — cada solicitação chegava como evento isolado, não como ponto de uma série que se acelerava (de 3h na semana 3 para 26h na semana 13). Quando a coordenação finalmente percebeu o atraso, na semana 18, ela via apenas o sintoma (o prazo perdido), sem o histórico que explicasse a causa, o que transforma uma conversa técnica sobre replanejamento em uma disputa sobre quem errou.

**D3 (4 pontos).** Escreva o registro de mudanças que a equipe deveria ter
mantido — uma tabela com as sete linhas — e descreva como a conversa da semana 18
teria sido diferente com esse documento na mesa.

| Semana | Solicitante | Descrição | Esforço | Aprovado por |
|---|---|---|---|---|
| 3 | Servidoras | Campo de observação no cadastro de exemplar | 3h | Gerente do Projeto |
| 5 | Coordenação | Exportar lista de empréstimos em Excel | 10h | Gerente do Projeto |
| 7 | Servidoras | Filtro por área do conhecimento na busca | 14h | Gerente do Projeto |
| 9 | Coordenação | Etiqueta de lombada com logo da instituição | 8h | Gerente do Projeto |
| 11 | Servidoras | Histórico de empréstimos anteriores do usuário | 22h | Gerente do Projeto |
| 13 | Coordenação | Aviso por e-mail 3 dias antes do vencimento | 26h | Gerente do Projeto |
| 16 | Direção | Relatório de obras mais emprestadas por semestre | 12h | Gerente do Projeto |

Com esse documento sobre a mesa, a conversa da semana 18 teria sido diferente de duas formas. Primeiro, ela provavelmente não aconteceria na semana 18 — a coluna de esforço acumulado já teria disparado um alerta muito antes (por exemplo, na semana 11, ao ultrapassar três semanas de trabalho não planejado), permitindo renegociar o prazo de forma proativa, com tempo de reação. Segundo, mesmo que a conversa acontecesse apenas na semana 18, ela deixaria de ser uma disputa sobre "por que atrasou" — sem dados, cada lado tende a minimizar sua contribuição individual — para ser uma decisão informada sobre o que fazer com um número concreto e indiscutível: 95 horas, aproximadamente 3 semanas, de trabalho aprovado fora do plano original.

---

## Parte E — Solicitação de mudança (15 pontos)

**E1 (12 pontos).** Preencha uma solicitação de mudança completa, no formato da
seção 8.1 da aula, para o pedido abaixo, adaptado ao seu caso.

**Caso da biblioteca:** a coordenação de pós-graduação pede que o sistema
controle também o empréstimo entre bibliotecas de outras instituições, com prazo
e regras próprias.

**Caso dos agentes de saúde:** a secretaria pede que o aplicativo também registre
a aferição de pressão arterial e glicemia durante a visita, com histórico por
domicílio.

O formulário precisa conter: data, solicitante, descrição, justificativa, item de
escopo afetado, e a análise de impacto com as seis dimensões — esforço, prazo,
custo, outros itens, riscos introduzidos e requisitos afetados.

Termine com a recomendação da equipe.

| Campo | Conteúdo |
|---|---|
| **Data** | 03 de novembro de 2026 |
| **Solicitante** | Coordenação de Pós-Graduação |
| **Descrição** | Incluir módulo de empréstimo entre bibliotecas (EEB): permitir que estudantes de pós-graduação solicitem obras de bibliotecas de outras instituições parceiras, com prazo de devolução e regras de multa próprios, distintos dos praticados no empréstimo interno |
| **Justificativa** | O acervo próprio de 12.000 títulos não cobre a demanda de pesquisa avançada da pós-graduação. Convênios de EEB são prática comum entre bibliotecas universitárias e ampliariam o acesso dos pesquisadores sem exigir aquisição de novos títulos |
| **Item de escopo afetado** | Novo. Relacionado a I2/1.4 Módulo de Circulação — hoje modelado com um único conjunto de regras de prazo e multa |

**Análise de impacto (preenchida pela equipe)**

| Dimensão | Impacto |
|---|---|
| Esforço | 60–80h adicionais: modelagem de um segundo conjunto de regras de prazo/multa, cadastro de instituições parceiras, e adaptação das telas de circulação para diferenciar empréstimo interno de EEB |
| Prazo | Impacto direto no marco de Go-Live (01/12/2026). O módulo de circulação (1.4) já está no caminho crítico, sem folga suficiente para absorver o esforço adicional sem deslocar a entrega |
| Custo | Depende do modelo de contratação da equipe de TI; se for equipe interna já alocada, o custo principal é de oportunidade (atraso de outras entregas), não financeiro direto |
| Outros itens | Exige revisão do critério de aceitação AC1 (tempo de atendimento no balcão): uma transação de EEB tende a ser mais lenta que uma renovação simples, e misturar as duas na métrica distorceria o indicador |
| Riscos introduzidos | Dependência de acordos formais com outras instituições, fora do controle da universidade. Risco de o sistema ficar pronto sem que os convênios de EEB estejam assinados, entregando uma funcionalidade sem uso real na data do go-live |
| Requisitos afetados | Regras de negócio do módulo de circulação (prazo e multa, hoje únicos, passam a ser paramétricos por tipo de empréstimo); requisito novo de cadastro de instituições parceiras |

**Recomendação da equipe:** postergar a solicitação para uma segunda fase do projeto, após o go-live de 01/12/2026, tratando-a como um mini-projeto próprio — dado que ela introduz uma dimensão de negócio nova (parcerias interinstitucionais), e não apenas uma funcionalidade adicional ao módulo existente.

**E2 (3 pontos).** Indique **quem** deve decidir essa solicitação, justificando
com a tabela de autoridade da seção 8 da aula. Se a sua análise indicar que a
decisão exige reavaliar o termo de abertura, explique por quê.

| Tipo de mudança | Decide |
|---|---|
| Não altera prazo, custo nem outros itens | Gerente do projeto |
| Altera prazo ou custo dentro de uma margem acordada | Gerente, com registro |
| Altera prazo, custo ou remove item de escopo | Patrocinador |
| Altera o objetivo do projeto | Patrocinador, com reavaliação do termo de abertura |

A SM-001 já se enquadra, no mínimo, na terceira linha: a análise de impacto mostra alteração de prazo (o marco de Go-Live, sem folga no caminho crítico do módulo de circulação) e adição de um item de escopo inteiro, não uma remoção — o que por si só tira a decisão das mãos do Gerente do Projeto e a coloca com o **Patrocinador (Direção-Geral do Campus)**.

Mas a análise indica que ela vai além disso, alcançando a quarta linha. O termo de abertura lista como usuários finais apenas "as 3 servidoras da biblioteca, 4.000 estudantes... e corpo docente" — um universo interno ao campus. O EEB introduz um objetivo que esse termo nunca contemplou: interoperar com bibliotecas de outras instituições, com convênios, prazos e regras que a universidade não controla sozinha. Isso não é um ajuste de "como" entregar o que já foi combinado; é uma mudança no "o quê" o projeto se propõe a fazer, alcançando um grupo de stakeholders externos ao termo original. Por isso, quem decide é o Patrocinador, e a decisão deveria vir acompanhada de uma **reavaliação formal do termo de abertura** — não apenas da declaração de escopo — antes de a SM-001 ser aprovada ou rejeitada.

---

## Parte F — Investigação (sem pontos, obrigatória)

A ausência desta parte reduz a nota da lista em 10 pontos.

Procure uma **EAP real** de um projeto público brasileiro. Editais de licitação de
sistemas, termos de referência e planos de trabalho de contratos de TI
frequentemente contêm uma, sob o nome de "estrutura analítica", "plano de
trabalho" ou "cronograma físico-financeiro". Portais de transparência municipais
e estaduais são boas fontes.

Escreva de 8 a 12 linhas informando:

- de que projeto se trata e onde o documento foi encontrado, com link;
- a decomposição é por entregas ou por fases?
- há itens que não são software — treinamento, migração, documentação?
- a gerência do projeto aparece?
- qual o maior problema que você identifica nessa EAP?

Se não encontrar nenhuma, relate o que procurou e onde. A dificuldade de
encontrar já é um achado.

Encontrei uma **Estrutura Analítica do Projeto (EAP)** real no Plano de Trabalho (P0) da consultoria PSP HUB para a Prefeitura de Porto Velho/RO, referente ao Estudo de Viabilidade Técnica, Econômica e Ambiental (EVTEA) para a concessão dos serviços cemiteriais do município. O documento está publicado no site oficial da Prefeitura: <https://cgp.portovelho.ro.gov.br/uploads/editor/files/PLANO%20DE%20TRABALHO.pdf>.

A decomposição é declaradamente **por entregas** — a EAP organiza os produtos (P0 a P11, cada um um relatório técnico concreto e aceitável formalmente) dentro de cinco "dimensões" — mas essas dimensões (Planejamento, Diagnóstico, Estudos de Viabilidade, Controle/Validação, Licitação) correspondem, na prática, às fases cronológicas do projeto, o que aproxima a estrutura de um ciclo de vida disfarçado de EAP: cada dimensão só começa quando a anterior termina, e o encadeamento é sequencial e não paralelo. Ainda assim, cada nó folha (P0 a P11) é um produto nomeável e verificável — um relatório específico, com critério de aceite formal em até 5 dias — o que evita o defeito mais grave de EAPs por fase.

Há itens que não são software: o projeto inteiro é de natureza consultiva (estudos, visitas técnicas, entrevistas, apoio jurídico e institucional), sem nenhum entregável de TI. A gerência do projeto aparece de forma explícita: há uma equipe nomeada de "Gerenciamento do Projeto (PMO)", com pessoas identificadas, responsável pelo cronograma e pela integração entre frentes.

O maior problema que identifico é justamente essa mistura entre fase e entrega: como as "dimensões" da EAP coincidem com etapas temporais obrigatórias (não se pode entregar P5, econômico-financeiro, antes de P2 e P3, dos quais depende), a estrutura funciona mais como um cronograma disfarçado de EAP do que como uma decomposição de escopo independente de sequência — o próprio risco que a observação da Parte C1 desta lista alerta para evitar.
