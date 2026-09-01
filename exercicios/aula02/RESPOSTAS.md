**Unidade Curricular: Projeto e Engenharia de Software — UNIFG 2026/2**
**Unidade de Aprendizagem 1: Gerenciamento de Projetos de Software** 
**Entrega: 01/09** 
**[Aula 02] Reisileny Silva dos Reis**

# Parte A — Escopo do produto e escopo do projeto
## A1 — Itens criados a partir do caso dos agentes de saúde:

| Item                                              | Produto | Projeto | Exclusão | Explicação                                                                 |
|---------------------------------------------------|---------|---------|----------|-----------------------------------------------------------------------------|
|a. Tela de cadastro de domicílios                    |    X    |         |          | Funcionalidade essencial do aplicativo.                                    |
|b. Registro digital de visitas domiciliares          |    X    |         |          | Parte central da solução entregue.                                         |
|c. Sincronização automática com o sistema nacional   |    X    |         |          | Requisito funcional do sistema.                                            |
|d. Relatórios básicos de atendimentos realizados     |    X    |         |          | Funcionalidade para acompanhamento e prestação de contas.                  |
|e. Treinamento dos 14 agentes comunitários           |         |    X    |          | Atividade temporária para capacitar usuários.                              |
|f. Migração dos prontuários existentes               |         |    X    |          | Tarefa de implantação, não é funcionalidade do produto.                     |
|g. Configuração inicial dos smartphones disponíveis  |         |    X    |          | Ação pontual de suporte à implantação.                                     |
|h. Manutenção do aplicativo no ano seguinte          |         |         |    X     | Operação futura, fora do escopo inicial do projeto.                        |
|i. Integração com sistemas estaduais de saúde        |         |         |    X     | Explicitamente fora do escopo preliminar.                                  |
|j. Funcionalidades de telemedicina                   |         |         |    X     | Explicitamente fora do escopo preliminar.                                  |

---

## B2 — Diálogo sobre exclusão registrada
**Exclusão escolhida:** E5 — Digitalização de prontuários em papel antigos.
### Diálogo se a exclusão **não estivesse registrada**

- **Coordenadora:** Os agentes não estão conseguindo acessar os prontuários antigos.  
- **Desenvolvedor:** Mas isso não estava previsto no sistema.  
- **Coordenadora:** Como não? Precisamos desses dados digitalizados!  
- **Desenvolvedor:** Então teremos que parar tudo e incluir essa etapa agora.  
- **Coordenadora:** Isso vai atrasar o cronograma e aumentar o custo!

### Diálogo com a exclusão **registrada**

- **Coordenadora:** Os agentes não estão conseguindo acessar os prontuários antigos.  
- **Desenvolvedor:** Sim, conforme o escopo, a digitalização ficou sob responsabilidade da secretaria.  
- **Coordenadora:** Verdade, está registrado como exclusão E5. Vamos planejar essa parte separadamente.  
- **Desenvolvedor:** Perfeito, seguimos com o cronograma do aplicativo sem impacto.

---

## C3 — Verificação da EAP

**Teste 1 — Responsabilidade:**  
Todos os pacotes têm responsáveis identificáveis (gerente, analista, desenvolvedor, equipe de TI, coordenadora). 

**Teste 2 — Verificação concreta:**  
Cada pacote tem uma entrega tangível (documento, módulo funcional, sessão realizada, base migrada). 


# Parte D — Escopo crescente
## D1 — Cálculo do esforço adicional

Horas extras aprovadas:
- Semana 3: 3h
- Semana 5: 10h
- Semana 7: 14h
- Semana 9: 8h
- Semana 11: 22h
- Semana 13: 26h
- Semana 16: 12h

**Total = 3 + 10 + 14 + 8 + 22 + 26 + 12 = 95 horas**

Conversão em semanas de uma pessoa:
- Considerando 30h úteis semanais → 95 ÷ 30 = **3,17 semanas**  
Ou seja, aproximadamente **3 semanas e 1 dia** de atraso acumulado.

---

## D2 — Explicação

Nenhum dos pedidos isoladamente era absurdo: cada funcionalidade parecia pequena e razoável.  
O problema surgiu porque todos foram aprovados “na hora”, sem renegociação de prazo ou orçamento.  
Cada incremento adicionou algumas horas, mas juntos somaram quase 100h — o equivalente a mais de 3 semanas de trabalho.  
Esse esforço não estava previsto no cronograma original de 6 meses.  
A equipe continuou trabalhando como se nada tivesse mudado, mas na prática o escopo cresceu sem controle.  
O resultado foi um atraso inevitável, percebido apenas na semana 18.  
Se houvesse registro formal, seria possível mostrar que o prazo estava sendo comprometido.  
Portanto, o problema não foi cada pedido em si, mas a soma deles sem gestão de mudanças.  

---

## D3 — Registro de mudanças
### Tabela de mudanças

| Semana | Pedido                                         | Aprovado? | Esforço | Observação |
|--------|------------------------------------------------|-----------|---------|------------|
| 3      | Campo de observação no cadastro de exemplar    | Sim       | 3h      | Ajuste simples de interface |
| 5      | Exportar lista de empréstimos em Excel         | Sim       | 10h     | Relatório adicional |
| 7      | Filtro por área do conhecimento na busca       | Sim       | 14h     | Nova funcionalidade de busca |
| 9      | Etiqueta de lombada com logo da instituição    | Sim       | 8h      | Customização estética |
| 11     | Histórico de empréstimos anteriores do usuário | Sim       | 22h     | Funcionalidade nova e mais complexa |
| 13     | Aviso por e-mail antes do vencimento           | Sim       | 26h     | Integração com sistema de notificações |
| 16     | Relatório de obras mais emprestadas            | Sim       | 12h     | Relatório adicional |

### Conversa na semana 18 sem registro

- **Coordenação:** Por que o projeto está atrasado?  
- **Equipe:** Não sabemos, estamos trabalhando normalmente.  
- **Coordenação:** Então é falta de organização da equipe.  
- **Equipe:** Mas tivemos muitos pedidos extras…  
- **Coordenação:** Não foi registrado, então não conta.

### Conversa na semana 18 com registro

- **Coordenação:** Por que o projeto está atrasado?  
- **Equipe:** Aqui está o registro: foram 95h extras aprovadas sem ajuste de prazo.  
- **Coordenação:** Entendi, o atraso decorre das mudanças acumuladas.  
- **Equipe:** Exato, precisamos renegociar prazo ou reduzir escopo.  
- **Coordenação:** Com o documento, fica claro que não é falha da equipe, mas impacto das decisões.  

# Parte E — Solicitação de mudança
## E1 — Formulário em formato de tabela

| Campo | Conteúdo |
|--------|-----------|
| **Data** | 10 de março de 2027 |
| **Solicitante** | Secretaria Municipal de Saúde |
| **Descrição** | Incluir no aplicativo dos agentes comunitários de saúde o registro de aferição de pressão arterial e glicemia durante as visitas domiciliares, com histórico por domicílio. |
| **Justificativa** | O Ministério da Saúde passou a exigir o acompanhamento de indicadores de hipertensão e diabetes nas visitas domiciliares. A funcionalidade permitirá registrar esses dados diretamente no aplicativo, evitando o uso de planilhas paralelas e garantindo maior precisão no monitoramento. |
| **Item de escopo afetado** | I2 — Registro digital das visitas domiciliares. |

### Análise de impacto

| Dimensão | Impacto estimado |
|-----------|------------------|
| **Esforço** | +60 horas de desenvolvimento e testes adicionais. |
| **Prazo** | Acréscimo de 2 semanas ao cronograma total. |
| **Custo** | Aumento estimado de R$ 18.000,00 (desenvolvimento e validação). |
| **Outros itens ** | Treinamento dos agentes (I5) e documentação técnica (I8). |
| **Riscos introduzidos** | Possibilidade de inconsistência nos dados biométricos se os equipamentos não forem calibrados corretamente. |
| **Requisitos afetados** | Requisitos funcionais do módulo de registro de visitas e sincronização com o sistema nacional. |

**Recomendação da equipe:**  
Aprovar a solicitação, desde que o prazo seja estendido em duas semanas e o orçamento ajustado para incluir o custo adicional. A funcionalidade é relevante para o cumprimento das novas diretrizes do Ministério da Saúde, mas requer revisão formal do cronograma e do termo de abertura.

---

## E2 — Autoridade para decisão
**Quem deve decidir:**  
A decisão cabe à **Secretaria Municipal de Saúde**, como patrocinadora do projeto.

**Justificativa:**  
A solicitação altera o escopo do produto e impacta prazo e custo — dimensões que exigem **reavaliação do termo de abertura**.  
Portanto, a aprovação deve ser feita pela patrocinadora, com atualização formal do documento de abertura e do cronograma do projeto.

# Parte F — Investigação
## Resumo da EAP — Projeto ERP Municipal Ferraz de Vasconcelos

Trata-se da implantação de um **sistema integrado de gestão pública (ERP municipal)** com datacenter, contratado pela Prefeitura de Ferraz de Vasconcelos (SP) por 60 meses.  
O documento foi encontrado no **Edital nº 71/2025 / Pregão Eletrônico nº 45/2025**, disponível [link oficial](https://ferrazdevasconcelos.sp.gov.br/web/wp-content/uploads/2025/11/Edital-71-2025-Pregao-Eletronico-45-2025-Contratacao-de-empresa-especializada-na-locacao-de-licenca-de-uso-de-software-integrado-de-gestao-publica-com-servicos.pdf).  
A decomposição apresentada no cronograma físico-financeiro é **mista, mas predominantemente por entregas** (instalação, migração, implantação, treinamento, suporte, relatórios/adaptações, datacenter).  
Há **itens que não são software**, como migração de dados, treinamento de servidores, suporte técnico, relatórios sob demanda e serviço de datacenter.  
A **gerência do projeto não aparece** como pacote de trabalho explícito, não há nível dedicado a gestão, coordenação ou governança.  
O maior problema identificado nessa EAP é a **ausência de atividades de governança e gerenciamento** (planejamento detalhado, acompanhamento de riscos, controle de mudanças, indicadores de desempenho). Isso dificulta avaliar se o projeto está sendo bem conduzido, pois o foco está apenas nas entregas operacionais mês a mês, sem garantir a qualidade da gestão do projeto como um todo.  
