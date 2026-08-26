## 1. Informações Básicas
* **Nome do Projeto:** Sistema de Gestão de Acervo e Empréstimos — Biblioteca Universitária (SIGE-BIB)
* **Autor / Gerente do Projeto:** Lázaro Alves Pereira da Silva
* **Data de Criação:** 25/08/2026
* **Versão:** 1.0

---

## 2. Justificativa e Problema a Resolver
Atualmente, a biblioteca atende 4.000 estudantes e gerencia 12.000 títulos utilizando um sistema desktop legado de 2009. Esse cenário apresenta alto risco operacional por rodar em uma única máquina, sem rotinas de backup automatizadas e com um fornecedor extinto, inviabilizando suporte. A falha do equipamento resultará na perda do histórico de empréstimos e paralisação do atendimento, além de sobrecarregar as 3 servidoras com processos manuais.

---

## 3. Objetivos do Projeto
* Desenvolver e implantar uma plataforma web centralizada para gestão de acervo, catálogo online e controle de empréstimos/devoluções até 15/12/2026.
* Reduzir o tempo médio de atendimento no balcão de 3 minutos para no máximo 45 segundos por transação.
* Reduzir em 60% o atendimento presencial para renovações através do catálogo online.
* Garantir 100% dos dados cobertos por rotinas de backup diário automático em nuvem/servidor central.

---

## 4. Escopo Declarado (O que será feito)
* Módulo de catálogo online (OPAC) responsivo para consulta pública de títulos pelos estudantes.
* Módulo de circulação para as servidoras (empréstimo, devolução, renovação, reserva e aplicação de suspensão/multa).
* Módulo de inventário e auditoria do acervo físico.
* Módulo e script de migração de dados para extração e conversão da base do sistema legado de 2009.
* Módulo de autosserviço para alunos realizarem reservas e renovações online.
* Rotina automatizada de backup com envio para servidor institucional.

---

## 5. Fora do Escopo (O que NÃO será feito)
* Integração automática com sistemas de pagamento online para cobrança de multas.
* Aquisição ou instalação de infraestrutura física de catálogo por RFID ou portais antifurto.
* Aplicativo móvel nativo (iOS / Android) — o sistema será apenas Web Responsivo.
* Digitalização do conteúdo interno dos livros (gerenciamento apenas do acervo físico e metadados).

---

## 6. Principais Envolvidos (Stakeholders)
* **Patrocinador (Sponsor):** Direção-Geral do Campus Universitário.
* **Usuários Finais:** As 3 servidoras da biblioteca, 4.000 estudantes de graduação/pós-graduação e corpo docente.
* **Equipe de Desenvolvimento e TI:** Departamento de Tecnologia da Informação (TI) da universidade.
* **Setor de Patrimônio:** Responsável pela auditoria, tombamento e inventário físico dos 12.000 exemplares.

---

## 7. Marcos Previstos (Milestones)
1. **Aprovação do Termo de Abertura:** 01/09/2026
2. **Conclusão da Migração e Levantamento do Banco Legado:** 25/09/2026
3. **Aprovação do Protótipo de Telas pelas Servidoras:** 15/10/2026
4. **Entrega do Módulo de Migração e Testes de Dados:** 05/11/2026
5. **Testes de Aceitação e Treinamento do Pessoal:** 20/11/2026
6. **Lançamento / Entrega do Sistema (Go-Live):** 01/12/2026

---

## 8. Principais Riscos
* **Corrupção ou incompatibilidade na migração dos dados legados:** Falha ao extrair a base antiga do sistema de 2009, exigindo imagens de segurança prévias e scripts de validação.
* **Quebra do único hardware atual antes da transição:** Perda de dados recentes antes da entrega, mitigada por backups diários emergenciais em drive externo.
* **Resistência das servidoras à mudança de fluxo:** Dificuldade de adaptação ao novo sistema, mitigada pela participação ativa na prototipagem e treinamentos práticos.