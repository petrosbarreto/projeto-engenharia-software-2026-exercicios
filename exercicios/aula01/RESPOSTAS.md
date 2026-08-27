# Lista 01 — Projeto de Software: definição, fracasso e iniciação

**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2  
**Unidade de Aprendizagem 1:** Projeto e Engenharia de Software
**Aluno(a):** Gabriel Geraldo Salgado dos Anjos

---

## Parte A — Projeto e operação

### A1 (8 pontos)

#### a) Manter o site da prefeitura no ar

**Classificação:** Operação.

**Critério decisivo:** Temporariedade.

**Justificativa:** Manter o site da prefeitura funcionando é uma atividade contínua e recorrente. Não existe uma data específica para seu encerramento, pois a atividade faz parte da rotina de funcionamento da prefeitura.

#### b) Migrar o site da prefeitura para uma nova plataforma

**Classificação:** Projeto.

**Critério decisivo:** Temporariedade.

**Justificativa:** A migração possui início e fim definidos e tem como finalidade realizar uma mudança específica: transferir o site para uma nova plataforma.

#### c) Atender os chamados de suporte da secretaria de educação

**Classificação:** Operação.

**Critério decisivo:** Temporariedade.

**Justificativa:** O atendimento de chamados é uma atividade contínua do suporte de tecnologia. Novos chamados podem surgir continuamente, portanto não há um encerramento previamente definido para essa atividade.

#### d) Implantar um sistema de chamados na secretaria

**Classificação:** Projeto.

**Critério decisivo:** Temporariedade.

**Justificativa:** A implantação do sistema é um esforço temporário realizado para produzir uma mudança específica na secretaria. Após a implantação, o projeto termina e o uso do sistema passa a fazer parte da operação.

#### e) Emitir mensalmente a folha de pagamento dos servidores

**Classificação:** Operação.

**Critério decisivo:** Temporariedade.

**Justificativa:** A emissão da folha de pagamento ocorre de maneira recorrente, todos os meses, como parte das atividades normais da organização. Portanto, é uma operação contínua.

#### f) Substituir o sistema que emite a folha de pagamento

**Classificação:** Projeto.

**Critério decisivo:** Temporariedade.

**Justificativa:** A substituição do sistema representa uma mudança específica e temporária. O trabalho começa para realizar a substituição e termina quando o novo sistema estiver implantado e o antigo puder ser descontinuado.

#### g) Digitalizar as 3.200 fichas de endereço dos estudantes

**Classificação:** Depende de informação adicional.

**Justificativa:** O enunciado não informa se a digitalização das 3.200 fichas é um esforço único para eliminar um estoque existente ou se faz parte de uma atividade contínua de digitalização. Essa informação é necessária para classificar a atividade com segurança.

#### h) Conferir trimestralmente a prestação de contas do transporte escolar

**Classificação:** Operação.

**Critério decisivo:** Temporariedade.

**Justificativa:** A palavra “trimestralmente” indica uma atividade recorrente. A conferência ocorre periodicamente e faz parte da rotina de acompanhamento da organização, sem um encerramento específico.

### A2 (8 pontos)

#### Item g — Digitalizar as 3.200 fichas de endereço dos estudantes

A informação que falta é saber como essa digitalização está organizada.

Se as 3.200 fichas representam um estoque que será digitalizado uma única vez, então a atividade será classificada como **projeto**, pois terá início, execução do trabalho e término após a digitalização das fichas.

Por outro lado, se a digitalização fizer parte de um processo permanente, no qual novas fichas são continuamente digitalizadas como parte da rotina da secretaria, então será classificada como **operação**.

Portanto, o item **g** é o que pode ser tanto projeto quanto operação, dependendo da informação fornecida.

#### Item h — Conferir trimestralmente a prestação de contas do transporte escolar

A informação relevante seria saber se essa conferência faz parte de uma atividade recorrente da organização ou se existe apenas uma série limitada de conferências com encerramento previamente definido.

Caso a conferência seja realizada de forma contínua, a cada trimestre, trata-se de **operação**.

Caso tenha sido criada como um esforço temporário, com número limitado de verificações e uma finalidade específica que terminará após determinado período, poderá ser classificada como **projeto**.

Como o enunciado informa apenas que a atividade ocorre trimestralmente, não é possível afirmar com certeza absoluta sem conhecer o contexto organizacional.

---

## Parte B — As causas do fracasso

### B1 (12 pontos)

#### Causa 1: Requisitos mal entendidos
* **Como ela se manifestaria na Rota Escolar:** A equipe poderia desenvolver funcionalidades com base em uma compreensão incompleta das necessidades da secretaria e das escolas. Por exemplo, o sistema poderia não considerar alguma informação importante sobre os estudantes, rotas ou regras de atendimento, obrigando a equipe a refazer partes do sistema posteriormente.
* **Contramedida:** Realizar entrevistas estruturadas com as servidoras responsáveis pelo Rota Escolar e registrar os requisitos em um documento de requisitos. Cada requisito deverá ser validado e aprovado pela responsável antes do início do desenvolvimento da funcionalidade correspondente.
* **Como validar:** A contramedida estará funcionando quando os requisitos das funcionalidades planejadas estiverem documentados, revisados e aprovados antes do desenvolvimento, e quando a quantidade de requisitos descobertos ou modificados após o início da implementação permanecer baixa.

#### Causa 2: Falta de envolvimento do usuário
* **Como ela se manifestaria na Rota Escolar:** O sistema poderia ser desenvolvido sem participação suficiente das servidoras que utilizam as informações de transporte escolar. Como consequência, a equipe poderia criar telas, relatórios ou processos que não correspondem à rotina real de trabalho.
* **Contramedida:** Realizar reuniões periódicas de validação com pelo menos uma servidora responsável pelo processo de transporte escolar, apresentando protótipos e funcionalidades para que ela possa avaliar e registrar sugestões e correções.
* **Como validar:** A equipe deverá registrar as reuniões e as decisões tomadas. A contramedida estará funcionando quando as funcionalidades apresentadas tiverem validação registrada do usuário responsável antes de serem consideradas concluídas.

#### Causa 3: Estimativas irreais
* **Como ela se manifestaria na Rota Escolar:** A equipe poderia subestimar o tempo necessário para levantar requisitos, entender as regras do transporte escolar, desenvolver as funcionalidades e realizar testes. Isso poderia provocar atrasos e aumentar a pressão sobre a equipe.
* **Contramedida:** Estimar as atividades do projeto de forma detalhada, dividindo tarefas grandes em tarefas menores e registrando a estimativa de esforço de cada uma. Após a conclusão de cada tarefa, comparar o tempo estimado com o tempo realmente gasto.
* **Como validar:** A equipe deverá acompanhar regularmente a diferença entre tempo estimado e tempo realizado. Caso existam diferenças frequentes e significativas, as estimativas das próximas atividades deverão ser revisadas com base nos dados já obtidos.

#### Causa 4: Ausência de gerenciamento de riscos
* **Como ela se manifestaria na Rota Escolar:** O projeto poderia ser surpreendido por problemas como indisponibilidade de uma servidora que conhece as regras do transporte, dificuldade de acesso aos dados dos estudantes ou problemas com informações mantidas em formatos diferentes. Sem planejamento prévio, esses acontecimentos poderiam causar atrasos importantes.
* **Contramedida:** Criar e manter um registro de riscos contendo, para cada risco identificado, sua probabilidade, impacto, responsável pelo acompanhamento e ação de resposta planejada.
* **Como validar:** O registro de riscos deverá ser revisado periodicamente durante as reuniões do projeto. A contramedida estará funcionando quando os riscos relevantes tiverem responsáveis definidos e quando houver ações planejadas ou executadas para os riscos considerados prioritários.

### B2 (8 pontos)

As sete causas não técnicas mostram que um projeto de software pode fracassar principalmente por problemas de gestão, comunicação, requisitos, estimativas e organização, mesmo quando a equipe possui capacidade técnica.

Porém, isso não significa que os conhecimentos técnicos sejam menos importantes. UML, arquitetura e padrões de projeto ajudam a transformar os requisitos em uma solução organizada, compreensível e sustentável.
 
Portanto, as práticas técnicas e de gerenciamento atuam sobre problemas diferentes, mas complementares. Assim, estudar UML, arquitetura e padrões é necessário para evitar que um projeto bem gerenciado produza um software tecnicamente frágil e difícil de manter.

---

## Parte C — Requisitos mensuráveis

### C1 (12 pontos)

#### a) O sistema deve ser fácil de usar pelas servidoras da secretaria

**Requisito mensurável:** Pelo menos 90% das servidoras participantes dos testes de uso deverão conseguir realizar as principais tarefas do sistema sem auxílio e dentro do tempo considerado aceitável para cada tarefa.

**De quem viria a informação para definir o número:** Das servidoras que utilizarão o sistema e das responsáveis pelo processo, por meio de entrevistas e testes com usuários. Elas deverão indicar quais tarefas são prioritárias e qual nível de facilidade e tempo é aceitável para a rotina de trabalho.

#### b) Os relatórios devem ser gerados rapidamente

**Requisito mensurável:** Os relatórios considerados prioritários deverão ser gerados dentro do tempo máximo definido pelos usuários responsáveis pelo processo, considerando uma condição realista de uso do sistema.

**De quem viria a informação para definir o número:** Das servidoras que utilizam os relatórios no dia a dia, que deverão informar quanto tempo é aceitável esperar pela geração de cada tipo de relatório.

#### c) O sistema deve ser confiável

**Requisito mensurável:** Durante o período de testes e validação, o sistema deverá apresentar disponibilidade e estabilidade dentro dos níveis definidos com os responsáveis pelo serviço, sem ocorrência de falhas críticas que impeçam o uso das funções principais.

**De quem viria a informação para definir o número:** Da gestão responsável pelo sistema e dos usuários que dependem dele, considerando o impacto que uma indisponibilidade ou falha teria sobre as atividades da secretaria.

#### d) O sistema deve funcionar bem na zona rural

**Requisito mensurável:** As funcionalidades consideradas essenciais deverão continuar disponíveis nas condições de conectividade existentes nas áreas rurais atendidas, e as tarefas prioritárias deverão ser concluídas dentro dos critérios de desempenho definidos durante os testes realizados nesses locais.

**De quem viria a informação para definir o número:** Dos usuários que trabalham ou utilizam o sistema na zona rural e da equipe responsável pela infraestrutura de tecnologia, a partir das condições reais de conexão encontradas nas localidades atendidas.

### C2 (8 pontos)

Item escolhido **a) O sistema deve ser fácil de usar pelas servidoras da secretaria**.

Se essa formulação permanecesse dessa maneira até o final do projeto, surgiria uma divergência sobre o que significa "fácil de usar". A equipe de desenvolvimento poderia afirmar que o objetivo foi atingido porque as telas são simples e as principais funções estão disponíveis.Porém, as servidoras poderiam discordar e afirmar que o sistema ainda exige muitos passos, apresenta dificuldades ou é mais trabalhoso do que o processo anterior. 

Cada lado poderia utilizar critérios diferentes para defender sua posição. Sem uma definição mensurável estabelecida previamente, não haveria uma forma objetiva de determinar quem está correto.Portanto, o requisito precisa ser definido de forma mensurável antes do encerramento do desenvolvimento.

---

## Parte D — Atraso e estimativa

### D1 (8 pontos)

#### a) "Descobrimos que os endereços dos estudantes estão em fichas de papel; ninguém sabia disso."

**Classificação:** Apareceu trabalho novo.

**Justificativa:** A equipe descobriu uma condição que não estava prevista no planejamento original: os endereços dos estudantes estão registrados em fichas de papel. Isso cria uma atividade adicional de levantamento, organização ou digitalização dessas informações que não fazia parte da estimativa inicial.

**Resposta apropriada da gestão:** A gestão deve avaliar o impacto dessa descoberta no prazo, no custo e no escopo do projeto. Em seguida, deve decidir se o novo trabalho será incorporado ao projeto, se será reduzido o escopo de outra atividade ou se será necessário revisar o prazo e os recursos.

#### b) "As entrevistas estão rendendo menos do que esperávamos; achamos que uma reunião de duas horas resolveria cada escola, mas está levando duas reuniões."

**Classificação:** A estimativa estava errada.

**Justificativa:** A atividade já estava prevista no planejamento: realizar entrevistas nas escolas. O problema foi a equipe ter estimado incorretamente a quantidade de reuniões necessárias para concluir o levantamento. Não apareceu uma nova atividade, mas o esforço necessário para realizar uma atividade existente foi subestimado.

**Resposta apropriada da gestão:** A gestão deve revisar a estimativa das entrevistas restantes utilizando a experiência obtida até o momento. Também deve avaliar o impacto do novo esforço sobre o prazo e reorganizar o cronograma, os recursos ou as prioridades, se necessário.

#### c) "A servidora que conhece as regras entrou em férias por 20 dias e não havia substituta."

**Classificação:** Depende das premissas e dos riscos considerados no planejamento.

**Justificativa:** Se a disponibilidade da servidora era tratada como uma premissa e sua ausência não havia sido prevista como risco, a situação pode ser considerada uma nova condição que surgiu durante o projeto. Porém, se a equipe já sabia que a servidora seria um recurso essencial e não considerou a possibilidade de sua ausência no planejamento, houve também uma falha na identificação ou no gerenciamento de riscos. Portanto, a classificação depende de como a disponibilidade dessa pessoa foi considerada no planejamento original.

**Resposta apropriada da gestão:** A gestão deve verificar as premissas, os riscos e o cronograma do projeto. Depois, deve procurar uma alternativa, como indicar outra pessoa para apoiar a equipe, reorganizar as atividades que dependem dessa servidora ou revisar o prazo caso não exista substituto.

### D2 (7 pontos)

A contratação de mais três pessoas pode piorar a situação porque um projeto atrasado não recupera necessariamente o tempo perdido apenas com o aumento da equipe. Um primeiro mecanismo é o tempo necessário para integrar e treinar os novos integrantes. A equipe atual precisará interromper parte do seu trabalho para explicar os requisitos, processos, decisões e tarefas do projeto, reduzindo temporariamente sua produtividade. 

Um segundo mecanismo é o aumento da necessidade de comunicação e coordenação. Com mais pessoas, surgem mais interações, reuniões e alinhamentos, o que pode aumentar a sobrecarga da equipe. Além disso, algumas atividades não podem ser divididas indefinidamente entre várias pessoas. Portanto, dependendo da etapa do projeto, a entrada de novos integrantes pode aumentar os custos e até prolongar ainda mais o prazo, em vez de recuperar o atraso.

---

## Parte E — Termo de abertura

### E2 (5 pontos)
* **Premissa de maior impacto:**
A premissa que poderia causar o maior impacto caso fosse falsa é a de que os dados existentes no sistema atual poderão ser acessados e utilizados para a migração. 

Essa premissa é importante porque o sistema antigo contém informações do acervo e dos empréstimos. Além disso, a indisponibilidade dos dados poderia comprometer o objetivo de realizar uma transição adequada para o novo sistema.

* **Seção mais difícil de elaborar:**
A seção que apresentou maior dificuldade foi a definição dos resultados esperados mensuráveis. Isso acontece porque não basta afirmar que o sistema será melhor, mais rápido ou mais seguro. É necessário determinar como será possível verificar objetivamente se o resultado foi alcançado. 

Essa dificuldade indica que ainda seria necessário conhecer melhor a rotina da biblioteca, principalmente os indicadores utilizados atualmente, os volumes reais de empréstimos, os tempos considerados aceitáveis e quais funcionalidades são realmente prioritárias para as servidoras.

* **Pergunta ao patrocinador:**
Uma pergunta que eu faria ao patrocinador seria: quais são as funcionalidades consideradas indispensáveis para que a primeira versão do novo sistema seja aceita e o sistema antigo possa ser efetivamente descontinuado?

---

## Parte F — Investigação (Obrigatória)

*Procure um caso brasileiro documentado de projeto de software público que fracassou ou foi cancelado (8 a 12 linhas).*

* **Projeto, valor e prazo previstos:** "Solução IRIS – Inteligência de Resultados e Integração de Sistemas", encomenda tecnológica contratada em 22/03/2018 pela FAEPA e pelo Hospital das Clínicas da Faculdade de Medicina de Ribeirão Preto (HCFMRP-USP) junto à empresa T-Systems do Brasil. O valor ajustado foi de R$ 35.525.782,31, com prazo de vigência de 60 meses, para construir uma plataforma de TI (usando tecnologias como Kafka, Hadoop, Machine Learning e microsserviços) que integrasse dados de gestão hospitalar.

* **Desfecho:** Após cerca de dois anos e meio de execução, ficou configurada a inviabilidade técnica do projeto — nem sequer o módulo mais simples, de gestão administrativa e financeira, chegou a ser implantado. As partes optaram pela rescisão amigável do contrato em 26/11/2020, tendo sido pagos apenas R$ 10.778.342,08 (cerca de 30% do valor total) até o encerramento.

* **Quais das oito causas recorrentes da aula aparecem no caso:** Ausência de gerenciamento de riscos. Uma consultoria da Gartner já havia alertado, ainda em 2017, sobre o "enorme risco tecnológico" da arquitetura escolhida (imaturidade das ferramentas e escassez de profissionais qualificados no Brasil), mas o Tribunal de Contas do Estado de São Paulo concluiu que a instituição não deu "a devida atenção" a esse risco já sinalizado — que depois se materializou e levou ao fracasso do projeto.

* **Fonte com link:** Tribunal de Contas do Estado de São Paulo, Acórdão do processo TC-011156.989.18-8 (e apensos), Gabinete do Cons. Robson Marinho, sessão de 9/5/2023 — https://jurisprudencia.tce.sp.gov.br/arqs_juri/pdf/0/7/6/916670.pdf

---


## Declaração de Uso de Assistente de IA

Em conformidade com as orientações da Unidade Curricular, declara-se que esta atividade contou com o auxílio do assistente de IA (Gemini e Claude) na estruturação textual como um todo e no suporte específico às seguintes questões:

1. **Questões A2 e B2:** Utilizado para o auxílio na formulação de requisitos mensuráveis, análise de métricas e estruturação dos impactos decorrentes de requisitos vagos.
2. **Questões C1 e C2:** Auxílio no refinamento das respostas sobre critérios de aceitação e análise crítica de cenários operacionais.
3. **Questões D1 e D2:** Suporte na classificação de desvios de escopo, estimativas incorretas e explicação técnica dos impactos da adição de pessoal com base na Lei de Brooks.
4. **Questões E1 e E2:** Utilizado como ferramenta de apoio para a formatação do Termo de Abertura do Projeto (Project Charter), identificação de premissas críticas e leitura crítica do domínio.
5. **Questões F1 e F2:** Auxílio na pesquisa, síntese e estruturação dos dados referentes ao relatório de auditoria pública e análise de conformidade.

*Nota:* Todas as decisões, classificações, justificativas e estimativas registradas nos artefatos desta entrega foram revisadas, compreendidas e validadas por mim, sendo de minha inteira responsabilidade a defesa técnica de qualquer escolha apresentada.