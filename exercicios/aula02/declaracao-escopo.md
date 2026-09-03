# Declaração de Escopo — Biblioteca do Campus

## 2.1 Declaração de Escopo

### Inclusões

| ID | Inclusão                                       |
| -- | ---------------------------------------------- |
| I1 | Cadastro de usuários da biblioteca.            |
| I2 | Cadastro de títulos e exemplares do acervo.    |
| I3 | Registro de empréstimos e devoluções.          |
| I4 | Cálculo automático de multas por atraso.       |
| I5 | Relatório de obras em atraso.                  |
| I6 | Backup automatizado da base de dados.          |
| I7 | Migração dos 12.000 títulos do sistema antigo. |
| I8 | Treinamento das 3 servidoras da biblioteca.    |

### Exclusões

| ID | Exclusão                                         | Observação                                                                                                             |
| -- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| E1 | Manutenção do sistema no ano seguinte à entrega. | A manutenção após a entrega não está incluída no projeto contratado.                                                   |
| E2 | Etiquetagem física dos 12.000 exemplares.        | A atividade física de etiquetagem será responsabilidade da biblioteca.                                                 |
| E3 | Contratação de uma quarta servidora.             | A contratação de pessoal não faz parte do desenvolvimento ou implantação do sistema.                                   |
| E4 | Compra de leitores de código de barras.          | Considera-se como premissa que a biblioteca disponibilizará equipamentos compatíveis; a aquisição fica fora do escopo. |
| E5 | Integração com sistemas de outras bibliotecas.   | Integrações externas não foram previstas para esta versão e poderão ser avaliadas em um projeto futuro.                |

**Premissa frágil:** foi considerada inicialmente a premissa de que a biblioteca possuiria leitores de código de barras compatíveis. Como essa premissa pode não se confirmar, a compra dos equipamentos foi definida como exclusão do projeto, ficando a disponibilização dos equipamentos sob responsabilidade da biblioteca.

### Entregas

| ID | Entrega                                              |
| -- | ---------------------------------------------------- |
| D1 | Documento de requisitos e escopo aprovado.           |
| D2 | Sistema da biblioteca desenvolvido e configurado.    |
| D3 | Base de dados com os 12.000 títulos migrados.        |
| D4 | Relatório de testes e validação do sistema.          |
| D5 | Treinamento das 3 servidoras e manual de utilização. |
| D6 | Sistema implantado e termo de aceite da entrega.     |

### Critérios de Aceitação

| ID | Critério de aceitação                                                           | Como se verifica                                                                                            |
| -- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| C1 | O sistema deve permitir registrar empréstimos e devoluções corretamente.        | Realizar empréstimos e devoluções de teste e conferir os registros gerados.                                 |
| C2 | O cálculo de multas deve apresentar o valor correto conforme os dias de atraso. | Executar casos de teste com diferentes períodos de atraso e comparar com o cálculo esperado.                |
| C3 | Os 12.000 títulos devem ser migrados sem perda de informações.                  | Comparar a quantidade de registros da base antiga com a base migrada e verificar uma amostra dos registros. |
| C4 | O backup automatizado deve funcionar e permitir a recuperação dos dados.        | Executar um backup de teste e realizar uma restauração para confirmar a recuperação da base.                |
