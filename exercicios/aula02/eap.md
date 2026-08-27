# EAP — Sistema de Gestão do Acervo e dos Empréstimos da Biblioteca

## C1 — Estrutura da EAP

A EAP foi estruturada por entregas, e não por fases do ciclo de vida. O projeto é dividido em sete entregas principais no segundo nível, incluindo a gerência do projeto e entregas que não são software.

| Nível | Código | Entrega / pacote de trabalho | Estimativa |
|---:|---|---|---:|
| 1 | 1 | Biblioteca do Campus | — |
| 2 | 1.1 | Gerência do projeto | — |
| 3 | 1.1.1 | Plano do projeto | 24h |
| 3 | 1.1.2 | Monitoramento e controle | 40h |
| 3 | 1.1.3 | Encerramento e relatório final | 8h |
| 2 | 1.2 | Requisitos aprovados | — |
| 3 | 1.2.1 | Entrevistas com as servidoras | 16h |
| 3 | 1.2.2 | Especificação dos requisitos | 32h |
| 3 | 1.2.3 | Validação dos requisitos | 16h |
| 2 | 1.3 | Sistema da biblioteca | — |
| 3 | 1.3.1 | Cadastro e consulta do acervo | 40h |
| 3 | 1.3.2 | Cadastro dos usuários | 24h |
| 3 | 1.3.3 | Empréstimos e devoluções | 48h |
| 3 | 1.3.4 | Cálculo de multas | 32h |
| 3 | 1.3.5 | Relatórios de acervo e empréstimos | 40h |
| 3 | 1.3.6 | Backup automatizado | 24h |
| 2 | 1.4 | Base de dados migrada | — |
| 3 | 1.4.1 | Preparação dos dados | 32h |
| 3 | 1.4.2 | Migração dos 12.000 títulos | 56h |
| 3 | 1.4.3 | Validação da migração | 24h |
| 2 | 1.5 | Ambiente operacional preparado | — |
| 3 | 1.5.1 | Configuração do ambiente | 24h |
| 3 | 1.5.2 | Configuração de acessos e rede | 16h |
| 2 | 1.6 | Treinamento concluído | — |
| 3 | 1.6.1 | Preparação do material | 16h |
| 3 | 1.6.2 | Treinamento das servidoras | 24h |
| 2 | 1.7 | Implantação e aceite | — |
| 3 | 1.7.1 | Preparação da implantação | 24h |
| 3 | 1.7.2 | Implantação do sistema | 24h |
| 3 | 1.7.3 | Aceite da solução | 16h |

## Regra dos 100%

| Nó | Verificação |
|---|---|
| 1. Biblioteca do Campus | As sete entregas do segundo nível cobrem todo o trabalho previsto no projeto: gerência, requisitos, sistema, dados, ambiente, treinamento e implantação/aceite. |
| 1.1 Gerência do projeto | Plano, monitoramento/controle e encerramento cobrem o trabalho de gerenciamento do projeto. |
| 1.2 Requisitos aprovados | Entrevistas, especificação e validação cobrem a produção e aprovação dos requisitos. |
| 1.3 Sistema da biblioteca | Cadastro do acervo, usuários, empréstimos, multas, relatórios e backup cobrem as funcionalidades previstas. |
| 1.4 Base de dados migrada | Preparação, migração e validação cobrem o trabalho necessário para a entrega da base migrada. |
| 1.5 Ambiente operacional preparado | Configuração do ambiente e configuração de acessos/rede cobrem a preparação operacional. |
| 1.6 Treinamento concluído | Preparação do material e treinamento cobrem a capacitação das servidoras. |
| 1.7 Implantação e aceite | Preparação, implantação e aceite cobrem a colocação da solução em operação e sua aceitação formal. |

## Observação sobre as entregas não software

As entregas **1.5 Ambiente operacional preparado** e **1.6 Treinamento concluído** não são software. Elas foram incluídas na EAP porque fazem parte do trabalho necessário para disponibilizar e colocar a solução em funcionamento.

---

# C2 — Dicionário da EAP

## 1.4.2 — Migração dos 12.000 títulos

**Critério de escolha:** pacote de trabalho com a maior estimativa da EAP.

- **Descrição:** Transferir para o novo sistema os 12.000 títulos selecionados do sistema antigo.
- **Entrega:** Base de dados migrada.
- **Responsável:** Analista de dados.
- **Estimativa:** 56h.
- **Predecessor:** 1.4.1 Preparação dos dados.
- **Critério de conclusão:** Os dados selecionados para migração devem estar disponíveis no novo sistema e a execução da migração deve estar registrada.
- **Premissas:** Os dados necessários estarão disponíveis para extração e tratamento.
- **Exclui:** Correção ou reconstrução manual de dados históricos incompletos ou inexistentes na origem.

## 1.1.3 — Encerramento e relatório final

**Critério de escolha:** pacote de trabalho com a menor estimativa da EAP.

- **Descrição:** Formalizar o encerramento administrativo do projeto e consolidar seus resultados.
- **Entrega:** Relatório final do projeto e registro de encerramento.
- **Responsável:** Gerente do projeto.
- **Estimativa:** 8h.
- **Predecessor:** 1.7.3 Aceite da solução.
- **Critério de conclusão:** Relatório final produzido, documentação encerrada e registro formal de encerramento realizado.
- **Premissas:** A solução terá sido formalmente aceita pela biblioteca.
- **Exclui:** Manutenção corretiva e evolução do sistema após o encerramento do projeto.

## 1.6.2 — Treinamento das servidoras

**Critério de escolha:** pacote de trabalho que não é software.

- **Descrição:** Capacitar as três servidoras para utilizar as principais funções do sistema da biblioteca.
- **Entrega:** Três servidoras treinadas.
- **Responsável:** Instrutor do projeto.
- **Estimativa:** 24h.
- **Predecessor:** 1.6.1 Preparação do material.
- **Critério de conclusão:** Treinamento realizado e registros de participação concluídos.
- **Premissas:** As três servidoras estarão disponíveis nas datas programadas.
- **Exclui:** Treinamento de funcionários contratados após o encerramento do projeto.

## 1.3.3 — Empréstimos e devoluções

**Critério de escolha:** pacote considerado o mais arriscado por tratar do fluxo central de operação da biblioteca e das principais regras de negócio.

- **Descrição:** Implementar os controles de empréstimo e devolução dos exemplares.
- **Entrega:** Funcionalidade de empréstimos e devoluções disponível.
- **Responsável:** Desenvolvedor responsável pelo módulo.
- **Estimativa:** 48h.
- **Predecessor:** 1.2.3 Validação dos requisitos e 1.3.1 Cadastro e consulta do acervo.
- **Critério de conclusão:** Casos de empréstimo e devolução executados com resultados corretos e registrados nos testes.
- **Premissas:** As regras de empréstimo e devolução serão validadas pela biblioteca antes da implementação definitiva.
- **Exclui:** Controle de empréstimos entre bibliotecas de outras instituições, que constitui uma possível mudança futura de escopo.