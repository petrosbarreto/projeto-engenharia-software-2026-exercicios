# Declaração de Escopo — Sistema de Gestão do Acervo e dos Empréstimos da Biblioteca

## 1. Inclusões

| ID | Inclusão |
|---|---|
| I1 | Levantamento dos requisitos da biblioteca |
| I2 | Modelagem dos dados necessários para o gerenciamento do acervo e dos empréstimos |
| I3 | Desenvolvimento ou configuração do novo sistema |
| I4 | Cadastro e consulta de títulos e exemplares |
| I5 | Cadastro dos usuários da biblioteca |
| I6 | Registro de empréstimos e devoluções |
| I7 | Controle da situação dos exemplares |
| I8 | Geração de relatórios básicos relacionados ao acervo e aos empréstimos |
| I9 | Migração dos dados existentes considerados necessários e aproveitáveis |
| I10 | Implementação e teste da rotina de backup automatizado |

## 2. Exclusões

| ID | Exclusão | Observação |
|---|---|---|
| E1 | Compra de leitores de código de barras | A aquisição não está prevista como responsabilidade da equipe do projeto e depende de decisão institucional sobre orçamento e responsabilidade. |
| E2 | Etiquetagem física dos 12.000 exemplares | A atividade física não está incluída entre as entregas do sistema e deverá ser providenciada pela biblioteca. |
| E3 | Contratação de uma quarta servidora | A contratação de pessoal não faz parte do projeto e não está prevista no Termo de Abertura. |
| E4 | Manutenção do sistema no ano seguinte à entrega | O projeto contempla implantação e acompanhamento inicial, mas não contempla manutenção contínua no ano seguinte. |
| E5 | Correção ou reconstrução manual de dados históricos incompletos | A premissa de que os dados necessários à migração estariam suficientemente completos não inclui a reconstrução manual de informações ausentes; os dados de origem deverão ser corrigidos ou validados pela biblioteca antes da migração. |

## 3. Entregas

| ID | Entrega |
|---|---|
| D1 | Plano do projeto aprovado |
| D2 | Documento de requisitos validado |
| D3 | Sistema de gestão do acervo e dos empréstimos |
| D4 | Base de dados migrada e validada |
| D5 | Treinamento das três servidoras concluído |
| D6 | Sistema implantado e aceito pela biblioteca |

## 4. Critérios de aceitação

| ID | Critério | Como se verifica |
|---|---|---|
| CA1 | O sistema deve permitir cadastrar e consultar títulos e exemplares. | Executar casos de teste de cadastro e consulta e verificar os registros apresentados. |
| CA2 | O sistema deve permitir registrar empréstimos e devoluções e calcular corretamente as multas previstas. | Executar casos de teste com empréstimo, devolução e atraso e comparar os resultados com valores previamente definidos. |
| CA3 | Os dados selecionados para migração devem estar disponíveis no novo sistema sem perda dos registros necessários. | Comparar uma amostra dos registros do sistema antigo com os registros correspondentes no novo sistema e registrar a validação. |
| CA4 | As três servidoras devem conseguir utilizar as funções principais do sistema após o treinamento. | Realizar um teste prático com cadastro, consulta, empréstimo e devolução, registrando o resultado de cada participante. |