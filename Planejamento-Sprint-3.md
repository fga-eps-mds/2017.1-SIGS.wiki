# 1. Introdução
**Número da _Sprint_**: 3

**Data de Início**: 13/05/2017

**Data de Término**: 20/05/2017

**Duração**: Uma semana

**Pontos Planejados**: 6

**Pontos Adicionados (Dívida)**: 34

-------
# 2. Papéis
**Scrum Master:**
* [Vinicius Pinheiro da Silva Correa](https://github.com/vinypinheiro)

**Tracker:**
* [João Paulo Busche da Cruz](https://github.com/jpbusche)

**Product Owner:**
* [Iasmin Santos Mendes](https://github.com/mendesiasmin)

**Desenvolvedores**
* [Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)
* [Bruno Matias Casas](https://github.com/Matias0422)
* [Caio Felipe Dias Nunes](https://github.com/CaioNunes)
* [Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)
* [Daniel Marques Rangel](https://github.com/danielmarques28)
* [Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)
* [Gesiel dos Santos Freitas](https://github.com/GesielFreitas)
* [Lucas Andrade Oliveira](https://github.com/lucasandrad)
* [Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)
* [Vinícius da Silva Carvalho](https://github.com/vinisilvacar)

# 3. Histórias planejadas

## 3.1. [EP01FE04US31 - Manter Categoria](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/30) (3pt)

### 3.1.1. User Story
Eu como Coordenação e PRC desejo categorizar minhas salas e turmas com a finalidade de ter conhecimento sobre os recursos, respectivamente, ofertados e necessários para cada uma delas.

### 3.1.2. Critérios de Aceitação
* O usuário deve estar logado
* A categoria deve conter um nome
* Somente a PRC pode criar, editar e excluir as categorias
* Deve ser possível adicionar categorias as salas
* Deve ser possível adicionar categorias as turmas
* Se uma categoria for excluída todas as turmas e salas associadas a ela devem perder essa categoria

### 3.1.3. Responsáveis
* [Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)
* [Bruno Matias Casas](https://github.com/Matias0422)

## 3.2. [EP01FE02US12 - Excluir turma](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/29) (1pt)

### 3.2.1. User Story
Eu como Coordenação desejo excluir uma turma, com a finalidade de garantir a consistência das disciplinas ofertadas.

### 3.2.2. Critérios de Aceitação
* O usuário deve estar logado
* Uma mensagem de confirmação alertando o usuário deve ser exibida
* Uma turma só pode ser excluída por um membro da Coordenação que pertença ao mesmo departamento da turma

### 3.2.3. Responsáveis
* [Lucas Andrade Oliveira](https://github.com/lucasandrad)

## 3.3. [EP01FE04US19 - Excluir sala](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/31) (3pt)

### 3.3.1. User Story
Eu como Coordenação e PRC desejo excluir uma sala com a finalidade de retirar salas indisponíveis para alocação do sistema.

### 3.3.2. Critérios de Aceitação
* A coordenação só pode excluir salas do seu próprio departamento
* A prefeitura só pode excluir salas do espaço comum
* Uma mensagem de confirmação deve ser exibida ao usuário

### 3.3.3. Responsáveis
* [Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)

# 4. Histórias Adicionadas (Dívida)

Na última reunião com a cliente houve uma mudança na regra de negocio o que resultou na mudança dessas histórias e de seus crotérios.

## 4.1. [EP01FE01US01 - Realizar alocação](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/24) (21pt)

### 4.1.1. User Story
Eu como membro do departamento desejo realizar alocação, com a finalidade de ofertar as disciplinas e extensões do meu departamento para os cursos da UnB.

### 4.1.2. Critérios de Aceitação
* O usuário deve estar logado
* A Coordenação só pode alocar salas que pertençam ao seu departamento
* A prefeitura só pode cadastrar Extensão para alocar na área comum
* A extensão deve ter periodicidade:
  * Diária
  * Semanal
  * Mensal
* Pode haver mais de uma turma alocada em uma sala no mesmo horário se essas turmas forem da mesma disciplina e se somado o número de vagas de cada turma, o valor não exceder a capacidade da sala.
* A menor unidade de tempo é 1h
* Os cursos diurnos devem ocorrer no horário de 8h às 18h, enquanto que os noturnos vão das 18h às 23h
* A periodicidade dos horários relacionados a uma turma é semanal
* A busca de sala deve levar em consideração as características da turma
* A busca de salas deve levar em consideração:
* A ala dos cursos relacionados a turma
* O número de vagas
* Os recursos definidos para a turma
* Turmas da mesma disciplina alocadas no mesmo horário*
* Caso o período de Alocação Global (Alocação e Ajuste de Alocação) for o vigente, não pode haver alocação de extensão entre as datas de início e fim do período letivo.
* Se não houver mais salas o sistema deve informar e direcionar para a EP01FE01US05

### 4.1.3 Responsáveis
* [Daniel Marques Rangel](https://github.com/danielmarques28)
* [Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)
* [Gesiel dos Santos Freitas](https://github.com/GesielFreitas)

## 4.2. [EP01FE01US02 - Visualizar alocação](https://github.com/fga-gpp-mds/2017.1-SIGS/issues/25) (13pt)
### 4.2.1. User Story
Eu, como usuário desejo visualizar o que está alocado em um determinado horário com a finalidade de ter conhecimento sobre a atividade corrente naquele horário.

### 4.2.2. Critérios de Aceitação
* O usuário deve estar logado;
* Se a alocação for um projeto de extensão deve ser exibido o projeto de extensão, o responśavel, o número de vagas e a periodicidade do projeto;
* Se a alocação for uma turma deve ser exibido a turma, a disciplina, o departamento, número de vagas, cursos associados e recursos exigidos para a turma;
* Deve ser exibido todos os horários e dias relacionados a aquele projeto/turma;
* Se houver mais de uma turma associada a alocação, todas devem ser exibidas.

### 4.2.3. Responsáveis
* [Caio Felipe Dias Nunes](https://github.com/CaioNunes)
* [Vinícius da Silva Carvalho](https://github.com/vinisilvacar)
* [Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)

# 5. Presença na reunião de Planejamento
|Presente|Membro|
|---|---|
|![presente](images/presente.png)|[Ateldy Borges Brasil Filho](https://github.com/ateldyfilho)|
|![presente](images/presente.png)|[Bruno Matias Casas](https://github.com/Matias0422)|
|![presente](images/presente.png)|[Caio Felipe Dias Nunes](https://github.com/CaioNunes)|
|![presente](images/presente.png)|[Carlos Enrique Rodrigues Aragon](https://github.com/carlosaragon)|
|![presente](images/presente.png)|[Daniel Marques Rangel](https://github.com/danielmarques28)|
|![presente](images/presente.png)|[Francisco Wallacy Coutinho Braz](https://github.com/wallacybraz)|
|![presente](images/presente.png)|[Gesiel dos Santos Freitas](https://github.com/GesielFreitas)|
|![presente](images/presente.png)|[Iasmin Santos Mendes](https://github.com/mendesiasmin)|
|![presente](images/presente.png)|[João Paulo Busche da Cruz](https://github.com/jpbusche)|
|![presente](images/presente.png)|[Lucas Andrade Oliveira](https://github.com/lucasandrad)|
|![presente](images/presente.png)|[Rodrigo Dadamos Lopes da Silva](https://github.com/Rdadamos)|
|![presente](images/presente.png)|[Vinícius da Silva Carvalho](https://github.com/vinisilvacar)|
|![presente](images/presente.png)|[Vinicius Pinheiro da Silva Correa](https://github.com/vinypinheiro)|

# 6. Quadro de conhecimento do Inicio da Sprint
![quadro de conhecimentos](images/Conhecimento_inicio_s3.jpg)
[Clique aqui para visualizar maior](images/Conhecimento_inicio_s3.jpg)

# 7. Mudanças
## 7.1. Repontuação do Backlog
A equipe notou que a pontuação inicial do project backlog não retratava a estimativa de esforço mais próxima do real e então optou pela repontuação de todo o backlog de modo que as histórias tenham uma pontuação mais próxima do esforço necessário.

## 7.2. Refatoração do Backlog
Na sprint passada foi encontrado um problema no entendimento do produto, onde em uma reunião com os stakeholders (coordenadora do curso de design, membro da prefeitura e membro do CPD), a _Product_ _Owner_ o _Scrum_ _Master_ e um membro do time que na sprint passada foste o _Product_ _Owner_ foi anotado todas as mudanças e então no planejamento dessa sprint o backlog do produto teve que ser refatorado.

## 7.3. Papéis

- **Product Owner:** Depois da reunião com a cliente foi definido que os processos seriam desenhados visando o sistema como um todo e não apenas focado nas histórias da _Sprint_ corrente. Portanto nesta sera feito pelo _Product_ _Owner_ os primeiros processos gerais. que podem ser localizados na aba [Processos](Processos-da-Sprint-3).
