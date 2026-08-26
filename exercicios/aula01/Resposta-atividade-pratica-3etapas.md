**Unidade Curricular:** Projeto e Engenharia de Software — UNIFG 2026/2
**Unidade de Aprendizagem 1:** Gerenciamento de Projetos de Software
**Entrega:** até a véspera da aula 02 · pull request `[Aula 01] Reisileny Reis`

# Atividade Prática — Aula 1

## Caso
A secretaria de educação quer que o Rota Escolar também emita a declaração de transporte que os responsáveis pedem para o Bolsa Família.

---

## Etapa 1 — Levantar interessados a partir de um caso

| Interessado              | O que quer / teme                                                                                |
|--------------------------|--------------------------------------------------------------------------------------------------|
| Responsável pelo aluno   | Quer facilidade para obter a declaração sem precisar ir à escola; teme erros que prejudiquem o benefício.                                                                                                                    
| Servidora da secretaria  | Quer automatizar o processo e reduzir retrabalho; teme aumento de carga de trabalho e falhas no sistema. 
| Diretor da escola        | Quer garantir que as declarações sejam emitidas corretamente; teme perda de controle sobre informações dos alunos.    
| Secretaria de Educação   | Quer integrar dados de transporte e Bolsa Família; teme problemas legais se o sistema emitir declarações incorretas. 

---

## Etapa 2 — Transformar objetivo vago em mensurável

| Objetivo vago             | Reescrita mensurável                                                                             |
|---------------------------|--------------------------------------------------------------------------------------------------|
| “sistema fácil de usar”   | O sistema deve permitir que 90% dos usuários realizem as principais tarefas, sem auxílio, após o treinamento.
| “relatórios rápidos”      | Os relatórios devem ser gerados em até 20 segundos após o comando. 
| “sistema confiável”       | O sistema deve executar corretamente suas funções em pelo menos 99% das operações realizadas, sem falhas ou perda de dados. 
| “funcionar na zona rural” | O sistema deve operar com conexão instável também em zonas rurais, com sincronização de 100%. 

---

## Etapa 3 — Rascunho do termo de abertura

1. **Justificativa:**  
   A Secretaria de Educação precisa integrar o controle de transporte escolar e emissão de declarações do Bolsa Família para reduzir retrabalho e garantir consistência de dados.

2. **Objetivo:**  
   Desenvolver um sistema que gerencie o transporte escolar e emita declarações de frequência para o Bolsa Família, com foco em usabilidade, confiabilidade e desempenho.

3. **Escopo preliminar:**  
   - Inclui: cadastro de alunos, rotas, veículos, frequência e emissão de relatórios e declarações.  
   - Exclui: controle de merenda, folha de pagamento e gestão de pessoal.  

4. **Resultados esperados:**  
   - Sistema fácil e intuitivo, que pelo menos 95% dos usuários operem sem ajuda após treinamento.  
   - Relatórios gerados em até 20 segundos.  
   - Sincronização funcional em áreas rurais com conexão instável e sincronização de 100%.  

5. **Marcos previstos**

| Marco                                         | Previsão  |
|-----------------------------------------------|-----------|
| Requisitos aprovados pela secretaria          | out/2026  |
| Arquitetura definida                          | nov/2026  |
| Primeira versão utilizável em uma rota-piloto | fev/2027  |
| Sistema em uso em todas as rotas              | mai/2027  |



6. **Restrições**
- Orçamento aprovado: R$ 180.000,00.  
- O sistema precisa registrar frequência sem conexão de internet, com sincronização posterior: 23 das 96 rotas não têm sinal de celular em pelo menos um trecho.  
- O período de matrícula (janeiro) e o início do ano letivo (fevereiro) são períodos de pico na secretaria; não haverá disponibilidade da equipe do município para validação nesses meses.  
- A emissão da declaração para o Bolsa Família deve seguir o modelo oficial exigido pelo programa, sem possibilidade de personalização local.  

---

7. **Premissas**
- A servidora responsável pela planilha atual estará disponível 4 horas por semana para esclarecer regras de negócio.  
- Os dados de endereço dos estudantes existem em formato digital na secretaria.  
- A malha viária do município está disponível no OpenStreetMap com precisão suficiente para cálculo de distância por trajeto.  
- O Ministério da Educação e o Bolsa Família aceitarão as declarações emitidas pelo sistema como válidas para comprovação de transporte escolar.  

---

8. **Riscos iniciais identificados**

| Risco                                              | Efeito se ocorrer                                                    |
|----------------------------------------------------|----------------------------------------------------------------------|
| Os endereços não estarem digitalizados             | Trabalho não previsto de digitação de 3.200 fichas                   |
| A servidora-chave se aposentar                     | Perda da única fonte das regras de negócio não escritas              |
| Mudança de gestão municipal em jan/2027            | Possível suspensão ou redirecionamento do projeto                    |
| Malha viária incompleta na zona rural              | Cálculo de elegibilidade impreciso                                   |
| Regras do Bolsa Família mudarem durante o projeto  | Necessidade de ajustes urgentes na emissão das declarações           |
| Falha na sincronização de dados em áreas rurais    | Declarações incorretas ou atrasadas, prejudicando benefícios das famílias |

---

9. **Interessados principais**
- Secretaria Municipal de Educação (patrocinadora)  
- Servidoras da secretaria (usuárias diretas)  
- Condutores e monitoras (usuários em campo)  
- Diretores das 19 escolas  
- Responsáveis pelos estudantes (beneficiários diretos da declaração para o Bolsa Família)  
- Tribunal de Contas do Estado (destinatário dos relatórios)  
- Ministério da Educação / Bolsa Família (destinatário final das declarações)  



