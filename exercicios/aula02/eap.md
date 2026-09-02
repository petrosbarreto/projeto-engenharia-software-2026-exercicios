# EAP — SIGE-BIB (Sistema de Gestão de Acervo e Empréstimos)

Decomposição por **entregas**, três níveis, conforme `eap.puml`.

## C1 — Estrutura e estimativas

| Nível 1 | Nível 2 (entrega) | Nível 3 (pacote de trabalho) | Estimativa |
|---|---|---|---|
| 1. SIGE-BIB | **1.1 Gerência do Projeto** | 1.1.1 Plano de projeto | 24h |
| | | 1.1.2 Acompanhamento e controle de mudanças | 40h |
| | | 1.1.3 Encerramento e lições aprendidas | 16h |
| | | **Subtotal 1.1** | **80h** |
| | **1.2 Levantamento de Requisitos e Prototipação** | 1.2.1 Entrevistas com as servidoras | 16h |
| | | 1.2.2 Protótipo de telas | 32h |
| | | 1.2.3 Validação do protótipo com as servidoras | 8h |
| | | **Subtotal 1.2** | **56h** |
| | **1.3 Módulo de Catálogo Online (OPAC)** | 1.3.1 Busca e filtros | 48h |
| | | 1.3.2 Interface responsiva | 40h |
| | | 1.3.3 Testes do módulo OPAC | 16h |
| | | **Subtotal 1.3** | **104h** |
| | **1.4 Módulo de Circulação** | 1.4.1 Empréstimo, devolução e renovação | 64h |
| | | 1.4.2 Reserva e cálculo de multas | 48h |
| | | 1.4.3 Testes do módulo de circulação | 24h |
| | | **Subtotal 1.4** | **136h** |
| | **1.5 Módulo de Autosserviço** | 1.5.1 Reservas online pelo estudante | 40h |
| | | 1.5.2 Renovação online | 32h |
| | | 1.5.3 Testes do módulo de autosserviço | 16h |
| | | **Subtotal 1.5** | **88h** |
| | **1.6 Migração de Dados do Sistema Legado** | 1.6.1 Extração e mapeamento da base de 2009 | 32h |
| | | 1.6.2 Script de conversão e carga | 40h |
| | | 1.6.3 Validação e auditoria dos dados migrados | 24h |
| | | **Subtotal 1.6** | **96h** |
| | **1.7 Inventário Físico do Acervo** *(não-software)* | 1.7.1 Conferência física dos 12.000 exemplares | 80h |
| | | 1.7.2 Relatório de divergências do inventário | 16h |
| | | **Subtotal 1.7** | **96h** |
| | **1.8 Infraestrutura e Backup** | 1.8.1 Configuração da rotina de backup automatizado | 16h |
| | | 1.8.2 Testes de restauração de backup | 8h |
| | | **Subtotal 1.8** | **24h** |
| | **1.9 Treinamento e Implantação** *(não-software)* | 1.9.1 Treinamento das servidoras | 16h |
| | | 1.9.2 Testes de aceitação com usuários | 24h |
| | | 1.9.3 Go-live e suporte na primeira semana | 40h |
| | | **Subtotal 1.9** | **80h** |
| | | **TOTAL DO PROJETO** | **760h** |

**Sobre os requisitos da C1:**

- 9 entregas no segundo nível (mínimo exigido: 7).
- Gerência do projeto presente em 1.1.
- Duas entregas que não são software: **1.7 Inventário Físico do Acervo** (conferência manual do acervo pelo Setor de Patrimônio) e **1.9 Treinamento e Implantação** (capacitação presencial e suporte de virada, não desenvolvimento).
- Todo pacote de trabalho está entre 8h e 80h (menor: 1.2.3 e 1.8.2, com 8h; maior: 1.7.1, com 80h).
- **Regra dos 100%:** cada nó de nível 2 é a soma exata dos seus pacotes de nível 3 (conferido na coluna "Subtotal"), e o total do projeto (760h) é a soma dos nove subtotais. Nenhum pacote de nível 3 pertence a mais de uma entrega, e não há trabalho fora da árvore — o backup (1.8) e o inventário (1.7), por exemplo, não foram "escondidos" dentro de nenhum módulo de software, o que seria uma violação da regra ao subestimar o esforço real dessas frentes.

---

## C2 — Dicionário de pacotes de trabalho

Critério de escolha de cada pacote: o de **maior estimativa** (o valor mais alto do projeto), o de **menor estimativa** (o valor mais baixo do projeto), um que **não é software** e um considerado **o mais arriscado** — este último por corresponder diretamente ao risco "corrupção ou incompatibilidade na migração dos dados legados", listado como principal risco no termo de abertura.

### 1.7.1 — Conferência física dos 12.000 exemplares pelo Setor de Patrimônio
*(critério: maior estimativa do projeto — 80h)*

| Campo | Descrição |
|---|---|
| Descrição | Conferência item a item do acervo físico, comparando os exemplares nas estantes com os registros do sistema legado, para identificar exemplares extraviados, danificados ou não catalogados. |
| Entrega | 1.7 Inventário Físico do Acervo |
| Responsável | Setor de Patrimônio, com apoio das servidoras |
| Estimativa | 80h |
| Predecessor | Nenhum bloqueante rígido — pode iniciar em paralelo ao desenvolvimento, logo após a aprovação do termo de abertura |
| Critério de conclusão | Planilha de conferência preenchida para os 12.000 exemplares, com relatório de divergências assinado pelo responsável do Setor de Patrimônio |
| Premissas | O Setor de Patrimônio disponibilizará equipe suficiente para concluir a conferência dentro do prazo do projeto; o acervo não será relocado fisicamente durante a conferência |
| Exclui | Etiquetagem física dos exemplares, tombamento patrimonial formal, correção dos registros no sistema (tratada em 1.7.2 e na migração) |

### 1.8.2 — Testes de restauração de backup
*(critério: menor estimativa do projeto — 8h, empatado com 1.2.3)*

| Campo | Descrição |
|---|---|
| Descrição | Execução de testes de restauração a partir dos backups automatizados, verificando integridade e completude dos dados restaurados em ambiente de homologação. |
| Entrega | 1.8 Infraestrutura e Backup |
| Responsável | Equipe de TI (Infraestrutura) |
| Estimativa | 8h |
| Predecessor | 1.8.1 Configuração da rotina de backup automatizado |
| Critério de conclusão | Restauração completa de um backup em homologação, com checksum validado e contagem de registros idêntica à base de origem |
| Premissas | O servidor institucional destinado ao backup já está disponível e configurado pela TI da universidade |
| Exclui | Definição de política de retenção de longo prazo, contratação de armazenamento em nuvem adicional |

### 1.9.1 — Treinamento das servidoras
*(critério: pacote que não é software)*

| Campo | Descrição |
|---|---|
| Descrição | Capacitação prática das 3 servidoras no uso do sistema (circulação, catálogo e inventário), com simulações de atendimento real. |
| Entrega | 1.9 Treinamento e Implantação |
| Responsável | Gerente do Projeto / Equipe de TI, com participação das servidoras |
| Estimativa | 16h |
| Predecessor | 1.4.3 Testes do módulo de circulação; 1.3.3 Testes do módulo OPAC |
| Critério de conclusão | As 3 servidoras realizam, sem apoio da equipe de TI, um ciclo completo de empréstimo, devolução, renovação e aplicação de multa em ambiente de homologação |
| Premissas | As servidoras terão disponibilidade de horário para o treinamento sem prejuízo ao atendimento presencial |
| Exclui | Elaboração de manual impresso extenso; suporte pós-treinamento contínuo (tratado fora deste pacote) |

### 1.6.2 — Script de conversão e carga
*(critério: pacote mais arriscado — corresponde ao principal risco do termo de abertura)*

| Campo | Descrição |
|---|---|
| Descrição | Desenvolvimento do script que converte os dados extraídos da base legada de 2009 para o modelo de dados da nova plataforma e realiza a carga em homologação/produção. |
| Entrega | 1.6 Migração de Dados do Sistema Legado |
| Responsável | Equipe de Desenvolvimento (TI) |
| Estimativa | 40h |
| Predecessor | 1.6.1 Extração e mapeamento da base de 2009 |
| Critério de conclusão | Script executa a carga completa dos 12.000 títulos em homologação sem erros críticos, com log de execução disponível para auditoria |
| Premissas | A estrutura da base legada é suficientemente conhecida após o mapeamento; não há restrições de acesso ao sistema legado |
| Exclui | Correção manual de dados inconsistentes ou incompletos identificados após a carga (exclusão E5 da declaração de escopo, responsabilidade do Setor de Patrimônio/servidoras) |

---

## C3 — Verificação da EAP (ver também RESPOSTAS.md)

Resumo: todos os 25 pacotes de nível 3 passaram no teste do responsável nomeável e no teste do critério de verificação concreta, após um ajuste em 1.6.1 (ver detalhamento em RESPOSTAS.md, Parte C3).
