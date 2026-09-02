# EAP — Sistema de Empréstimo da Biblioteca do Campus

## Estrutura (3 níveis)

- **1. Biblioteca do Campus**
  - **1.1 Gerência do projeto**
    - 1.1.1 Plano de projeto
    - 1.1.2 Acompanhamento e controle (relatórios semanais de status)
    - 1.1.3 Encerramento e lições aprendidas
  - **1.2 Requisitos**
    - 1.2.1 Entrevistas com as servidoras
    - 1.2.2 Especificação dos requisitos funcionais
    - 1.2.3 Validação dos requisitos com a biblioteca
  - **1.3 Migração da base de dados**
    - 1.3.1 Extração dos dados do sistema antigo
    - 1.3.2 Tratamento e padronização dos 12.000 registros
    - 1.3.3 Carga e validação na nova base
  - **1.4 Etiquetagem física dos exemplares** *(não-software)*
    - 1.4.1 Impressão das etiquetas de código de barras
    - 1.4.2 Colagem das etiquetas nos 12.000 exemplares
    - 1.4.3 Conferência de etiquetagem por amostragem
  - **1.5 Módulo de empréstimo e devolução**
    - 1.5.1 Tela de registro de empréstimo
    - 1.5.2 Tela de devolução com cálculo de multa
    - 1.5.3 Testes unitários e de integração do módulo
  - **1.6 Backup automatizado**
    - 1.6.1 Configuração da rotina de backup
    - 1.6.2 Testes de restauração
  - **1.7 Treinamento das servidoras** *(não-software)*
    - 1.7.1 Elaboração do material de treinamento
    - 1.7.2 Sessões de treinamento com as 3 servidoras
    - 1.7.3 Avaliação pós-treinamento
  - **1.8 Documentação e encerramento**
    - 1.8.1 Manual de operação do sistema
    - 1.8.2 Termo de aceite e entrega final

## Tabela de estimativas (pacotes de trabalho, nível 3)

| Código | Pacote de trabalho | Estimativa |
|---|---|---|
| 1.1.1 | Plano de projeto | 24h |
| 1.1.2 | Acompanhamento e controle | 40h |
| 1.1.3 | Encerramento e lições aprendidas | 12h |
| 1.2.1 | Entrevistas com as servidoras | 16h |
| 1.2.2 | Especificação dos requisitos funcionais | 24h |
| 1.2.3 | Validação dos requisitos com a biblioteca | 8h |
| 1.3.1 | Extração dos dados do sistema antigo | 20h |
| 1.3.2 | Tratamento e padronização dos 12.000 registros | 40h |
| 1.3.3 | Carga e validação na nova base | 16h |
| 1.4.1 | Impressão das etiquetas de código de barras | 12h |
| 1.4.2 | Colagem das etiquetas nos 12.000 exemplares | 64h |
| 1.4.3 | Conferência de etiquetagem por amostragem | 8h |
| 1.5.1 | Tela de registro de empréstimo | 40h |
| 1.5.2 | Tela de devolução com cálculo de multa | 32h |
| 1.5.3 | Testes unitários e de integração do módulo | 24h |
| 1.6.1 | Configuração da rotina de backup | 16h |
| 1.6.2 | Testes de restauração | 12h |
| 1.7.1 | Elaboração do material de treinamento | 16h |
| 1.7.2 | Sessões de treinamento com as 3 servidoras | 12h |
| 1.7.3 | Avaliação pós-treinamento | 8h |
| 1.8.1 | Manual de operação do sistema | 20h |
| 1.8.2 | Termo de aceite e entrega final | 8h |

**Total geral: 472h**

## Regra dos 100%

Cada entrega de nível 2 decompõe exatamente o escopo do seu pai — nenhum pacote de nível 3 descreve trabalho fora da entrega em que está, e a soma dos pacotes de cada entrega cobre integralmente essa entrega (nem mais, nem menos). O mesmo vale entre o nível 1 e o nível 2: as 8 entregas, juntas, cobrem 100% do escopo do projeto definido na declaração de escopo (Parte B), sem sobreposição entre elas.

## Dicionário de pacotes de trabalho (C2)

### 1.4.2 — Colagem das etiquetas nos 12.000 exemplares
*Critério de escolha: maior estimativa da EAP (64h).*

| Campo | Conteúdo |
|---|---|
| Descrição | Colar fisicamente a etiqueta de código de barras em cada um dos 12.000 exemplares do acervo, seguindo o padrão definido em 1.4.1. |
| Entrega | 1.4 Etiquetagem física dos exemplares |
| Responsável | Servidoras da biblioteca, com apoio de estagiários (se disponíveis) |
| Estimativa | 64h |
| Predecessor | 1.4.1 Impressão das etiquetas de código de barras |
| Critério de conclusão | 12.000 exemplares com etiqueta afixada, conferidos contra a lista de tombamento |
| Premissas | O acervo físico está acessível nas estantes durante o período de etiquetagem; não há empréstimos concorrentes que retirem exemplares da biblioteca nesse período |
| Exclui | Reimpressão de etiquetas danificadas após a colagem inicial; etiquetagem de exemplares adquiridos após o fechamento do escopo |

### 1.2.3 — Validação dos requisitos com a biblioteca
*Critério de escolha: menor estimativa da EAP (8h), entre os pacotes empatados nesse valor — escolhido por ser o "portão de decisão" que libera o início do desenvolvimento.*

| Campo | Conteúdo |
|---|---|
| Descrição | Apresentar o documento de requisitos funcionais às servidoras e obter aprovação formal antes do início do desenvolvimento. |
| Entrega | 1.2 Requisitos |
| Responsável | Analista de requisitos do projeto |
| Estimativa | 8h |
| Predecessor | 1.2.2 Especificação dos requisitos funcionais |
| Critério de conclusão | Documento de requisitos assinado (ou aprovado por e-mail) pela responsável da biblioteca |
| Premissas | As 3 servidoras têm disponibilidade de agenda para uma reunião de validação |
| Exclui | Levantamento de novos requisitos não previstos na especificação original (tratado como mudança de escopo) |

### 1.7.2 — Sessões de treinamento com as 3 servidoras
*Critério de escolha: pacote que não é software — seu produto é um serviço de capacitação presencial, não um artefato de sistema.*

| Campo | Conteúdo |
|---|---|
| Descrição | Conduzir as sessões práticas de treinamento no sistema com as 3 servidoras, cobrindo registro, devolução e consulta. |
| Entrega | 1.7 Treinamento das servidoras |
| Responsável | Analista/desenvolvedor responsável pelo módulo, com apoio da gerência do projeto |
| Estimativa | 12h |
| Predecessor | 1.5.3 Testes unitários e de integração do módulo; 1.7.1 Elaboração do material de treinamento |
| Critério de conclusão | Lista de presença das 3 servidoras assinada ao final das sessões |
| Premissas | O sistema já está estável em ambiente de homologação no momento do treinamento |
| Exclui | Suporte contínuo pós-treinamento (tratado em 1.8, manual de operação, e no contrato de manutenção) |

### 1.3.2 — Tratamento e padronização dos 12.000 registros
*Critério de escolha: pacote mais arriscado — depende da qualidade real dos dados do sistema antigo, que é desconhecida até a extração, podendo gerar retrabalho não estimado.*

| Campo | Conteúdo |
|---|---|
| Descrição | Padronizar campos, corrigir inconsistências e remover duplicidades nos 12.000 registros extraídos do sistema antigo, preparando-os para carga na nova base. |
| Entrega | 1.3 Migração da base de dados |
| Responsável | Desenvolvedor responsável pela migração |
| Estimativa | 40h |
| Predecessor | 1.3.1 Extração dos dados do sistema antigo |
| Critério de conclusão | Base tratada com 100% dos campos obrigatórios preenchidos e 0 duplicidades, validado por script de checagem |
| Premissas | O sistema antigo permite exportação completa dos dados; o volume de inconsistências é administrável dentro da estimativa |
| Exclui | Correção de dados que exijam contato individual com o usuário/leitor para confirmação de cadastro |
