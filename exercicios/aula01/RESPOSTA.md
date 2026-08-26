# Lista 01 — Projeto de software: definição, fracasso e iniciação

**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2  
**Unidade de Aprendizagem 1:** Projeto e Engenharia de Software  
**Aluno(a):** Lázaro Alves Pereira da Silva  

---

## Parte A — Projeto e Operação (15 pontos)

### A1 (8 pontos)
*Classifique cada item como projeto ou operação, indicando qual dos dois critérios da definição — temporariedade ou unicidade — foi decisivo na sua classificação.*

| Item | Descrição | Classificação (Projeto/Operação) |
| :--- | :--- | :--- | :--- |
| **a** | Manter o site da prefeitura no ar | [operação] | [É necessário que o site sempre esteja no ar em qualquer dia/horário prestando serviços.] |
| **b** | Migrar o site da prefeitura para uma nova plataforma | [projeto] | [Existe um escopo e prazo para ser concluído com início e fim definido.] |
| **c** | Atender os chamados de suporte da secretaria de educação | [operação] | [É algo rotineiro e comum que sempre irá acontecer.] |
| **d** | Implantar um sistema de chamados na secretaria | [projeto] | [Implementação de algo novo novemento com escopo e prazo para ser entregue com início/fim.] |
| **e** | Emitir mensalmente a folha de pagamento dos servidores | [operação] | [Novamente algo rotineiro que sempre irá repetir.] |
| **f** | Substituir o sistema que emite a folha de pagamento | [projeto] | [Essa substituição exige um escopo e prazo com início/fim.] |
| **g** | Digitalizar as 3.200 fichas de endereço dos estudantes | [projeto] | [O escopo são as 3200 fichas de endereços com um prazo e início/fim.] |
| **h** | Conferir trimestralmente a prestação de contas do transporte escolar | [operação] | [Rotina que irá sempre se repetir.] |

### A2 (7 pontos)
*Os itens **g** e **h** dependem de informação que o enunciado não fornece. Descreva a informação que faltaria para decidir com segurança, mostre como a classificação mudaria em cada caso e identifique qual dos dois poderia ser projeto ou operação.*

**Sobre o item g:**
[Se essas 3.200 fichas forem arquivos antigos e estão sofrente essa digitaização isso vai ser feito apenas uma vez, sendo assim tem um fim claro. Assim se encaixa em um projeto.
Se por outro lado a escola faz essa 3.200 fichas com frequencia como por exempo anualmentel durante a matricula é algo rotineiro e que se repete. Portanto isso seria uma operação.]

**Sobre o item h:**
[Essa conferência a cada 3 meses é algo rotineiro, sendo assim se encaixando em uma operação.
Poderiamos considerar 1 mês em específico para assim se transformar em um projeto ex: No mês de setembro é necessário prestar contas por causa de fraude.]

**Um dos dois poderia ser projeto ou operação conforme a resposta; identifique qual.**

[o item g se enquanda mais facilmente]

---

## Parte B — As causas do fracasso (20 pontos)

### B1 (12 pontos)
*Escolha quatro das oito causas recorrentes de fracasso e descreva uma contramedida concreta aplicável ao projeto Rota Escolar.*

### Causa 1: [Falta de envolvimento do usuário]
**Como ela se manifestaria no Rota Escolar:**  
[Um sistema focado em uma interface padrão de um computador comprometeria com o usuário comum, no caso de motorista na zona rura com um acesso de internet que oscila e um aparelho com um sistema simples/ruim.]

**Contramedida:**  
[Testar com regularidade o sistema nesses celulares ou semelhantes durante o desenvovimento da aplicação com o usuário.]

**Como saber se a contramedida está funcionando:**  
[Fazer um teste com o motorista usando e explicando a aplicação sozinho.]

### Causa 2: [Estimativas irreais]
**Como ela se manifestaria no Rota Escolar:**  
[O sistema estaria planejado para ser entregue antes das volta as aulas, sem se preparar e calcular o tempo necessário.]

**Contramedida:**  
[Dividir o trabalho em tarefas pequenas de 2 semanas e estimar o tempo junto com toda a equipe.]

**Como saber se a contramedida está funcionando:**  
[Ao final de cada 2 semanas, comparar o que foi prometido com o que foi entregue.]

### Causa 3: [Falta de apoio da gestão]
**Como ela se manifestaria no Rota Escolar:**  
[O desenvolvedor não conhece todas as rotas que os veiculos irão circular, algumas delas podem estar comprometida.]

**Contramedida:**  
[Com a gestão e os motoristas delimitar as melhores rotas para se trafegar.]

**Como saber se a contramedida está funcionando:**  
[Com o apoio e trabalho mútuo dos usuários irá ser escohido as melheros rotas diante de qualquer clima ou algo parecido.]

### Causa 4: [Escopo crescente sem controle]
**Como ela se manifestaria no Rota Escolar:**  
[Durante o desenvolvimento a gestão sugere para implementar uma tabela com a situação de cada veiculos com todos os defeitos que ja tem ou teve.]

**Contramedida:**  
[É preciso identificar se vai se encaixar no prazo e que não vai transbordar o escopo previsto, avaliando assim se vai atrasar ou não o projeto]

**Como saber se a contramedida está funcionando:**  
[Apenas com consenso geral e da administração geral poderá ser aprovado essa mudança]


### B2 (8 pontos)
*A aula afirma que sete das oito causas recorrentes não são técnicas. Se isso é verdade, qual o sentido de um curso de engenharia de software dedicar unidades inteiras a UML, arquitetura e padrões de projeto? (10 a 15 linhas apresentando um argumento).*

[Sim, a maioria das causas de fracasso vem da má gestão do projeto, como falhas de comunicação, estimativas erradas, desentendimentos sobre prazos e problemas de orçamento. Isso mostra que o que mata um projeto antes da entrega não costuma ser uma falha de código, mas sim a falta de alinhamento entre as pessoas.

No entanto, as matérias técnicas como UML, arquitetura e padrões de projeto continuam sendo indispensáveis por dois motivos principais:

Em primeiro lugar, elas funcionam como uma ferramenta de comunicação. Diagramas em UML e modelos de arquitetura servem exatamente para evitar os desentendimentos entre o cliente, o gestor e os programadores, alinhando as expectativas antes de o código ser escrito.

Em segundo lugar, se a gestão garante que o projeto seja entregue, a boa arquitetura garante que o produto sobreviva após a entrega. Um sistema feito sem padrões pode até ser entregue no prazo, mas logo se tornará impossível de manter, cheio de bugs e caro para alterar, fazendo o software "apodrecer" com o tempo. 

Portanto, a gestão evita o fracasso do projeto, enquanto a engenharia técnica garante a qualidade e a sobrevida do software.]

---

## Parte C — Requisitos mensuráveis (20 pontos)

### C1 (12 pontos)
*Reescreva cada resultado esperado de forma mensurável e indique de quem viria a informação necessária para definir o número.*

**a) O sistema deve ser fácil de usar pelas servidoras da secretaria**
* **Formulação mensurável:** [Pelo menos 85% das servidoras devem conseguir cadastrar um novo aluno sem auxílio do suporte após um treinamento de 30 minutos.]
* **De quem viria a informação:** [Das próprias servidoras da secretaria.]

**b) Os relatórios devem ser gerados rapidamente**
* **Formulação mensurável:** [A geração de qualquer relatório do sistema deve levar no máximo 5 segundos no horário de pico de acesso]
* **De quem viria a informação:** [Da equipe de infraestrutura/TI da prefeitura em conjunto com os gestores da secretaria.]

**c) O sistema deve ser confiável**
* **Formulação mensurável:** [O sistema deve manter uma disponibilidade de 99% do tempo no mês e taxa de erro em transações inferior a 0,1%.]
* **De quem viria a informação:** [Da equipe técnica de engenharia de software e suporte de TI.]

**d) O sistema deve funcionar bem na zona rural**
* **Formulação mensurável:** [O aplicativo deve permitir o cadastro de dados em modo 100% offline e sincronizar as informações em até 10 segundos quando conectado a uma rede móvel 3G.]
* **De quem viria a informação:** [Dos motoristas do transporte escolar e agentes que atuam presencialmente na zona rural.]

### C2 (8 pontos)
*Escolha um dos quatro itens acima e explique o que aconteceria no projeto se ele permanecesse na formulação original até o fim.*
 
**Item escolhido:** [Letra a]

**Análise da situação:**
[Se o requisito continuar vago ("fácil de usar"), os programadores dizem que entregaram a tela pronta, mas as servidoras acham o sistema confuso. A discussão termina em impasse contratual, atrasos e cobranças extras.]

---

## Parte D — Atraso e estimativa (15 pontos)

### D1 (8 pontos)
*Classifique as situações como "apareceu trabalho novo" ou "a estimativa estava errada", e indique a resposta apropriada da gestão. Explique de que depende a classificação no caso da letra C.*

**a) "Descobrimos que os endereços dos estudantes estão em fichas de papel; ninguém sabia disso."**
* **Classificação:** [apareceu trabalho novo]
* **Resposta da gestão:** [Repactuar o escopo e o prazo do projeto com o cliente, criando uma nova atividade específica para a digitalização das fichas.]

**b) "As entrevistas estão rendendo menos do que esperávamos; achamos que uma reunião de duas horas resolveria cada escola, mas está levendo duas reuniões."**
* **Classificação:** [a estimativa estava errada]
* **Resposta da gestão:** [Ajustar o cronograma futuro recalculando a produtividade da equipe, além de melhorar o planejamento prévio das reuniões para torná-las mais objetivas.]

**c) "A servidora que conhece as regras entrou em férias por 20 dias e não havia substituta."**
* **Classificação e explicação da ambiguidade:** [Pode ser classificado como estimativa errada se o calendário de férias já estava previsto e a equipe esqueceu de considerar esse risco na estimativa inicial. Por outro lado, pode ser considerado trabalho novo se as férias foram não planejadas ou se a ausência da servidora exigirá que a equipe faça um esforço extra para descobrir as regras por conta própria.]
* **Resposta da gestão:** [Reorganizar a fila de tarefas para focar em módulos que não dependem da servidora durante esses 20 dias e formalizar o impacto no prazo junto ao patrocinador do projeto.]

### D2 (7 pontos)
*Projeto contratado por R$ 180.000 com prazo de 10 meses. No 6º mês a equipe pede +4 meses. A gestão contrata +3 pessoas para recuperar o atraso. Explique por que essa decisão pode piorar a situação (inclua pelo menos dois mecanismos concretos).*

[As 3 novas pessoas não produzirão imediatamente; elas precisarão ser treinadas pelos membros antigos da equipe. Isso pode atrasar essas pessoas que ja estavam trabalhando no projeto.]

[O número de canais de comunicação aumenta de forma exponencial com o tamanho do time. Com mais pessoas, gasta-se muito mais tempo em reuniões, alinhamentos, revisões de código e resolução de conflitos do que na execução das tarefas em si.]

---

## Parte E — Termo de abertura

### E2 (5 pontos)
*Faça a leitura crítica do seu próprio termo de abertura. Aponte:*

* **Qual das suas premissas, se falsa, causaria o maior impacto, e por quê:** 
[A acessibilidade e ausência de criptografia no banco de dados legado de 2009. Se for falsa, a inviabilidade de exportar dados via script exigiria o recadastro manual dos 12.000 livros e 4.000 usuários, estourando prazo e orçamento.]
* **Qual seção você teve mais dificuldade de escrever, e o que isso indica sobre o que você ainda não sabe do domínio:** 
[Escopo Preliminar. Isso indica que ainda não domino completamente o que foi proposto com exatidão.]
* **Uma pergunta que você faria ao patrocinador se tivesse acesso a ele:** 
[Em caso de inconformidade na base antiga, a prioridade é manter o prazo de entrega com cadastro limpo ou atrasar o lançamento para recuperar todo o histórico?]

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

*Nota:* Todas as decisões, classificação, justificativas e estimativas registradas nos artefatos desta entrega foram revisadas, compreendidas e validadas por mim, sendo de minha inteira responsabilidade a defesa técnica de qualquer escolha apresentada.