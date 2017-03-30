# Documento de arquitetura

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**29/03/17**|  Bruno Matias Casas     | 0.1  |   Visão de Casos de Uso - Atores                        |  
|**29/03/17**|  Wallacy Braz | 0.2 | Visão Lógica|
|**29/03/17**|  Bruno Matias Casas | 0.3 | Diagrama de caso de uso |
-----

[1. Introdução](#1-introdução)
[1.1 Finalidade](#1.1-finalidade)
[1.2 Escopo](#1.2-escopo)
[1.3 Definições,Acrônimos e Abreviações](#1.3-definições,acrônimos-e-abreviações)
[2. Representação da Arquitetura](#2-representação-da-arquitetura)
[3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)
[4.1 Realizações de Casos de Uso](#4.1-realizações-de-casos-de-uso)
[5 Visão Lógica](#5-visão-lógica)
[5.1 Visão geral](#5.1-visão-geral)
[5.2 MVC no Ruby on Rails](#5.2-mvc-no-ruby-on-rails)
[5.2.1 Estrutura de pacotes - Ruby on Rails](#5.2.1-estrutura-de-pacotes--ruby-on-rails)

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

O padrão arquitetural MVC separa a aplicação em três camadas: Model, View e Controller. Dentro da arquitetura essas camadas são implementadas por meio de três pacotes principais, de mesmo nome. Além destes se encontram pacotes de configurações. Nesta arquitetura, tanto a modelagem de dados, a interação do usuário e o processamento de requisições é designada a cada uma das camadas, Model, View e Controller respectivamente. A justificativa em separar a aplicação entre estes pacotes reside na fácil manutenibilidade, de forma que alterações feitas no layout da aplicação não alteram a modelagem de dados, e vice-versa.
A camada Model, o ‘M’ do MVC, fica responsável por realizar a modelagem das entidades às quais o sistema deseja guardar dados. Apesar dela possuir todos os recursos relativos à a manipulação dos dados, ela não tem autonomia para executá-los.
A View é a camada de interação com o usuário, responsável pela representação visual da Model. O acesso a Model é realizado através da Controller.
A Controller deve fazer a ligação entre a View e a Model, de maneira que receba as requisições do usuário e relacione a uma Model, retornando os dados à uma View. Ela deve tomar decisões de qual Model usar e quê pedidos foram solicitados a ela.
