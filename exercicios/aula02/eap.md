# Parte C — Estrutura Analítica do Projeto (EAP)
## C1 — EAP completa

| Nível 1 | Nível 2 | Nível 3 | Estimativa (h) |
|----------|----------|----------|----------------|
| 1. Aplicativo de registro de atendimentos para agentes de saúde | 1.1 Gerência do projeto | 1.1.1 Plano de projeto | 24h |
|  |  | 1.1.2 Monitoramento e controle | 32h |
|  | 1.2 Levantamento de requisitos | 1.2.1 Entrevistas com agentes e coordenação | 24h |
|  |  | 1.2.2 Documento de requisitos aprovado | 16h |
|  | 1.3 Desenvolvimento do aplicativo | 1.3.1 Cadastro de domicílios | 40h |
|  |  | 1.3.2 Registro de visitas domiciliares | 48h |
|  |  | 1.3.3 Sincronização com sistema nacional | 56h |
|  |  | 1.3.4 Relatórios básicos | 32h |
|  |  | 1.3.5 Backup automatizado | 24h |
|  | 1.4 Migração de dados | 1.4.1 Planejamento da migração | 16h |
|  |  | 1.4.2 Execução da migração dos prontuários | 40h |
|  | 1.5 Treinamento dos agentes | 1.5.1 Preparação de material didático | 16h |
|  |  | 1.5.2 Sessões de treinamento presenciais | 32h |
|  | 1.6 Configuração de dispositivos | 1.6.1 Instalação e testes nos smartphones | 24h |
|  |  | 1.6.2 Validação de conectividade | 16h |
|  | 1.7 Documentação e entrega final | 1.7.1 Manual de uso e operação | 24h |
|  |  | 1.7.2 Entrega e aceite do sistema | 16h |

**Total estimado:** 552 horas  
**Regra dos 100%:** todos os pacotes de trabalho cobrem integralmente o escopo do projeto.

---

## C2 — Dicionário de pacotes de trabalho

| Campo | 1.3.3 Sincronização com sistema nacional | 1.2.2 Documento de requisitos aprovado | 1.5.2 Sessões de treinamento presenciais | 1.4.2 Execução da migração dos prontuários |
|--------|------------------------------------------|----------------------------------------|------------------------------------------|--------------------------------------------|
| **Critério de escolha** | Maior estimativa (56h) | Menor estimativa (16h) | Entrega não relacionada a software | Pacote mais arriscado |
| **Descrição** | Implementar comunicação segura e automática entre o aplicativo e o sistema nacional. | Consolidar e validar requisitos funcionais e não funcionais. | Realizar treinamento presencial com todos os agentes. | Migrar dados dos prontuários antigos para o novo sistema. |
| **Entrega** | Módulo de sincronização funcional e testado. | Documento aprovado pela coordenação. | Agentes capacitados e aptos a operar o aplicativo. | Base de dados migrada e validada. |
| **Responsável** | Desenvolvedor principal | Analista de requisitos | Coordenadora de treinamento | Equipe de TI municipal |
| **Estimativa** | 56h | 16h | 32h | 40h |
| **Predecessor** | 1.2.2 Documento de requisitos aprovado | 1.2.1 Entrevistas com agentes | 1.5.1 Preparação de material didático | 1.4.1 Planejamento da migração |
| **Critério de conclusão** | Teste de sincronização concluído com sucesso. | Aprovação formal pela coordenação. | Presença confirmada de todos os agentes. | Dados migrados sem erros e validados. |
| **Premissas** | Conectividade mínima disponível nas áreas visitadas. | Participação dos agentes nas entrevistas. | Disponibilidade dos agentes nos dias agendados. | Dados originais em formato digital. |
| **Exclui** | Integração com sistemas estaduais. | Funcionalidades de telemedicina. | Treinamento remoto. | Digitalização de prontuários em papel. |
---