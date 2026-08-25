# Respostas — Lista 01: Projeto de software
**Aluno:** EUDES PORTELA DA SILVA

---

## Parte A — Projeto e operação

### A1. Classificação
* **a) Manter o site da prefeitura no ar:** **Operação.** É trabalho contínuo, sem data para acabar (temporariedade).
* **b) Migrar o site da prefeitura para uma nova plataforma:** **Projeto.** Tem começo, meio, fim e entrega algo novo (unicidade).
* **c) Atender chamados de suporte:** **Operação.** Rotina do dia a dia que nunca para.
* **d) Implantar sistema de chamados:** **Projeto.** Esforço pontual para criar uma ferramenta nova.
* **e) Emitir folha de pagamento todo mês:** **Operação.** Tarefa repetitiva que roda em ciclo todo mês.
* **f) Trocar o sistema da folha de pagamento:** **Projeto.** Mudança grande com prazo e escopo fechados.
* **g) Digitalizar 3.200 fichas de alunos:** **Projeto.** Tem meta clara (3.200 fichas) e acaba quando fizer a última.
* **h) Conferir contas do transporte todo trimestre:** **Operação.** Rotina de fiscalização que se repete sempre.

### A2. O que falta saber
* **Item g (Digitalizar fichas):** Se for um mutirão para zerar a papelada antiga, é **Projeto**. Mas se todo mês chega um lote fixo de 3.200 fichas para escanear como rotina do setor, vira **Operação**.
* **Item h (Conferir contas):** É **Operação** porque é uma checagem de rotina. Só viraria **Projeto** se fosse o teste/piloto de um novo modelo de auditoria criado do zero.
* **Quem muda mais fácil:**  **item g**, pois digitalizar acervo costuma ter fim, mas pode virar trabalho repetitivo de balcão.

---

## Parte B — Por que projetos dão errado

### B1. Contramedidas para o Rota Escolar

#### Causa 1: Requisitos vagos
* **Como dá ruim:** A equipe acha que "ponto de ônibus" é só endereço com rua e número, esquecendo que na zona rural o ponto é "na porteira do Sr. Zé".
* **Contramedida:** Ir a campo em 2 rotas reais com os motoristas e anotar como eles realmente identificam as paradas.
* **Como validar:** Os motoristas assinam a lista de pontos e ninguém pede para mudar a estrutura do cadastro durante os testes.

#### Causa 2: Não ouvir quem vai usar
* **Como dá ruim:** Fazer o sistema focado em tela de computador quando o motorista da van só tem um celular fraco e 3G ruim.
* **Contramedida:** Fazer testes quinzenais com o protótipo direto no celular dos próprios motoristas.
* **Como validar:** Ver se os motoristas conseguem usar a tela sozinhos (mais de 90% de sucesso sem ajuda) nos testes.

#### Causa 3: Escopo crescendo sem controle (Scope Creep)
* **Como dá ruim:** A Secretaria pedir para controlar também o combustível e a oficina da van no meio do projeto.
* **Contramedida:** Regra clara: qualquer ideia nova precisa de um pedido formal, avaliando se vai atrasar o projeto e se o chefe aprova o custo extra.
* **Como validar:** Nenhuma linha de código nova entra no sistema sem estar no documento oficial aprovado.

#### Causa 4: Prazos fora da realidade
* **Como dá ruim:** Prometer o sistema pronto para o início das aulas sem calcular o tempo de cadastrar aluno por aluno.
* **Contramedida:** Calcular os prazos usando o histórico de outros projetos e dividir a entrega em partes menores (MVPs).
* **Como validar:** Acompanhar toda semana se o ritmo de entregas da equipe bate com a margem de erro estimada.

### B2. Por que aprender a parte técnica se a maioria dos erros não é técnica?
É simples: a má gestão mata o projeto **antes** dele ser entregue (com brigas, atrasos e falta de dinheiro). Já a falta de técnica mata o sistema **depois** que ele é entregue. 

Se você fizer uma arquitetura ruim, sem padrões e com código bagunçado, o sistema até pode ser lançado no prazo, mas vai virar uma "colcha de retalhos". Qualquer alteração pequena vai quebrar o sistema inteiro e gerar um monte de bugs. A gestão garante que a gente faça o projeto certo; a engenharia de software garante que a gente faça o sistema do jeito certo, sem virar um pesadelo de manter depois.

---

## Parte C — Metas claras e mensuráveis

### C1. Deixando os objetivos mensuráveis

* **a) "Fácil de usar"**
  * *Como medir:* 80% das servidoras devem conseguir cadastrar um aluno em menos de 5 minutos logo na primeira tentativa, sem pedir ajuda ao suporte.
  * *Quem dá a informação:* As próprias servidoras em testes de uso.
* **b) "Gerar relatórios rápido"**
  * *Como medir:* O relatório mensal de rotas deve carregar na tela em no máximo 3 segundos.
  * *Quem dá a informação:* A equipe de TI/Infraestrutura.
* **c) "Sistema confiável"**
  * *Como medir:* O sistema tem que ficar no ar 99,5% do tempo no horário de expediente e dar menos de 1 erro grave a cada 1.000 acessos.
  * *Quem dá a informação:* O pessoal de servidores/redes da Prefeitura.
* **d) "Funcionar bem na zona rural"**
  * *Como medir:* O app deve salvar tudo offline no caminho e sincronizar todos os dados em até 1 minuto quando pegar sinal de internet.
  * *Quem dá a informação:* Os motoristas do transporte escolar.

### C2. Exemplo do que acontece com meta vaga
Pegue o item *a* ("fácil de usar"). Se ficar vago assim, no final do projeto os programadores vão dizer: *"O sistema tá pronto, a tela tá linda e intuitiva!"*. Já as servidoras vão reclamar: *"Ficou horrível, tem que clicar em dez lugares pra fazer uma coisa simples!"*. Como não combinaram um teste com números no começo, vira uma briga de opinião, o cliente fica irritado e ninguém entra em acordo.

---

## Parte D — Atrasos e prazos

### D1. O que aconteceu no Rota Escolar?

* **a) "Descobrimos que os endereços estão em fichas de papel."**
  * *O que é:* **Apareceu trabalho novo.** Ninguém sabia do estado real dos papéis.
  * *O que fazer:* Negociar mais prazo ou tirar alguma outra função secundária para dar tempo de digitar tudo.
* **b) "As reuniões estão demorando o dobro do tempo esperativo."**
  * *O que é:* **A estimativa estava errada.** Calcularam mal a velocidade das conversas.
  * *O que fazer:* Aceitar a realidade e recalcular as datas das próximas etapas sem tentar atropelar o processo.
* **c) "A servidora chave entrou em férias de 20 dias."**
  * *O que é:* **Depende!** Se as férias já estavam marcadas e a equipe de TI não checou, foi **estimativa errada** de quem planejou. Se ela tirou licença surpresa, foi um **bloqueio externo**.
  * *O que fazer:* Avisar o chefe, pausar essa parte do projeto e colocar a equipe para adiantar outras coisas enquanto ela não volta.

### D2. Colocar mais gente em projeto atrasado (Lei de Brooks)
Achar que contratar 3 pessoas vai salvar um projeto atrasado é uma armadilha clássica. Isso costuma piorar tudo por dois motivos:
1. **Perda de tempo treinando:** Quem já está no projeto e sabe o que fazer vai ter que parar de codar para ensinar os novatos.
2. **Excesso de conversa:** Com mais gente, aumenta o número de reuniões, alinhamentos e confusão no código. Em vez de andar rápido, o time perde tempo se coordenando.

---

## Parte E2 — Olhando para o meu próprio Termo de Abertura

* **Premissa mais arriscada:** Achar que os servidores da faculdade vão aguentar rodar o sistema novo. Se isso for mentira, o projeto para na hora de lançar por falta de máquina.
* **Parte mais difícil de escrever:** Definir as datas dos **Marcos Previstos**, porque dar prazos antes de detalhar cada função da tela é puro chute.
* **Pergunta ao patrocinador:** *"Podemos tirar o sistema antigo do ar por um final de semana inteiro para passar os dados para o novo?"*

---

## Parte F — Caso real de projeto público que deu ruim

* **Projeto:** Modernização de sistemas / cadastros de Detran estadual (processos auditados pelo TCU).
* **Custo e Prazo:** Cerca de R$ 14,5 milhões previstos para 2 anos.
* **Desfecho:** O contrato foi cancelado depois de vários aditivos de dinheiro e mais de 3 anos de atraso. O sistema entregue travava direto e não foi aceito.
* **Causas da aula que apareceram:** Requisitos vagos (regras mudando o tempo todo), prazos irrealistas e falta de testes com quem usa o sistema na ponta.
* **Fonte:** Relatório de Auditoria de TI do Tribunal de Contas da União — TCU ([https://portal.tcu.gov.br](https://portal.tcu.gov.br)).

---

## Declaração de Uso de Assistente de IA

Em conformidade com as orientações da Unidade Curricular, declara-se que esta atividade contou com o auxílio do assistente de IA (Gemini) nas seguintes partes e formatos:

1. **Partes A, B, C e D:** Utilizado para estruturação inicial do raciocínio, brainstorming de contramedidas reais para o projeto Rota Escolar e revisão de clareza textual.
2. **Parte E1 (Termo de Abertura):** Utilizado como ferramenta de apoio para a formatação do documento no padrão Project Charter e verificação de interessados.
3. **Parte F:** Auxílio na pesquisa e síntese de relatórios públicos de auditoria em TI (TCU).

*Nota:* Todas as decisões, classificações, justificativas e estimativas registradas nos artefatos desta entrega foram revisadas, compreendidas e validadas por mim, sendo de minha inteira responsabilidade a defesa técnica de qualquer escolha apresentada.
