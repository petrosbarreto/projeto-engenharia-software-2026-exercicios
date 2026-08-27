 # Lista 02 — Escopo, EAP e controle de mudanças

**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2  
**Unidade de Aprendizagem 1:** Gerenciamento de Projetos de Software  
**Aluno:** Gabriel Geraldo Salgado dos Anjos

---

# Parte A — Escopo do produto e escopo do projeto

## A1 (10 pontos)

| Item | Classificação | Justificativa |
|---|---|---|
| a | Escopo do produto | A tela de registro de empréstimo é uma funcionalidade do sistema da biblioteca. |
| b | Escopo do projeto | A migração dos 12.000 títulos é um trabalho necessário para disponibilizar os dados no novo sistema. |
| c | Exclusão | A compra dos leitores de código de barras não está definida como responsabilidade da equipe do projeto e depende de decisão institucional. |
| d | Escopo do projeto | O treinamento das 3 servidoras é necessário para a implantação e utilização da solução. |
| e | Escopo do produto | O relatório de obras em atraso é uma funcionalidade disponibilizada pelo sistema. |
| f | Exclusão | A manutenção do sistema no ano seguinte à entrega não faz parte do período previsto para o projeto. |
| g | Exclusão | A etiquetagem física dos 12.000 exemplares não foi definida como entrega do projeto e deve ser providenciada pela biblioteca. |
| h | Escopo do produto | O cálculo de multa por atraso é uma regra de negócio implementada pelo sistema. |
| i | Exclusão | A contratação de uma quarta servidora é uma decisão de pessoal e não faz parte do projeto de software. |
| j | Escopo do produto | O backup automatizado da base é uma capacidade prevista para a solução. |

## A2 (5 pontos)

### Item c — Compra de leitores de código de barras

**Decisão pendente:** definir se os leitores serão adquiridos pela biblioteca ou se a aquisição será incorporada ao projeto.

**Responsável pela decisão:** coordenação da biblioteca e responsável institucional pelo projeto.

### Item g — Etiquetagem física dos 12.000 exemplares

**Decisão pendente:** definir se a biblioteca fará a etiquetagem ou se essa atividade será incorporada ao projeto.

**Responsável pela decisão:** coordenação da biblioteca.

---

# Parte B — Declaração de escopo

## B2 (5 pontos)

### Situação sem a exclusão registrada

**Coordenação:** Por que os dados antigos estão sendo corrigidos manualmente pela equipe?

**Equipe:** Entendemos que os dados estariam suficientemente completos para a migração.

**Coordenação:** Mas encontramos registros incompletos e esperávamos que a equipe corrigisse tudo.

**Equipe:** A correção manual dos dados de origem não estava prevista no escopo.

**Coordenação:** Então quem ficará responsável por fornecer os dados corrigidos?

### Situação com a exclusão registrada

**Coordenação:** Por que a equipe não está corrigindo manualmente os registros incompletos?

**Equipe:** Porque a exclusão E5 define que a reconstrução ou correção manual dos dados de origem não faz parte do projeto.

**Coordenação:** Então quem deverá corrigir ou validar os dados?

**Equipe:** A biblioteca deverá corrigir ou validar os registros antes da migração.

**Coordenação:** Certo. Vamos providenciar os dados corrigidos.

---

# Parte C — EAP e dicionário

## C3 (4 pontos)

A EAP foi verificada pelos dois testes exigidos.

### Teste 1 — Responsável

Todos os pacotes de trabalho possuem uma pessoa ou função responsável identificável.

**Resultado:** aprovado.

### Teste 2 — Conclusão verificável

Todos os pacotes de trabalho possuem um resultado concreto que permite verificar se terminaram.

**Resultado:** aprovado.

### Verificação dos pacotes

| Pacote | Responsável | Evidência de conclusão |
|---|---|---|
| 1.1.1 Plano do projeto | Gerente do projeto | Plano aprovado |
| 1.1.2 Monitoramento e controle | Gerente do projeto | Registros de acompanhamento |
| 1.1.3 Encerramento e relatório final | Gerente do projeto | Relatório final e encerramento |
| 1.2.1 Entrevistas com as servidoras | Analista de requisitos | Entrevistas registradas |
| 1.2.2 Especificação dos requisitos | Analista de requisitos | Documento produzido |
| 1.2.3 Validação dos requisitos | Analista de requisitos | Documento validado |
| 1.3.1 Cadastro e consulta do acervo | Desenvolvedor | Funcionalidade implementada e testada |
| 1.3.2 Cadastro dos usuários | Desenvolvedor | Funcionalidade implementada e testada |
| 1.3.3 Empréstimos e devoluções | Desenvolvedor | Fluxos testados |
| 1.3.4 Cálculo de multas | Desenvolvedor | Casos de teste aprovados |
| 1.3.5 Relatórios de acervo e empréstimos | Desenvolvedor | Relatórios disponíveis |
| 1.3.6 Backup automatizado | Responsável técnico | Backup executado e validado |
| 1.4.1 Preparação dos dados | Analista de dados | Dados preparados |
| 1.4.2 Migração dos 12.000 títulos | Analista de dados | Dados migrados |
| 1.4.3 Validação da migração | Analista de dados | Validação registrada |
| 1.5.1 Configuração do ambiente | Responsável de infraestrutura | Ambiente configurado |
| 1.5.2 Configuração de acessos e rede | Responsável de infraestrutura | Acessos validados |
| 1.6.1 Preparação do material | Instrutor | Material concluído |
| 1.6.2 Treinamento das servidoras | Instrutor | Treinamento registrado |
| 1.7.1 Preparação da implantação | Gerente do projeto | Checklist concluído |
| 1.7.2 Implantação do sistema | Responsável técnico | Sistema instalado |
| 1.7.3 Aceite da solução | Coordenação da biblioteca | Aceite formalizado |

---

# Parte D — Escopo crescente

## D1 (6 pontos)

O total de horas de trabalho não previsto é:

```text
3 + 10 + 14 + 8 + 22 + 26 + 12 = 95 horas