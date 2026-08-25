# Termo de Abertura — Sistema de Gestão do Acervo e Empréstimos da Biblioteca

## 1. Justificativa

A biblioteca do campus atende aproximadamente 4.000 estudantes e possui um acervo de cerca de 12.000 títulos. Atualmente, o controle dos livros e dos empréstimos é feito por um sistema desktop de 2009 que funciona em apenas uma máquina.

O problema é que esse sistema já é antigo, o fornecedor encerrou as atividades e não existe mais suporte oficial. Além disso, não existe um backup automático dos dados.

Isso acaba deixando a biblioteca dependente de um sistema antigo e cria um risco grande caso aconteça algum problema no computador onde ele está instalado.

Por isso, o projeto tem como principal finalidade substituir o sistema atual por uma solução mais segura e adequada para a realidade da biblioteca.

## 2. Objetivo

Desenvolver e colocar em funcionamento um novo sistema para controlar o acervo e os empréstimos da biblioteca, permitindo que as três servidoras consigam realizar as principais atividades da rotina, como cadastrar livros, registrar empréstimos e devoluções, fazer reservas e consultar informações.

A ideia é substituir o sistema atual sem interromper por muito tempo o atendimento aos estudantes.

## 3. Resultados esperados mensuráveis

* Pelo menos **99% dos registros válidos do acervo que forem selecionados para migração deverão ser importados corretamente** para o novo sistema.
* Pelo menos **90% das servidoras deverão conseguir realizar as cinco principais tarefas do sistema sem ajuda da equipe de desenvolvimento** durante o teste de aceitação.
* Durante os testes, **100% dos empréstimos e devoluções realizados deverão ficar registrados corretamente**.
* Os principais relatórios definidos pela biblioteca deverão aparecer em **até 5 segundos em pelo menos 95% das solicitações**.
* O sistema deverá realizar **pelo menos um backup automático por dia**.
* Antes da implantação definitiva, deverá ser realizado pelo menos **um teste de restauração de backup com resultado positivo**.
* O sistema deverá alcançar **99,5% de disponibilidade mensal**, sem considerar manutenções que tenham sido avisadas anteriormente.

## 4. Escopo preliminar

### O que faz parte do projeto

O sistema deverá possuir:

* Cadastro dos livros e outros itens do acervo.
* Cadastro dos exemplares.
* Cadastro dos usuários da biblioteca.
* Registro de empréstimos.
* Registro de devoluções.
* Controle de reservas.
* Consulta dos empréstimos.
* Consulta da disponibilidade dos livros.
* Relatórios básicos sobre o acervo e os empréstimos.
* Controle de acesso das pessoas que utilizam o sistema.
* Migração dos dados válidos do sistema antigo.
* Backup automático.
* Treinamento inicial das três servidoras.
* Implantação do novo sistema.
* Testes antes da entrada em produção.

### O que não faz parte do projeto

Para evitar que o projeto fique maior do que o necessário, ficam fora do escopo:

* Aplicativo de celular para os estudantes.
* Integrações com outros sistemas que não sejam necessárias para o funcionamento básico da biblioteca.
* Compra de computadores novos para os estudantes.
* Sistema completo de pagamento de multas.
* Gestão financeira da instituição.
* Digitalização do conteúdo dos livros.
* Criação de uma biblioteca digital.
* Implantação do sistema em outros campi.
* Manutenção e desenvolvimento de novas funcionalidades depois do encerramento deste projeto.

## 5. Marcos previstos

| Marco                                          | Previsão        |
| ---------------------------------------------- | --------------- |
| Aprovação do termo de abertura                 | Semana 1        |
| Levantamento dos requisitos                    | Até a semana 3  |
| Validação dos requisitos                       | Semana 3        |
| Definição da arquitetura                       | Semana 5        |
| Protótipo das principais telas                 | Semana 7        |
| Desenvolvimento das principais funcionalidades | Até a semana 12 |
| Primeira migração de teste                     | Semana 14       |
| Testes do sistema                              | Semana 16       |
| Teste de aceitação com as servidoras           | Semana 18       |
| Treinamento das servidoras                     | Semana 19       |
| Implantação do sistema                         | Semana 20       |
| Encerramento do projeto                        | Semana 21       |

## 6. Restrições

* A biblioteca possui apenas três servidoras que poderão participar diretamente do projeto.
* O acervo possui aproximadamente 12.000 títulos, o que torna uma conferência manual de todos os dados mais demorada.
* O sistema atual funciona em apenas uma máquina.
* O fornecedor do sistema antigo encerrou as atividades.
* A biblioteca não pode ficar muito tempo sem conseguir realizar empréstimos e devoluções.
* O projeto deverá respeitar o orçamento aprovado pela instituição.
* A implantação precisa ser planejada para não prejudicar o atendimento aos estudantes.
* A solução deverá funcionar dentro da infraestrutura de tecnologia disponível no campus, a não ser que alguma aquisição seja aprovada.

## 7. Premissas

* As três servidoras estarão disponíveis para participar das entrevistas e dos testes.
* Será possível obter os dados do sistema antigo para realizar a migração.
* A biblioteca conseguirá fornecer as regras atuais de empréstimos, devoluções e reservas.
* Haverá uma pessoa responsável pela biblioteca para tomar decisões e validar as funcionalidades.
* Os computadores utilizados pela biblioteca terão condições de acessar o novo sistema.
* Os dados atuais dos usuários poderão ser identificados durante a migração.
* A instituição permitirá que o novo sistema seja testado antes de substituir definitivamente o sistema antigo.

## 8. Riscos iniciais

| Risco                                                           | Possível consequência                                                          | Como tentar evitar                                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| Os dados do sistema antigo estarem incompletos ou errados       | A migração pode trazer informações incorretas para o novo sistema.             | Fazer uma análise dos dados antes da migração definitiva.                                           |
| O computador onde está o sistema antigo apresentar defeito      | A biblioteca pode ficar sem acesso ao sistema atual.                           | Fazer uma cópia dos dados antes de iniciar a migração.                                              |
| Não existir backup atual                                        | Uma falha pode causar perda dos dados.                                         | Criar uma cópia de segurança antes de qualquer mudança.                                             |
| As regras da biblioteca não estarem bem documentadas            | O novo sistema pode ser desenvolvido de uma forma diferente da rotina real.    | Conversar com as servidoras e registrar as regras durante o levantamento.                           |
| As servidoras não terem tempo para participar                   | O levantamento e os testes podem atrasar.                                      | Marcar as reuniões com antecedência e definir uma responsável principal.                            |
| As servidoras terem dificuldade para se adaptar ao novo sistema | Elas podem continuar usando controles paralelos ou ter dificuldades na rotina. | Envolver as servidoras desde o início e realizar treinamento.                                       |
| Problemas durante a migração                                    | Pode ser necessário refazer parte do trabalho e atrasar a implantação.         | Fazer uma migração de teste antes da definitiva.                                                    |
| Problemas na infraestrutura durante a implantação               | A biblioteca pode ficar temporariamente sem o sistema.                         | Fazer a implantação de forma controlada e manter o sistema antigo preservado até a validação final. |

## 9. Interessados

Os principais interessados no projeto são:

* **Patrocinador do projeto:** responsável por aprovar o projeto e os recursos necessários.
* **Coordenação da biblioteca:** responsável por definir prioridades e validar se o sistema atende à biblioteca.
* **Três servidoras da biblioteca:** serão as principais usuárias do sistema e participarão dos testes.
* **Estudantes:** utilizam os serviços da biblioteca e serão diretamente afetados pelas melhorias ou problemas do novo sistema.
* **Equipe de TI:** ficará responsável por questões relacionadas à infraestrutura, acesso, segurança e implantação.
* **Equipe de desenvolvimento:** responsável por analisar, desenvolver, testar e documentar o sistema.
* **Responsável pelo patrimônio da instituição:** é um interessado que pode ser facilmente esquecido, mas que pode precisar acompanhar a identificação e o controle dos itens do acervo.
* **Gestão acadêmica:** tem interesse em garantir que os estudantes continuem tendo acesso aos serviços da biblioteca.
* **Responsável pela segurança dos dados:** deve acompanhar questões relacionadas ao acesso e à proteção das informações dos usuários.
* **Usuários do sistema antigo:** podem ajudar a equipe a entender como algumas situações são tratadas atualmente e quais informações precisam ser mantidas durante a mudança.

---

# Leitura crítica do termo de abertura

A premissa que mais me preocupa é a de que os dados do sistema antigo poderão ser extraídos e usados na migração.

Se isso não for possível, o impacto pode ser grande porque são aproximadamente 12.000 títulos. A equipe poderia precisar cadastrar muita coisa manualmente, o que aumentaria o tempo do projeto e talvez também o custo.

A parte que achei mais difícil de montar foi a dos resultados mensuráveis. É fácil escrever que o sistema precisa ser "rápido", "seguro" ou "fácil de usar", mas transformar essas características em números que façam sentido é mais complicado.

Isso também mostra que ainda existem coisas sobre a rotina da biblioteca que eu precisaria entender melhor. Por exemplo, seria importante saber quanto tempo as servidoras consideram aceitável para realizar um empréstimo ou gerar um relatório.

Se eu pudesse conversar com o patrocinador, perguntaria:

**"Qual é o principal problema que vocês querem resolver com a troca do sistema atual?"**

A resposta ajudaria a definir melhor as prioridades do projeto. Se o maior problema for o risco de perder os dados, por exemplo, o backup e a migração seriam prioridades maiores. Se o problema principal for o atendimento aos estudantes, talvez a facilidade e a velocidade do sistema tenham mais peso.