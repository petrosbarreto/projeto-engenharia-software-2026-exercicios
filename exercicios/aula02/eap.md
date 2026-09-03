# EAP — Biblioteca do Campus

## 1. Estrutura Analítica do Projeto

A EAP foi organizada por entregáveis, seguindo a regra dos 100%, de forma que todo o trabalho necessário para entregar o projeto esteja representado.

### 1.1 Gerência do projeto

* **1.1.1 Plano de projeto e acompanhamento [24h]**
* **1.1.2 Controle de mudanças e reuniões [16h]**

### 1.2 Requisitos

* **1.2.1 Entrevistas com as servidoras [16h]**
* **1.2.2 Documento de requisitos aprovado [24h]**

### 1.3 Sistema da biblioteca

* **1.3.1 Cadastro de usuários e acervo [32h]**
* **1.3.2 Empréstimos e devoluções [40h]**
* **1.3.3 Cálculo de multas [24h]**
* **1.3.4 Relatório de obras em atraso [24h]**
* **1.3.5 Backup automatizado [24h]**

### 1.4 Migração de dados

* **1.4.1 Preparação da base antiga [16h]**
* **1.4.2 Migração dos 12.000 títulos [40h]**
* **1.4.3 Validação da base migrada [24h]**

### 1.5 Testes e validação

* **1.5.1 Testes funcionais [32h]**
* **1.5.2 Correção dos problemas encontrados [40h]**
* **1.5.3 Aceite do sistema [16h]**

### 1.6 Implantação

* **1.6.1 Instalação e configuração do sistema [16h]**
* **1.6.2 Configuração do ambiente de produção [16h]**

### 1.7 Treinamento e documentação

* **1.7.1 Manual de utilização [16h]**
* **1.7.2 Treinamento das 3 servidoras [16h]**

## 2. Tabela de estimativas

| Pacote de trabalho                   | Estimativa |
| ------------------------------------ | ---------: |
| Plano de projeto e acompanhamento    |        24h |
| Controle de mudanças e reuniões      |        16h |
| Entrevistas com as servidoras        |        16h |
| Documento de requisitos aprovado     |        24h |
| Cadastro de usuários e acervo        |        32h |
| Empréstimos e devoluções             |        40h |
| Cálculo de multas                    |        24h |
| Relatório de obras em atraso         |        24h |
| Backup automatizado                  |        24h |
| Preparação da base antiga            |        16h |
| Migração dos 12.000 títulos          |        40h |
| Validação da base migrada            |        24h |
| Testes funcionais                    |        32h |
| Correção dos problemas encontrados   |        40h |
| Aceite do sistema                    |        16h |
| Instalação e configuração do sistema |        16h |
| Configuração do ambiente de produção |        16h |
| Manual de utilização                 |        16h |
| Treinamento das 3 servidoras         |        16h |

## 3. Dicionário da EAP

### 3.1 Empréstimos e devoluções

* **Descrição:** Implementação das funcionalidades para registrar empréstimos e devoluções de exemplares.
* **Entrega:** Funcionalidade de empréstimos e devoluções.
* **Responsável:** Desenvolvedor responsável pelo sistema.
* **Estimativa:** 40h.
* **Predecessor:** Documento de requisitos aprovado.
* **Critério de conclusão:** Empréstimos e devoluções realizados corretamente nos testes.
* **Premissas:** Regras de empréstimo foram definidas e aprovadas.
* **Exclui:** Integração com sistemas de outras bibliotecas.

**Critério de escolha:** É um dos pacotes com maior estimativa de esforço.

### 3.2 Aceite do sistema

* **Descrição:** Realização da validação final do sistema junto às servidoras da biblioteca.
* **Entrega:** Termo de aceite do sistema.
* **Responsável:** Gerente do projeto.
* **Estimativa:** 16h.
* **Predecessor:** Testes funcionais e correções concluídos.
* **Critério de conclusão:** Sistema validado e aceite formalmente pela biblioteca.
* **Premissas:** As servidoras estarão disponíveis para realizar a validação.
* **Exclui:** Manutenção do sistema após a entrega.

**Critério de escolha:** É um dos pacotes com menor estimativa de esforço.

### 3.3 Treinamento das 3 servidoras

* **Descrição:** Capacitação das servidoras para utilização do sistema da biblioteca.
* **Entrega:** Servidoras treinadas e registro do treinamento.
* **Responsável:** Analista responsável pela implantação.
* **Estimativa:** 16h.
* **Predecessor:** Sistema implantado e manual de utilização concluído.
* **Critério de conclusão:** As três servidoras participarem do treinamento e demonstrarem conhecimento das principais funções.
* **Premissas:** As servidoras estarão disponíveis nos horários definidos.
* **Exclui:** Treinamento de novos funcionários contratados posteriormente.

**Critério de escolha:** É um pacote de trabalho não relacionado diretamente ao desenvolvimento de software.

### 3.4 Migração dos 12.000 títulos

* **Descrição:** Transferência dos dados dos títulos do sistema antigo para a nova solução.
* **Entrega:** Base migrada e validada.
* **Responsável:** Analista de dados.
* **Estimativa:** 40h.
* **Predecessor:** Preparação da base antiga.
* **Critério de conclusão:** Os registros migrados forem conferidos e considerados válidos.
* **Premissas:** A base antiga estará disponível e poderá ser exportada.
* **Exclui:** Etiquetagem física dos exemplares.

**Critério de escolha:** É um dos pacotes de maior esforço e apresenta risco elevado por envolver grande volume de dados.
