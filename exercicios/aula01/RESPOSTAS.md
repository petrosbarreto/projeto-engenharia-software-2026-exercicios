# Lista 01 — Projeto de software: definição, fracasso e iniciação

## Parte A — Projeto e operação

### A1

| Item | Classificação | Critério decisivo | Justificativa                                                                                                                                          |
| ---- | ------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| a    | Operação      | Temporariedade    | Manter o site funcionando é uma atividade que acontece continuamente. Não existe uma data definida para terminar.                                      |
| b    | Projeto       | Temporariedade    | A migração para outra plataforma é uma atividade com começo, meio e fim. Depois que a migração for concluída, esse trabalho específico termina.        |
| c    | Operação      | Temporariedade    | Atender chamados faz parte da rotina normal da secretaria e continua acontecendo conforme surgem novos problemas.                                      |
| d    | Projeto       | Unicidade         | Implantar um sistema de chamados é uma mudança específica na secretaria. Depois que o sistema estiver implantado e funcionando, a implantação termina. |
| e    | Operação      | Temporariedade    | A folha de pagamento é emitida todos os meses e faz parte da rotina da instituição.                                                                    |
| f    | Projeto       | Temporariedade    | Trocar o sistema da folha é uma atividade temporária, realizada para chegar a uma situação nova e substituir o sistema atual.                          |
| g    | Projeto       | Temporariedade    | A digitalização das 3.200 fichas possui uma quantidade determinada de trabalho. Quando todas forem digitalizadas, a atividade termina.                 |
| h    | Operação      | Temporariedade    | A conferência trimestral é uma atividade que se repete a cada trimestre e faz parte da rotina da secretaria.                                           |

### A2

#### Item g — Digitalizar as 3.200 fichas

Nesse caso, falta saber se essas 3.200 fichas fazem parte de uma atividade específica ou se a secretaria possui um processo contínuo de digitalização de documentos.

Se a ideia for apenas digitalizar essas 3.200 fichas e depois encerrar o trabalho, eu classificaria como **projeto**. Existe uma quantidade definida de fichas e, depois que todas forem digitalizadas, o trabalho termina.

Por outro lado, se a secretaria tiver uma rotina permanente de digitalizar documentos sempre que eles chegam, então seria mais adequado considerar uma **operação**. Nesse caso, as 3.200 fichas seriam apenas uma parte do trabalho que continua depois.

#### Item h — Conferir trimestralmente a prestação de contas

Aqui precisamos saber se essa conferência vai continuar indefinidamente ou se está ligada a alguma atividade temporária.

Se a secretaria realiza essa conferência a cada três meses como parte de sua rotina normal, é uma **operação**.

Se, por exemplo, a conferência estiver sendo feita somente durante um projeto de auditoria com prazo determinado, ela poderia ser considerada um **projeto**.

Portanto, o item que pode mudar de classificação depende justamente da informação sobre a duração e a finalidade da atividade.

---

# Parte B — As causas do fracasso

## B1

### Causa: Requisitos mal definidos

**Como ela se manifestaria no Rota Escolar:**

Isso poderia acontecer se a equipe começasse a desenvolver o sistema sem entender direito quais informações deveriam ser cadastradas. Por exemplo, poderiam esquecer algum dado importante dos estudantes, das escolas ou das rotas e só perceber isso quando o sistema já estivesse sendo desenvolvido.

**Contramedida:**

Antes de começar o desenvolvimento, criar um documento com os principais requisitos do sistema, incluindo os dados que precisam ser cadastrados e as principais regras do processo. Esse documento seria revisado e aprovado por uma servidora que conheça a rotina da secretaria.

**Como saber se a contramedida está funcionando:**

Durante o desenvolvimento, cada funcionalidade deverá estar ligada a algum requisito que já foi aprovado. Se as dúvidas e mudanças nos requisitos começarem a diminuir depois das primeiras reuniões, será um sinal de que o levantamento está funcionando.

### Causa: Falta de envolvimento dos usuários

**Como ela se manifestaria no Rota Escolar:**

A equipe poderia criar um sistema que funciona tecnicamente, mas que não combina com a forma como as servidoras realmente trabalham. Isso poderia acontecer se os desenvolvedores tomassem todas as decisões sem conversar regularmente com quem usa o processo no dia a dia.

**Contramedida:**

Fazer uma reunião semanal de aproximadamente 30 minutos com pelo menos uma servidora responsável pela atividade. As decisões tomadas nessas reuniões seriam registradas em uma issue ou ata para não ficarem apenas na conversa.

**Como saber se a contramedida está funcionando:**

As reuniões precisam acontecer regularmente e as decisões precisam ficar registradas. Além disso, antes de considerar uma funcionalidade pronta, ela deve ser apresentada para os usuários e validada por eles.

### Causa: Estimativas inadequadas

**Como ela se manifestaria no Rota Escolar:**

A equipe poderia achar que uma determinada tarefa levaria poucos dias, mas descobrir durante a execução que existem muito mais informações e regras para analisar do que imaginava inicialmente.

**Contramedida:**

Dividir as atividades maiores em tarefas menores e registrar quanto tempo foi estimado e quanto tempo realmente foi gasto em cada uma. Com isso, as próximas estimativas podem ser feitas com base na experiência do próprio projeto.

**Como saber se a contramedida está funcionando:**

A equipe pode comparar as estimativas com o tempo real gasto. Se os erros nas estimativas forem diminuindo ao longo do projeto, significa que o método está ajudando.

### Causa: Mudanças de escopo sem controle

**Como ela se manifestaria no Rota Escolar:**

Durante o projeto, alguém pode começar a pedir funcionalidades que não estavam previstas inicialmente, como cadastro de motoristas, controle de manutenção dos veículos ou novos tipos de relatório. Se a equipe aceitar tudo sem analisar o impacto, o projeto pode acabar ficando maior do que o planejado.

**Contramedida:**

Criar um registro para todas as novas solicitações. Antes de uma nova funcionalidade entrar no projeto, deve ser analisado quanto tempo e esforço ela vai exigir e alguém responsável deve aprovar a mudança.

**Como saber se a contramedida está funcionando:**

Toda nova solicitação deverá estar registrada e ter uma decisão. Assim, será possível verificar se alguma funcionalidade foi adicionada sem passar pelo controle definido.

---

## B2

O fato de a maioria das causas de fracasso não ser técnica não significa que UML, arquitetura e padrões de projeto não sejam importantes.

Um projeto pode dar errado por vários motivos antes mesmo de existir um problema no código.
Por exemplo, pode faltar comunicação com os usuários, o prazo pode ser mal estimado ou os requisitos podem não estar claros.
Nesse caso, ter uma arquitetura excelente não vai salvar um projeto que está sendo mal gerenciado.

Por outro lado, também existe o problema de construir um sistema que funciona, mas que depois fica difícil de manter.
É aí que entram os conhecimentos técnicos da engenharia de software.
A arquitetura ajuda a organizar o sistema e facilita futuras mudanças.
A UML ajuda a representar e explicar melhor as partes do sistema.
Os padrões de projeto também ajudam a resolver problemas que aparecem com frequência no desenvolvimento.

Então, gerenciamento e engenharia de software tratam de problemas diferentes, mas que estão relacionados.
O gerenciamento ajuda o projeto a chegar ao resultado esperado.
Já as técnicas de engenharia ajudam a garantir que o sistema entregue tenha uma estrutura adequada.
Por isso, as duas áreas são necessárias para que um projeto dê certo e o software continue útil depois de pronto.

---

# Parte C — Requisitos mensuráveis

## C1

### a) O sistema deve ser fácil de usar pelas servidoras da secretaria

**Reformulação mensurável:**

Pelo menos **90% das servidoras que participaram dos testes deverão conseguir realizar as cinco principais tarefas do sistema sem ajuda da equipe de desenvolvimento, em até 10 minutos por tarefa**.

**De quem viria a informação para definir o número:**

Das próprias servidoras que vão utilizar o sistema e do responsável pela secretaria. Elas podem dizer quais tarefas são mais importantes e qual tempo seria considerado aceitável.

### b) Os relatórios devem ser gerados rapidamente

**Reformulação mensurável:**

Os principais relatórios deverão ser gerados em **até 5 segundos em pelo menos 95% das solicitações**, considerando a quantidade de dados esperada para o uso normal do sistema.

**De quem viria a informação para definir o número:**

Das pessoas que realmente utilizam esses relatórios. São elas que conseguem dizer quanto tempo de espera ainda seria aceitável na rotina da secretaria.

### c) O sistema deve ser confiável

**Reformulação mensurável:**

O sistema deverá ter **disponibilidade mínima de 99,5% por mês**, sem considerar períodos de manutenção previamente avisados.

**De quem viria a informação para definir o número:**

Do responsável pelo sistema e dos usuários da secretaria, porque são eles que podem avaliar quanto tempo de indisponibilidade seria aceitável sem prejudicar o trabalho.

### d) O sistema deve funcionar bem na zona rural

**Reformulação mensurável:**

Nas regiões rurais definidas como prioritárias, pelo menos **95% das operações deverão ser concluídas corretamente mesmo em situações de conexão instável**, com os dados sendo sincronizados automaticamente quando a conexão voltar.

**De quem viria a informação para definir o número:**

Dos profissionais que trabalham nessas regiões e das pessoas responsáveis pelo processo. Eles conhecem melhor os problemas de internet encontrados no local e quais atividades precisam continuar funcionando mesmo sem conexão.

---

## C2

Eu escolheria o item **b — "os relatórios devem ser gerados rapidamente"**.

Se esse requisito continuar dessa forma até o final do projeto, provavelmente vai acontecer uma discussão entre a equipe e os usuários.

A equipe pode dizer que o relatório está rápido porque leva, por exemplo, oito segundos para aparecer. Já a secretaria pode achar que oito segundos ainda é muito tempo e que o sistema está lento.

O problema é que nenhuma das duas partes estaria necessariamente errada, porque a palavra "rapidamente" não possui um significado objetivo.

Nesse caso, a equipe poderia afirmar que cumpriu o requisito e o usuário poderia discordar. A decisão acabaria sendo tomada pelo responsável pelo projeto ou pelo patrocinador, provavelmente com base em uma opinião.

Se o requisito tivesse sido definido com um número antes do desenvolvimento, como "até cinco segundos em 95% das solicitações", a discussão seria muito mais simples, pois seria possível medir o resultado e comparar com uma meta definida anteriormente.

---

# Parte D — Atraso e estimativa

## D1

### a) "Descobrimos que os endereços dos estudantes estão em fichas de papel; ninguém sabia disso."

**Classificação: apareceu trabalho novo.**

Nesse caso, a equipe descobriu uma situação que não estava prevista no planejamento. Se os endereços estão em papel, pode ser necessário fazer um trabalho extra para organizar, digitalizar ou cadastrar essas informações.

**Resposta da gestão:**

Primeiro seria necessário entender o tamanho desse trabalho e calcular quanto ele vai afetar o prazo e o custo. Depois, a gestão teria que decidir se esse trabalho entra no projeto ou se alguma outra atividade será retirada do escopo.

### b) "As entrevistas estão rendendo menos do que esperávamos; achamos que uma reunião de duas horas resolveria cada escola, mas está levando duas reuniões."

**Classificação: a estimativa estava errada.**

O trabalho de entrevistar as escolas já estava previsto. O que estava errado era a estimativa de quanto tempo seria necessário para fazer isso.

**Resposta da gestão:**

A equipe deve usar o que aprendeu nas primeiras entrevistas para recalcular o tempo das próximas. Se cada escola está levando duas reuniões em vez de uma, o cronograma precisa ser atualizado levando essa informação em consideração.

### c) "A servidora que conhece as regras entrou em férias por 20 dias e não havia substituta."

**Classificação: depende da situação.**

Se a equipe sabia antecipadamente que a servidora ficaria de férias e mesmo assim não considerou isso no planejamento, eu consideraria um problema de **planejamento/estimativa**.

Por outro lado, se as férias ou a ausência aconteceram de maneira inesperada e não havia como prever, pode ser considerado um **evento novo que afetou o projeto**.

A gestão deveria primeiro verificar se a ausência poderia ter sido prevista. Depois disso, seria necessário procurar uma alternativa, como outra pessoa que conheça as regras, ou então recalcular o prazo caso não exista substituto.

---

## D2

Contratar mais três pessoas pode parecer uma solução rápida para recuperar o atraso, mas pode acabar piorando a situação.

Um dos motivos é que as pessoas novas precisam aprender como o projeto funciona. Elas precisam conhecer os requisitos, o código, as decisões que já foram tomadas e a forma como a equipe trabalha. Para explicar tudo isso, os integrantes antigos precisam parar parte do próprio trabalho.

Outro problema é a comunicação. Com mais pessoas trabalhando no mesmo projeto, aumenta a quantidade de informações que precisam ser compartilhadas. Isso pode gerar mais reuniões, dúvidas e problemas de coordenação.

Além disso, nem todo trabalho pode ser dividido entre várias pessoas. Algumas tarefas dependem de outras e precisam ser feitas em determinada ordem.

Então, simplesmente colocar mais três pessoas no projeto não significa que o atraso vai diminuir. Dependendo da situação, pode acontecer justamente o contrário: os integrantes antigos gastam tempo treinando os novos e o projeto demora ainda mais.

Por isso, antes de contratar alguém, seria melhor descobrir exatamente qual é a causa do atraso e verificar se colocar mais pessoas realmente resolveria o problema.

---

# Parte E — Termo de abertura

## E2 — Leitura crítica do termo

A premissa que mais me preocuparia se estivesse errada é a de que os dados do sistema antigo poderão ser extraídos e aproveitados na migração.

Isso teria um impacto grande porque existem cerca de 12.000 títulos no acervo. Se os dados estiverem muito desorganizados ou não puderem ser exportados, pode ser necessário cadastrar uma parte grande das informações manualmente. Isso aumentaria bastante o tempo do projeto.

A parte que achei mais difícil de definir foi a dos resultados mensuráveis. É relativamente fácil dizer que o sistema precisa ser "rápido" ou "fácil de usar", mas transformar isso em números exige conhecer melhor a rotina da biblioteca.

Isso mostra que ainda faltam algumas informações do domínio, principalmente sobre o tempo que as servidoras consideram aceitável para realizar as tarefas do dia a dia.

Se eu pudesse fazer uma pergunta ao patrocinador, perguntaria:

**"Qual é o principal problema que vocês querem resolver com a troca do sistema atual?"**

Eu faria essa pergunta porque a resposta ajudaria a definir melhor as prioridades do projeto e saber o que não pode faltar na primeira versão.

---

# Parte F — Investigação

Um caso brasileiro interessante é o projeto **Siafi Século XXI**, desenvolvido para substituir e modernizar o sistema usado pelo Governo Federal para a administração financeira. O projeto teve problemas durante seu desenvolvimento e acabou não seguindo o planejamento inicial. Segundo registros do TCU, mais de **R$ 30 milhões** já haviam sido gastos depois de mais de três anos de contrato, sem que os produtos esperados tivessem sido entregues. O projeto original acabou sendo encerrado e novos estudos foram feitos para continuar a modernização do sistema. Entre os problemas apontados aparecem questões de planejamento, controle e definição técnica. O caso mostra que ter dinheiro e uma necessidade importante não é suficiente para garantir que um projeto de software dê certo. Também é preciso ter um planejamento realista e acompanhar o projeto durante sua execução. As causas que consigo relacionar ao caso são principalmente planejamento inadequado, falta de controle e problemas na definição do que deveria ser entregue. A situação foi analisada pelo Tribunal de Contas da União no **Acórdão 2.348/2009**.

**Fonte:** Tribunal de Contas da União — Acórdão 2.348/2009.
