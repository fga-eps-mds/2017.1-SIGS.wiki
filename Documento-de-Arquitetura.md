# Documento de arquitetura

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**29/03/17**|  Bruno Matias Casas     | 0.1  |   Visão de Casos de Uso - Atores                        |  
|**29/03/17**|  Wallacy Braz | 0.2 | Visão Lógica|
|**29/03/17**|  Bruno Matias Casas | 0.3 | Diagrama de caso de uso |
|**29/03/17**| Wallacy Braz | 0.3 | MVC no Ruby on Rails |
|**29/03/17**| Wallacy Braz | 0.4 | Representação da Arquitetura|
|**29/03/17**|  Bruno Matias Casas | 0.5 | Descrição dos Casos de Uso |
|**29/03/17**| Wallacy Braz |0.6| Introdução|
|**02/04/17**| Bruno Matias Casas |0.7| Refatoração - Descrição dos Casos de Uso |
|**04/04/17**| Bruno Matias Casas |1.0| Refatoração - Descrição dos Casos de Uso |
-----

[1. Introdução](#1-introdução)<br>
[2. Representação da Arquitetura](#2-representação-da-arquitetura)<br>
[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)<br>
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)<br>
[5. Visão Lógica](#5-visão-lógica)<br>

-----
## 1. Introdução

## 1.1   Finalidade

Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

## 1.2   Escopo

O presente documento limita-se a fornecer uma visão estrutural segundo a arquitetura que será utilizada pelo sistema . Nele, poderão ser visualizados os seguintes tipos de visões estruturais: A visão de caso de Uso, de Lógica, de Processo, de Implantação e finalmente de Implementação.  Além disso, buscará descrever as camadas segundo sua contextualização dentro da estrutura arquitetural.

### 1.3 Definições, Acrônimos e Abreviações

<ul>
	<li>MVC(Model View Controller): Arquitetura de software utilizado em sistemas que desejam separar a modelagem de dados, interface e processamento de requisições em camadas independentes.</li>
	<li>SAA(Secretaria de administração acadêmica) : Unidade acadêmica da Universidade de Brasília - UNB, responsável por administrar a admissão de de estudantes.</li>
	<li>Active View: Biblioteca do framework ruby, responsável por implementar o tratamento de requisições da view</li>
	<li>Active Controller: Biblioteca do framework ruby que implementa toda a camada Controller.</li>
	<li>Active Record: Biblioteca do framework ruby on rails que implementa operações da camada Model.</li>
</ul>

## 2. Representação da Arquitetura

O referido sistema fará uso do modelo arquitetural MVC. Nele a arquitetura é dividido entre três camadas. A primeira camada, Model, fica responsável pela modelagem de dados e por todas as interações relacionados aos dados. Já a segunda camada, a View, tem por objetivo tornar possível a interface do usuário com o sistema. Por último, a Controller é responsável por tratar as requisições do usuário e passar para as outras camadas, como é possível visualizar no seguinte diagrama:


![MVC Ruby on Rails](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/mvc_ruby_on_rails_flowchart.jpg)


## 4. Visão de Casos de Uso

### 4.1 Atores

### 4.1.1 	Coordenador

O Coordenador pode manter sessão, visualizar, editar e excluir usuário e solicitar alocação no sistema.

### 4.1.2 	SAA

O SAA pode manter sessão, visualizar, editar e excluir usuário, visualizar alocações, gerar relatório no sistema e solicitar realocação.

### 4.1.3 	Secretaria de prefeitura

A secretaria pode manter sessão, visualizar, editar e excluir usuário, aprovar cadastro, gerenciar alocação, manter disciplina, manter curso, gerenciar período de alocação, gerenciar usuário, importar sala e manter sala no sistema.

### 4.1.3    Usuário comum

O usuário comum pode solicitar um cadastro no sistema.

### 4.1.4    Sistema

O sistema pode gerar uma alocação parcial no sistema.

### 4.2   Diagrama de caso de uso

![UFSCar_SAS](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/UseCase_Diagram6.0.png)

### 4.3  Descrição dos Casos de Uso

<b>UC01 - Visualizar, editar e excluir usuário:</b><br>
Esse caso de uso permite com que todos os usuários com o cadastro aprovado, possam editar, remover e visualizar seus dados.
<br><b>UC02 - Manter sessão:</b><br>
Esse caso de uso permite a todos os usuários com o cadastro aprovado, possam se logar e deslogar do sistema.
<br><b>UC03 - Visualizar Alocação:</b><br>
Esse caso de uso permite ao SAA visualizarem as salas já alocadas a determinada disciplina e seus horários e dias referentes.
<br><b>UC04 - Solicitar Alocação:</b><br>
Esse caso de uso permite o coordenador solicitar disciplinas contendo seus atributos principais a fim de ser organizadas no processamento do software e alocadas parcialmente para serem aprovadas pela secretaria da prefeitura.
<br><b>UC05 - Confirmar Alocação:</b><br>
Esse caso de uso permite com que a secretaria da prefeitura possa confirmar um fluxo processado de todas as solicitações dos coordenadores dos cursos.
<br><b>UC06 - Aprovar cadastro:</b><br>
Esse caso de uso permite com que a secretaria da prefeitura possa aprovar uma solicitação de cadastro feita por um usuário.
<br><b>UC07 - Manter disciplina:</b><br>
Esse caso de uso permite com que a secretaria da prefeitura possa cadastrar, editar, remover e visualizar uma disciplina no sistema.
<br><b>UC08 - Manter curso:</b><br>
Esse caso de uso permite com que a secretaria da prefeitura possa cadastrar, editar, remover e visualizar um curso no sistema.
<br><b>UC09 - Manter sala:</b><br>
Esse caso de uso permite com que a secretaria da prefeitura possa cadastrar, editar, remover e visualizar uma sala no sistema.
<br><b>UC10 - Gerenciar alocação:</b><br>
Esse caso de uso permite a secretaria da prefeitura desalocar uma sala de uma disciplina,  alocar disciplinas em salas vazias e alterar qualquer instância de alocação.
<br><b>UC11 - Gerar alocação parcial:</b><br>
Esse caso de uso permite ao sistema gerar uma alocação parcial das salas baseado na solicitação dos coordenadores.
<br><b>UC12 - Gerenciar usuário:</b><br>
Esse caso de uso permite a secretaria da prefeitura remover cadastro ou alterar dados de usuários.
<br><b>UC13 - Gerenciar período de alocação:</b><br>
Esse caso de uso permite a secretaria da prefeitura gerenciar período de alocação de salas.
<br><b>UC14  - Importar sala:</b><br>
Esse caso de uso permite a secretaria da prefeitura importar uma planilha de salas para o sistema.
<br><b>UC15 - Gerar relatório:</b><br>
Esse caso de uso permite ao SAA gerar relatórios referente a alocação de sala.
<br><b>UC15 - Solicitar realocação:</b><br>
Esse caso de uso permite ao SAA solicitar uma realocação,com o fim de uma disciplina ja alocada ser realocada em outra sala.



## 5. Visão Lógica


### 5.1 Visão Geral

O padrão arquitetural MVC separa a aplicação em três camadas: Model, View e Controller. Dentro da arquitetura essas camadas são implementadas por meio de três pacotes principais, de mesmo nome. Além destes se encontram pacotes de configurações. Nesta arquitetura, tanto a modelagem de dados, a interação do usuário e o processamento de requisições é designada a cada uma das camadas, Model, View e Controller respectivamente. A justificativa em separar a aplicação entre estes pacotes reside na fácil manutenibilidade, de forma que alterações feitas no layout da aplicação não alteram a modelagem de dados, e vice-versa.
A camada Model, o ‘M’ do MVC, fica responsável por realizar a modelagem das entidades às quais o sistema deseja guardar dados. Apesar dela possuir todos os recursos relativos à a manipulação dos dados, ela não tem autonomia para executá-los.
A View é a camada de interação com o usuário, responsável pela representação visual da Model. O acesso a Model é realizado através da Controller.
A Controller deve fazer a ligação entre a View e a Model, de maneira que receba as requisições do usuário e relacione a uma Model, retornando os dados à uma View. Ela deve tomar decisões de qual Model usar e quê pedidos foram solicitados a ela.

### 5.2 MVC no Ruby on Rails

O dado sistema utilizará a arquitetura MVC utilizando o Framework Ruby on Rails. Este framework fornece todas as ferramentas necessárias à produção, manutenção e implementação de uma aplicação web. Ela segue uma hierarquia de pacotes bem determinada e se baseia em três bibliotecas principais: Active Record, Active View e Action Controller.

### 5.2.1 Estrutura de pacotes - Ruby on Rails

Em uma estrutura comum, os pacotes de uma aplicação Ruby on Rails se comportam da seguinte forma:

<ul>
	<li>app: Neste pacote estão os arquivos referentes a aplicação em si. É o pacote mais importante da aplicação, uma vez que guarda os pacotes referentes às camadas da MVC.</li>
	<li>bin: Neste pacote estão as ferramentas utilizadas durante a produção e manutenção da aplicação, como por exemplo a ferramenta rake, que cuida da interface com o Banco de Dados.</li>
	<li>config: Os arquivos de configuração se encontram neste pacote.</li>
	<li>db: Pacote que guarda configurações específicas referentes ao banco de dados.</li>
	<li>log: Arquivos de log.</li>
<ul/>
