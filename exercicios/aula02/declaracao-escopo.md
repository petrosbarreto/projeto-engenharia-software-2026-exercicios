DECLARAÇÃO DE ESCOPO — SIGE-BIB
Versão 1.0 · 27 de agosto de 2026 · aprovada pela Direção-Geral do Campus Universitário

## 1. Inclusões

| # | Item |
|---|---|
| I1 | Módulo de catálogo online (OPAC) responsivo para consulta pública |
| I2 | Módulo de circulação: empréstimo, devolução, renovação, reserva, suspensão e cálculo de multa |
| I3 | Módulo de autosserviço para reservas e renovações pelos estudantes |
| I4 | Rotina de backup automatizado diário, com envio a servidor institucional |
| I5 | Módulo de inventário e auditoria do acervo físico |
| I6 | Script e processo de migração dos dados do sistema legado de 2009 |
| I7 | Treinamento das 3 servidoras no uso do novo sistema |
| I8 | Prototipação de telas com validação das servidoras antes do desenvolvimento |

As inclusões cobrem tanto o **produto** (I1–I5: o que o sistema fará depois de pronto, usado continuamente pelas servidoras e estudantes) quanto o **projeto** (I6–I8: o trabalho necessário para entregá-lo, que não sobrevive como funcionalidade depois do go-live — ninguém "usa" a migração ou o treinamento em janeiro de 2027).

## 2. Exclusões

| # | Item | Observação |
|---|---|---|
| E1 | Integração automática com sistemas de pagamento online para cobrança de multas | O recebimento de multas continua manual, na tesouraria/secretaria, como hoje. Avaliação de conformidade de pagamentos (PCI, gateways) não faz parte deste projeto. |
| E2 | Aquisição de leitores de código de barras e demais equipamentos físicos (RFID, antifurto) | Aquisição de hardware é tratada em processo de compra separado, conduzido por TI/Setor de Patrimônio. O sistema é preparado para recebê-los, mas a compra não é entrega deste projeto. |
| E3 | Aplicativo móvel nativo (iOS/Android) | O sistema é entregue apenas como aplicação web responsiva. Caso uma avaliação futura demonstre necessidade, o app nativo será tratado como projeto à parte. |
| E4 | Etiquetagem física dos 12.000 exemplares do acervo | Atividade manual de responsabilidade do Setor de Patrimônio, parte do processo de tombamento — não é desenvolvimento de software. Pode ocorrer em paralelo, sem bloquear a entrega do sistema. |
| E5 | Correção manual de registros do acervo que permanecerem inconsistentes após a migração automatizada | **Decorre de premissa frágil do termo de abertura** (ver justificativa abaixo). Fica sob responsabilidade do Setor de Patrimônio e das servidoras, em paralelo à auditoria do inventário (I5), sem bloquear o go-live. |

**Sobre E5 — o movimento da premissa frágil.** O termo de abertura não declara premissas à parte, mas trata a migração dos 12.000 títulos como uma extração e carga direta do sistema legado de 2009 — uma aposta não verificada de que a base de origem está íntegra o suficiente para isso. O próprio termo já continha os dois sinais de que essa aposta era frágil: listava como risco principal a "corrupção ou incompatibilidade na migração dos dados legados", e previa um módulo de "inventário e auditoria do acervo físico" — o que só faz sentido se houver desconfiança de que o cadastro diverge do acervo real.

```
termo de abertura:  premissa  → "os dados do legado de 2009 estão íntegros e completos"
                                 (aposta não verificada)
                     risco     → "corrupção ou incompatibilidade na migração dos dados legados"

lista 02:            verificou-se que a premissa era FRÁGIL
                      decisão   → exclusão E5, com o trabalho atribuído
                                  ao Setor de Patrimônio e às servidoras
```

Diante disso, a exclusão E5 assume explicitamente que parte dos registros migrados chegará inconsistente e tira essa correção do escopo de desenvolvimento — o mesmo ciclo de "premissa não verificada → risco → decisão de escopo" usado em aula para os endereços não digitalizados.

## 3. Entregas

| # | Entrega |
|---|---|
| D1 | Protótipo de interface aprovado pelas servidoras |
| D2 | Módulo de catálogo online (OPAC) implantado |
| D3 | Módulo de circulação implantado |
| D4 | Módulo de autosserviço implantado |
| D5 | Base de dados migrada e auditada |
| D6 | Servidoras treinadas e sistema em operação (go-live) |

## 4. Critérios de aceitação do projeto

| # | Critério | Como se verifica |
|---|---|---|
| C1 | Tempo médio de atendimento no balcão ≤ 45 segundos por transação | Cronometragem de amostra de 30 transações reais durante a semana de testes de aceitação, comparada com a linha de base de 3 minutos declarada no termo de abertura |
| C2 | Redução de 60% no atendimento presencial para renovações | Comparação entre o número de renovações presenciais no mês anterior ao go-live e no mês seguinte, extraído do log do módulo de circulação |
| C3 | 100% dos dados de acervo e empréstimos cobertos por backup diário automático | Inspeção dos logs de execução da rotina de backup por 7 dias consecutivos, confirmando execução e integridade (checksum) de cada backup gerado |
| C4 | Migração completa e íntegra dos 12.000 títulos do sistema legado | Script de validação comparando contagem de registros entre base legada e base nova, mais amostragem manual de 5% dos títulos, com divergência máxima tolerada de 0% na contagem |
| C5 | As 3 servidoras concluem, sem apoio da equipe de TI, um ciclo completo de empréstimo, devolução, renovação e aplicação de multa | Avaliação prática ao final do treinamento (I7), com observação direta e lista de presença/desempenho assinada |

O critério C5 não é sobre software — é sobre as pessoas que vão operá-lo. Treinar as servidoras é escopo do projeto (I7), e por isso tem critério de aceitação próprio: um sistema tecnicamente perfeito que as 3 servidoras não sabem operar não atinge os objetivos do termo de abertura (reduzir o tempo de atendimento, por exemplo, depende diretamente de C5 estar satisfeito).
