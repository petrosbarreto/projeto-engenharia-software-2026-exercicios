# Parte B — Declaração de escopo
## B1 — Declaração de escopo completa

### Inclusões

| #  | Item                                                                 |
|----|----------------------------------------------------------------------|
| I1 | Cadastro de domicílios com informações de moradores e localização geográfica. |
| I2 | Registro digital das visitas domiciliares realizadas pelos agentes.  |
| I3 | Sincronização automática dos dados com o sistema nacional do Ministério da Saúde. |
| I4 | Relatórios básicos de atendimentos mensais e indicadores de cobertura. |
| I5 | Treinamento dos 14 agentes comunitários para uso do aplicativo.      |
| I6 | Migração dos prontuários existentes para o novo sistema.             |
| I7 | Configuração inicial dos smartphones utilizados pelos agentes.       |
| I8 | Manual de uso e documentação técnica do aplicativo.                  |

---

### Exclusões

| #  | Item                                               | Observação                                                                 |
|----|----------------------------------------------------|-----------------------------------------------------------------------------|
| E1 | Integração com sistemas estaduais de saúde         | Fora do escopo inicial; depende de convênio futuro com o estado.           |
| E2 | Funcionalidades de telemedicina                    | Não previstas no orçamento; poderão ser objeto de projeto futuro.          |
| E3 | Manutenção do aplicativo após o primeiro ano       | Será contratada separadamente pela Secretaria Municipal de Saúde.          |
| E4 | Aquisição de novos smartphones                     | Premissa de uso dos dispositivos já existentes; compra não prevista.       |
| E5 | Digitalização de prontuários em papel antigos      | Premissa frágil: nem todos os registros estão digitalizados; responsabilidade da secretaria. |

---

### Entregas

| #  | Entrega                                                                 |
|----|--------------------------------------------------------------------------|
| D1 | Aplicativo móvel funcional para registro de atendimentos domiciliares.  |
| D2 | Base de dados migrada e sincronizada com o sistema nacional.             |
| D3 | Relatórios mensais de visitas e cobertura populacional.                  |
| D4 | Treinamento concluído com todos os agentes aptos a operar o sistema.     |
| D5 | Manual de uso e documentação técnica entregue à secretaria.              |
| D6 | Configuração inicial dos dispositivos e validação de conectividade.     |

---

### Critérios de aceitação

| #  | Critério de aceitação                                           | Como se verifica                                                |
|----|------------------------------------------------------------------|-----------------------------------------------------------------|
| C1 | 100% dos atendimentos registrados digitalmente em até 6 meses.   | Comparação entre registros manuais e digitais.                  |
| C2 | Sincronização dos dados concluída em até 24 horas após registro. | Teste de envio e confirmação no sistema nacional.               |
| C3 | Redução de 80% no tempo de digitação manual na unidade.          | Medição de tempo antes e depois da implantação.                 |
| C4 | Taxa de falha inferior a 1% nas operações de envio de dados.     | Relatórios de erro gerados pelo sistema.                        |

---