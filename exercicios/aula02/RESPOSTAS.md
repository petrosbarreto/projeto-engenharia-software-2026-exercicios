# A1 e A2

a)  Tela de registro de empréstimo - escopo do produto, pois é uma funcionalidade que fará parte diretamente do sistema.

b)  Migração dos 12.000 títulos do sistema antigo - escopo do projeto, pois é um trabalho necessário para implantar o novo sistema, mas não é uma funcionalidade dele.

c )   Compra de leitores de código de barras - exclusão, pois a compra de equipamentos não faz parte do desenvolvimento ou das entregas previstas para o sistema.

d)  Treinamento das 3 servidoras - escopo do projeto, pois é uma atividade necessária para preparar as servidoras para utilizar o novo sistema.

e)   Relatório de obras em atraso - exclusão, pois essa funcionalidade não está prevista entre as entregas do sistema.

f)   Manutenção do sistema no ano seguinte à entrega - escopo do projeto, pois a manutenção está relacionada ao trabalho realizado após a entrega e foi considerada parte do projeto.

g)   Etiquetagem física dos 12.000 exemplares - escopo do projeto, pois é um trabalho necessário para preparar os exemplares para utilização no novo sistema.

h)   Cálculo de multa por atraso - escopo do produto, pois é uma funcionalidade que o sistema deverá realizar.

i)   Contratação de uma quarta servidora - exclusão, pois a contratação de uma nova funcionária não faz parte das entregas ou atividades necessárias para desenvolver e implantar o sistema.

j)   Backup automatizado da base - escopo do produto, pois é uma funcionalidade de segurança que será realizada pelo próprio sistema.


**Dois itens da lista dependem de uma decisão que ainda não foi tomada. Identifique quais, diga qual é a decisão pendente em cada caso e de quem é a decisão**

c) Compra de leitores de código de barras Decisão pendente: se o registro do empréstimo será feito por leitura de código de barras ou por digitação manual do código. Decisão de quem: cliente/biblioteca (dono do produto), junto com avaliação técnica do time.

i) Contratação de uma quarta servidora Decisão pendente: se as 3 servidoras atuais serão suficientes para operar o sistema após a implantação, ou se a carga de trabalho vai exigir uma pessoa a mais. Decisão de quem: gestão da biblioteca/patrocinador (orçamento e quadro de pessoal).

# B2

**Sem registro (mês 3):**
— "Cadê os leitores de código de barras? Achei que tava incluso."
— "Não foi combinado isso, o sistema é só digitação manual."
— "Mas como assim, isso não dá pra registrar empréstimo rápido sem leitor!"
— "Ninguém me falou que precisava comprar equipamento, isso não tava no orçamento."
— "Então agora quem paga isso, atrasa o quê?"

**Com registro (mês 3):**
— "E os leitores de código de barras, vão sair quando?"
— "Olha o termo de escopo: item E1, exclusão registrada — decisão pendente sobre forma de registro, ainda não decidida."
— "Ah verdade, é aquilo que ficou de vocês decidirem lá atrás."
— "Isso, quando definirem, a gente vê se entra em outra fase do projeto."
— "Combinado, vou levar pra reunião de decisão."

# C3

**Teste 1 — é possível nomear uma pessoa/papel responsável para cada pacote?**
Sim, para todos os 22 pacotes é possível apontar um papel responsável (gerente do projeto, analista de requisitos, desenvolvedor, servidoras da biblioteca). Nenhum pacote ficou com responsabilidade difusa ou compartilhada sem definição.

**Teste 2 — é possível verificar, olhando algo concreto, se o pacote terminou?**
Ao revisar a EAP original, o pacote **1.1.2 Acompanhamento e controle** falhava nesse teste: "acompanhar e controlar o projeto" é uma atividade contínua, sem um artefato concreto que marque o fim. **Correção aplicada:** o critério de conclusão foi redefinido para a entrega de relatórios semanais de status durante toda a duração do projeto — agora a verificação concreta é "existe um relatório de status arquivado para cada semana do projeto". Essa correção já está refletida na estrutura acima (nota entre parênteses em 1.1.2) e deve constar assim também no dicionário completo, caso ele seja expandido para os 22 pacotes.

Todos os demais pacotes têm um artefato ou evento concreto e verificável (documento assinado, base carregada, sistema homologado, lista de presença, etiquetas coladas etc.), passando no teste 2 sem necessidade de ajuste.

# D1
| Semana | Pedido | Aprovado? | Esforço |
|---------|---------|------------|----------|
| 3 | Campo de observação no cadastro de exemplar | Sim, na hora | 3 h |
| 5 | Exportar a lista de empréstimos em Excel | Sim, na hora | 10 h |
| 7 | Filtro por área do conhecimento na busca | Sim, na hora | 14 h |
| 9 | Etiqueta de lombada com o logo da instituição | Sim, na hora | 8 h |
| 11 | Histórico de empréstimos anteriores do usuário | Sim, na hora | 22 h |
| 13 | Aviso por e-mail três dias antes do vencimento | Sim, na hora | 26 h |
| 16 | Relatório de obras mais emprestadas por semestre | Sim, na hora | 12 h |

**Total não previsto:** 3+10+14+8+22+26+12 = 95h
95 ÷ 30 = 3,17 semanas de uma pessoa

# D2

Cada pedido, sozinho, parecia pequeno demais para gerar uma discussão sobre prazo. Pedidos de 3h, 8h ou 12h não pareciam fazer muita diferença em um projeto de seis meses. Por isso, aprovar cada um na hora parecia uma decisão razoável: o esforço era pequeno e negociar prazo por cada pedido parecia exagerado.
O problema é que esses pedidos foram se acumulando. Ninguém estava olhando para o total de horas adicionadas, apenas para cada pedido individualmente. Em 16 semanas, os sete pedidos aprovados somaram 95h de trabalho que não estavam no planejamento inicial, sem que o cronograma fosse revisado.
Ou seja, ninguém decidiu de uma vez adicionar 95h ao projeto. Isso aconteceu aos poucos, pela soma de várias decisões pequenas. É justamente por isso que manter um registro acumulado dos pedidos é importante: ele mostra o impacto que cada pequena mudança pode ter no projeto quando todas são somadas.

# D3

| Semana | Pedido | Esforço | Impacto acumulado | Decisão | Responsável |
|--------|--------|---------|-------------------|---------|-------------|
| 1 | Campo de observação no cadastro de exemplar | 3h | 3h (0,1 sem.) | Aprovado | Coordenação |
| 2 | Exportar lista de empréstimos em Excel | 10h | 13h (0,4 sem.) | Aprovado | Coordenação |
| 3 | Filtro por área do conhecimento na busca | 14h | 27h (0,9 sem.) | Aprovado | Coordenação |
| 4 | Etiqueta de lombada com logo da instituição | 8h | 35h (1,2 sem.) | Aprovado | Coordenação |
| 5 | Histórico de empréstimos anteriores do usuário | 22h | 57h (1,9 sem.) | Aprovado | Coordenação |
| 6 | Aviso por e-mail antes do vencimento | 26h | 83h (2,8 sem.) | Aprovado | Coordenação |
| 7 | Relatório de obras mais emprestadas por semestre | 12h | 95h (3,17 sem.) | Aprovado | Coordenação |

Com esse registro atualizado a cada aprovação, a coluna "impacto acumulado" já mostraria, desde a semana 11, que quase duas semanas de trabalho não planejado tinham sido adicionadas ao projeto, sem nenhum ajuste no prazo. Assim, a conversa da semana 18 não seria mais "por que atrasou?", mas sim uma decisão no momento certo: "esse pedido vai custar X horas, o acumulado já está em Y semanas e isso vai atrasar a entrega em Z. Vamos aprovar, tirar outro item ou aumentar o prazo?". Dessa forma, o problema é discutido enquanto ainda dá para tomar alguma decisão, em vez de só tentar explicar depois por que o projeto atrasou.

# E1

| Campo | Conteúdo |
|-------|----------|
| Data | 22 de outubro de 2026 |
| Solicitante | Coordenação de Pós-Graduação |
| Descrição | Incluir controle de empréstimo entre bibliotecas de outras instituições, com prazo e regras de devolução próprias, distintas do empréstimo padrão do acervo local |
| Justificativa | Alunos de pós-graduação frequentemente precisam de obras fora do acervo local. Hoje isso é controlado manualmente em planilha, sem visibilidade no sistema, dificultando cobrar devolução e cruzar dados com o histórico do usuário |
| Item de escopo afetado | Novo. Relacionado a 1.5 Módulo de empréstimo e devolução |

**Análise de impacto**

| Dimensão | Impacto |
|----------|---------|
| Esforço | 60 horas (cadastro de instituição parceira, motor de regras de prazo por instituição, tela de empréstimo interbibliotecas, ajuste no cálculo de multa) |
| Prazo | 2 semanas. Afeta o caminho crítico: a entrega 1.5 já está em desenvolvimento e não tem folga suficiente para absorver o acréscimo sem deslocar a entrega |
| Custo | R$ 9.000 (60h × R$150/h). Extrapola a reserva de contingência disponível na fase atual |
| Outros itens | Exige novo item de escopo: cadastro de bibliotecas parceiras (instituição, contato, regras de prazo e penalidade) |
| Riscos introduzidos | Divergência de regras entre instituições pode conflitar com a lógica de multa já implementada em 1.5.2. Depende de acordo formal entre instituições, fora do controle do projeto |
| Requisitos afetados | Exige definir, com a coordenação de pós-graduação, quais instituições parceiras entram na 1ª versão, regras de prazo/multa de cada uma, e se haverá integração com o sistema da instituição parceira ou só controle manual do lado da biblioteca |

Recomendação da equipe: aprovar com ressalva — condicionar o início do desenvolvimento à definição formal, junto com a coordenação de pós-graduação, das regras de prazo/multa por instituição parceira e da lista inicial de instituições suportadas.

# E2

Essa decisão deve ser levada ao patrocinador do projeto, que é quem tem autoridade sobre o orçamento e o escopo do produto, e não ficar apenas com o gerente ou a equipe.

Mudanças pequenas, que cabem no orçamento e não afetam o caminho crítico, podem ser decididas pelo gerente ou pela equipe. A SM-005 é diferente porque ultrapassa a reserva de contingência e também afeta o caminho crítico, já que a entrega 1.5 não tem folga. Nesse caso, a decisão precisa ser tomada por quem é responsável pelo orçamento e pelo prazo geral do projeto.

Além disso, essa solicitação pode exigir uma revisão do termo de abertura. O termo original considera um sistema voltado para uma única biblioteca, com seu próprio acervo e usuários. Com o empréstimo entre bibliotecas, passam a existir instituições parceiras com regras diferentes, algo que não estava previsto inicialmente.

Como essa mudança altera o que o sistema pretende atender, não é apenas uma nova funcionalidade. Por isso, o termo de abertura também precisa ser reavaliado.


# F

## EAP real de um projeto público brasileiro

O projeto analisado é a **Evolução do Portal do Software Público Brasileiro**, realizado pela Universidade de Brasília (UnB) em parceria com o Ministério do Planejamento.

O documento foi encontrado no Portal do Software Público Brasileiro:  
https://softwarepublico.gov.br/social/spb/documentos/planotrabalho-unb-mp-abril-2014.pdf

- **Tipo de decomposição:** a EAP apresenta uma decomposição principalmente por fases, como iniciação, planejamento, execução e encerramento.
- **Entregas:** também aparecem entregas relacionadas ao desenvolvimento e à arquitetura do sistema.
- **Itens que não são software:** há itens como migração de conteúdos, documentação, comunicação e identidade visual.
- **Gerência do projeto:** aparece no documento, com funções de gerenciamento, coordenação e acompanhamento.
- **Ponto positivo:** o documento apresenta diversas atividades e produtos do projeto de forma detalhada.
- **Maior problema:** a EAP mistura fases, atividades e entregas em diferentes níveis.
- **Consequência:** isso dificulta identificar claramente quais são os principais produtos que serão entregues.
- **Melhoria:** a EAP poderia ser organizada de forma mais consistente, priorizando as entregas e seus respectivos pacotes de trabalho.