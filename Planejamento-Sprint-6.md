# 1. Introdução

**Número da _Sprint_**: 6

**Data de Início**: 03/06/2017

**Data de Término**: 10/06/2017

**Duração**: Uma semana

**Pontos Planejados**: 21

**Pontos Adicionados (Dívida)**: 13

-------
# 2. Papéis

**Scrum Master:**

* [Daniel Marques Rangel](https://github.com/danielmarques28)

**Tracker:**

* [Gesiel dos Santos Freitas](https://github.com/GesielFreitas)

**Product Owner:**

* [Vinicius da Silva Carvalho](https://github.com/vinisilvacar)

**Desenvolvedores:**

* [Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)
* [Bruno Matias Casas](https://github.com/Matias0422)
* [Caio Felipe Dias Nunes](https://github.com/CaioNunes)
* [Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)
* [Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)
* [Iasmin Santos Mendes](https://github.com/mendesiasmin)
* [João Paulo Busche da Cruz](https://github.com/jpbusche)
* [Lucas Andrade Oliveira](https://github.com/lucasandrad)
* [Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)
* [Vinicius Pinheiro da Silva Corrêa](https://github.com/vinypinheiro)

# 3. Histórias planejadas

## 3.1. [EP01FE01US05 - Solicitar alocação de sala](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/51) (8pt)

### 3.1.1. User Story

Eu como como coordenação desejo solicitar uma alocação de sala em outro departamento pertencente a um outro coordenador ou a área comum do Darcy Ribeiro pertencente a Prefeitura (PRC), para fim de alocar uma turma em uma sala que não é possível no meu departamento.

### 3.1.2. Critérios de Aceitação

* O usuário deve estar logado.
* O usuário coordenação deve mandar uma justificativa escrita da solicitação de alocação.
* A solicitação de alocação deve levar em conta a variável distância entre ala norte e sul.

### 3.1.3. Responsáveis

* [Iasmin Santos Mendes](https://github.com/mendesiasmin)
* [Vinicius da Silva Carvalho](https://github.com/vinisilvacar)
* [Vinicius Pinheiro da Silva Corrêa](https://github.com/vinypinheiro)

## 3.2. [EP01FE01US04 - Excluir alocação](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/52) (5pt)

### 3.2.1. User Story

Eu como coordenação ou Prefeitura desejo excluir uma alocação feita por mim antes, a fim de garantir a veracidade das alocações.

### 3.2.2. Critérios de Aceitação

* O usuário deve estar logado.
* O usuário pode escolher qual tipo de exclusão ele pode executar, como excluir alocações de um dia, de uma sala ou uma única alocação específica.

### 3.2.3. Responsáveis

* [Bruno Matias Casas](https://github.com/Matias0422)
* [Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)

## 3.2. [EP01FE03US15 - Gerar relatórios de alocação por prédio](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/54) (5pt)

### 3.2.1. User Story

Eu como coordenação ou PRC desejo gerar um relatório de alocação por prédio, com o objetivo de divulgar quais alocações estão ocorrendo nas salas de um determinado prédio.

### 3.2.2. Critérios de Aceitação

* O usuário deve estar logado.
* O relatório deve ser gerado em PDF.
* O usuário PRC pode gerar o relatório de qualquer prédio.
* O usuário coordenação pode gerar relatórios apenas referente ao seu prédio do seu departamento.

### 3.2.3. Responsáveis

* [Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)
* [João Paulo Busche da Cruz](https://github.com/jpbusche)

## 3.3. [EP02FE05US29 - Gerar relatório de turmas API](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/55) (3pt)

### 3.3.1. User Story

Eu como usuário externo ao sistema desejo saber quais turmas foram alocadas em uma determinada sala, para fim de utilizar as informações para divulgar em outro meio.

### 3.3.2. Critérios de Aceitação

* A API deve estar disponivel para quem ter o token de acesso.
* A API deve retornar dados em json.
* A API deve estar disponivel por verbo get.
* O token deve ser passado pelo header.

### 3.3.3. Responsáveis

* [Caio Felipe Dias Nunes](https://github.com/CaioNunes)
* [Lucas Andrade Oliveira](https://github.com/lucasandrad)

# 4. Histórias Adicionadas (Dívida)

## 4.1. [EP01FE01US02 - Visualizar alocação](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/25) (13pt)

### 4.1.1. User Story

Eu, como usuário desejo visualizar o que está alocado em um determinado horário com a finalidade de ter conhecimento sobre a atividade corrente naquele horário.

### 4.1.2. Critérios de Aceitação

* O usuário deve estar logado;
* Se a alocação for um projeto de extensão deve ser exibido o projeto de extensão, o responśavel, o número de vagas e a periodicidade do projeto;
* Se a alocação for uma turma deve ser exibido a turma, a disciplina, o departamento, número de vagas, cursos associados e recursos exigidos para a turma;
* Deve ser exibido todos os horários e dias relacionados a aquele projeto/turma;
* Se houver mais de uma turma associada a alocação, todas devem ser exibidas.

### 4.1.3. Responsáveis
* [Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)
* [Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)

# 5. Presença na reunião de Planejamento

|Presente|Membro|
|:------:|------|
|![presente](images/presente.png)|[Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)|
|![presente](images/presente.png)|[Bruno Matias Casas](https://github.com/Matias0422)|
|![ausente](images/ausente.png)|[Caio Felipe Dias Nunes](https://github.com/CaioNunes)|
|![presente](images/presente.png)|[Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)|
|![presente](images/presente.png)|[Daniel Marques Rangel](https://github.com/danielmarques28)|
|![presente](images/presente.png)|[Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)|
|![presente](images/presente.png)|[Gesiel dos Santos Freitas](https://github.com/GesielFreitas)|
|![presente](images/presente.png)|[Iasmin Santos Mendes](https://github.com/mendesiasmin)|
|![presente](images/presente.png)|[João Paulo Busche da Cruz](https://github.com/jpbusche)|
|![presente](images/presente.png)|[Lucas Andrade Oliveira](https://github.com/lucasandrad)|
|![presente](images/presente.png)|[Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)|
|![ausente](images/ausente.png)|[Vinícius da Silva Carvalho](https://github.com/vinisilvacar)|
|![presente](images/presente.png)|[Vinicius Pinheiro da Silva Correa](https://github.com/vinypinheiro)|

# 6. Quadro de conhecimento do Inicio da Sprint

![quadro de conhecimentos](images/Conhecimento_inicio_s6.jpg)

[Clique aqui para visualizar maior](images/Conhecimento_inicio_s6.jpg)
