# Documento de arquitetura

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**29/03/17**|  Bruno Matias Casas     | 0.1  |   Visão de Casos de Uso - Atores                        |  
|**29/03/17**|  Wallacy Braz | 0.2 | Visão Lógica|
|**29/03/17**|  Bruno Matias Casas | 0.3 | Diagrama de caso de uso |
-----

[1. Introdução](#1-introdução)
[2. Representação da Arquitetura](#2-representação-da-arquitetura)
[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)
[5. Visão Lógica](#5-visão-lógica)

-----


## 4. Visão de Casos de Uso

### 4.1 Atores

### 4.1.1 	Coordenador

O Coordenador pode logar no sistema, manter cadastro e solicitar alocações.

### 4.1.2 	SAA

O SAA pode logar no sistema, manter cadastro e gerenciar alocações.

### 4.1.3 	Secretaria de prefeitura

A secretaria pode logar no sistema, manter cadastro, aprovar cadastro e confirmar solicitação

### 4.2    Diagrama de caso de uso

![UFSCar_SAS](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/UseCase_Diagram_3.0.png)

## 5. Visão Lógica

<<<<<<< HEAD
### 5.2 Visão Geral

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


=======
O padrão arquitetural MVC separa a aplicação em três camadas: Model, View e Controller. Dentro da arquitetura essas camadas são implementadas por meio de três pacotes principais, de mesmo nome. Além destes se encontram pacotes de configurações. Nesta arquitetura, tanto a modelagem de dados, a interação do usuário e o processamento de requisições é designada a cada uma das camadas, Model, View e Controller respectivamente. A justificativa em separar a aplicação entre estes pacotes reside na fácil manutenibilidade, de forma que alterações feitas no layout da aplicação não alteram a modelagem de dados, e vice-versa.
A camada Model, o ‘M’ do MVC, fica responsável por realizar a modelagem das entidades às quais o sistema deseja guardar dados. Apesar dela possuir todos os recursos relativos à a manipulação dos dados, ela não tem autonomia para executá-los.
A View é a camada de interação com o usuário, responsável pela representação visual da Model. O acesso a Model é realizado através da Controller.
A Controller deve fazer a ligação entre a View e a Model, de maneira que receba as requisições do usuário e relacione a uma Model, retornando os dados à uma View. Ela deve tomar decisões de qual Model usar e quê pedidos foram solicitados a ela.
>>>>>>> cf9b4e5ef9e23c6246478ff95b096225e7ef66cd
