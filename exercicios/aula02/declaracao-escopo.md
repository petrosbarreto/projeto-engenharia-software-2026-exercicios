# B2


# Escopo do Projeto

## Inclusões

- **I1** – Tela de registro de empréstimo
- **I2** – Migração dos 12.000 títulos do sistema antigo
- **I3** – Cadastro e consulta de usuários (leitores) da biblioteca
- **I4** – Cálculo de multa por atraso
- **I5** – Backup automatizado da base
- **I6** – Etiquetagem física dos 12.000 exemplares
- **I7** – Treinamento das 3 servidoras
- **I8** – Manutenção do sistema no ano seguinte à entrega

## Exclusões

- **E1** – Compra de leitores de código de barras  
  **Observação:** depende de decisão ainda não tomada sobre a forma de registro (leitura óptica x digitação manual). Até essa decisão, o hardware fica fora do projeto.

- **E2** – Relatório de obras em atraso  
  **Observação:** não pertence ao domínio de um sistema de biblioteca; é de outro setor/sistema.

- **E3** – Contratação de uma quarta servidora  
  **Observação:** decisão de orçamento e quadro de pessoal, que cabe à gestão da biblioteca, não ao projeto.

- **E4** – Digitalização/catalogação prévia dos 12.000 títulos que ainda estão só em ficha física  
  **Observação:** a Lista 01 partiu da premissa de que o catálogo já estava pronto em planilha para importação. Na prática, parte do acervo só existe em fichas catalográficas físicas. Esse trabalho de catalogação fica de fora do escopo do projeto e é responsabilidade da biblioteca antes da migração.

- **E5** – Integração com meio de pagamento online para quitar multas  
  **Observação:** pagamento de multa continua presencial/manual, fora do escopo.

## Entregas

- **D1** – Módulo de registro de empréstimo
- **D2** – Módulo de devolução com cálculo automático de multa
- **D3** – Base de dados migrada com os 12.000 títulos
- **D4** – Rotina de backup automatizado configurada e em produção
- **D5** – Sessão de treinamento das 3 servidoras concluída
- **D6** – Manual de operação do sistema

## Critérios de Aceitação

### C1 – Registro de empréstimo

**Critério:** sistema registra um empréstimo em até 5 segundos.

**Como se verifica:** teste cronometrado com 10 registros consecutivos em ambiente de homologação.

### C2 – Migração dos títulos

**Critério:** migração dos 12.000 títulos sem perda de dados.

**Como se verifica:** contagem total pós-migração + checagem por amostragem de 5%, comparando sistema antigo x novo.

### C3 – Cálculo de multa

**Critério:** cálculo de multa correto conforme regra definida (ex.: R$ 1,00/dia de atraso).

**Como se verifica:** bateria de casos de teste com datas de devolução simuladas, cobrindo cenários no prazo, atraso e limite.

### C4 – Backup

**Critério:** backup executado diariamente sem falha.

**Como se verifica:** inspeção dos logs de execução por 7 dias consecutivos, confirmando sucesso em todos.