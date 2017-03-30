# Documento de Visão

## Histórico de Revisão

| Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|**15/03/17**|  Iasmin Mendes     | 0.1  | Criação do Documento de Visão                         |   
|**21/03/17**|  Iasmin Mendes     | 0.2  | Alternativas e Concorrência                           |
|**21/03/17**|  Bruno Matias Casas     | 0.3  | Visão Geral do Produto (Perspectiva do Produto)                    |
|**21/03/17**|  Carlos Aragon    | 0.4  | Posicionamento                         |
|**21/03/17**|  Rodrigo Dadamos     | 0.5  | Introdução                         |
|**21/03/17**|  Wallacy Braz     | 0.6  | Resumo dos recursos                         |
|**21/03/17**|  Ateldy Brasil     | 0.7  | Resumo dos usuários e Perfil dos Usuários                         |
|**22/03/17**|  Daniel Marques     | 0.8  | Resumo dos Envolvidos e Perfil dos Envolvidos                         |
|**23/03/17**|  Rodrigo Dadamos | 0.9  | Adições em Introdução |
|**23/03/17**|  Rodrigo Dadamos | 0.10  | Revisão |
|**24/03/17**|  Bruno Matias Casas | 0.11  | Recursos do produto |
|**24/03/17**|  Bruno Matias Casas | 0.12  | Restrições |
|**24/03/17**|  Daniel Marques | 0.13  | Alteração do cliente em resumo e perfis dos envolvidos e adição de restrições |
|**25/03/17**|  Iasmin Mendes | 0.14  | Posicionamento, Resumo dos Usuários e Necessidades dos Usuários e Envolvidos |
|**25/03/17**|  Daniel Marques e Iasmin Mendes | 0.15  | Correção do Resumo dos Usuários, revisão e correção de versão de histórico. |
|**25/03/17**|  Iasmin Mendes | 0.16  | Adição de Concorrentes e imagens Modificação nos Usuários e Envolvidos |
|**26/03/17**|  Daniel Marques | 0.17  | Revisão de Recursos do Produto e Restrições |
|**26/03/17**|  Daniel Marques | 0.18  | Adição de Outros Requisitos do Produto |
|**26/03/17**|  Bruno Matias Casas | 0.19  | Revisão das Restrições |
|**30/03/17**|  Daniel Marques | 1.0  | Adição de Requisitos Não Funcionais |
|**30/03/17**|  Daniel Marques | 1.1  | Adições em Restrições e correções de markdown em Requisitos Não Funcionais |
|**30/03/17**|  Daniel Marques | 1.2  | Adição de Requisitos Funcionais |
-----

[1. Introdução](#1-introdução)   
[2. Posicionamento](#2-posicionamento)   
[3. Descrições dos Envolvidos e dos Usuários](#3-descrições-dos-envolvidos-e-dos-usuários)   
[4. Visão Geral do Produto](#4-visão-geral-do-produto)   
[5. Requisitos Funcionais](#5-requisitos-funcionais)   
[6. Restrições](#6-restrições)   
[7. Requisitos Não Funcionais](#7-requisitos-não-funcionais)

-----
## 1. Introdução

Este documento visa o entendimento geral do projeto ao definir as necessidades para o desenvolvimento do Sistema Inteligente de Gestão de Salas (SIGS), o qual refere-se a um sistema para a alocação e gerenciamento das salas da Universidade de Brasília - UnB. As informações contidas neste documento são apresentadas com alto nível de abstração de forma que o entendimento sobre o sistema seja claro para todos os envolvidos na produção. Além dos atributos necessários para a compreensão do software, também será descrito o sistema de forma contextual, destacando o seu posicionamento frente ao problema, os envolvidos e seu determinado escopo. Para tal, segue-se uma organização em tópicos informativos relacionados às necessidade do projeto.

### 1.1 Finalidade

O presente documento tem como finalidade manter uma visão comum para os envolvidos no projeto do sistema de alocação e gerenciamento de salas da UnB ao expor as ideias necessárias para seu desenvolvimento.

### 1.2 Escopo

São tratados nesse documento os pontos necessários para a elaboração da aplicação, desde a concepção do projeto até a implantação, de forma que possam ser entendidos sem o total conhecimento dos termos técnicos utilizados por desenvolvedores.

### 1.3 Definições, Acrônimos e Abreviações

Segue abaixo, alguns conceitos de documentação de software desejáveis para o melhor entendimento deste documento e termos aplicados ao contexto da universidade:

1. Decano: Em uma instituição, é o membro mais antigo. Na UnB os Decanos são designados pelo Reitor e aprovados pelo conselho universitário. Suas principais competências são coordenar e fiscalizar as atividades universitárias de suas respectivas áreas, dentro de suas atribuições delegadas.
2. Prefeitura: Orgão auxiliar a Reitoria da Universidade de Brasília, responsável por administrar a infraestrutura do campus, mantendo serviços como limpeza, transporte e comunicação.
3. FGA: Faculdade do Gama - Campus da Universidade de Brasília localizado no Gama.
4. SAA: Secretária de Administração de Acadêmica.
5. UML (Unified Modelling Language): Linguagem de modelagem que define representações de um sistema de forma padronizada com o objetivo de facilitar a compreensão.
6. RUP (Rational Unified Process): É um modelo de processo unificado de Engenharia de Software derivado da UML criado pela Rational Software Corporation e adquirido pela IBM em 2003. Possui elementos de modelos genéricos para apoiar o desenvolvimento de softwares incentivando a interação e exemplificando boas práticas de projeto e especificação.
7. SIGS: Sistema Inteligente de Gestão de Salas.

### 1.4 Referências

SOMMERVILLE, Ian. **Engenharia de Software.** São Paulo: Pearson Prentice Hall. 9ª edição. 2011.

GUEDES, Gilleanes T. A. **UML: uma abordagem prática.** Novatec Editora, 2008.

Universidade de Brasília. **Estatuto e Regimento Geral.** Brasília: Editora UnB, 2011.

### 1.5 Visão Geral

Elaborado de acordo com a metodologia RUP, o Rational Unified Process, este documento define o problema a ser resolvido. Descrevendo os requisitos do software, os envolvidos e usuários, a demografia dos mercados, a visão geral do produto e seus recursos.

## 2. Posicionamento

### 2.1 Oportunidade de Negócios
Atualmente a Universidade de Brasília enfrenta a dificuldade de adequar a demanda de disciplinas ofertadas com os recursos físicos - salas e auditórios - disponíveis em cada campus. De forma que, é empregado um processo manual exaustivo por parte dos coordenadores de cada curso, juntamente com a Prefeitura da universidade, afim de mapear cada turma a sua respectiva sala. Com base nessa realidade, o SIGS visa facilitar este processo de alocação, tornando mais rápida e eficiente a gestão dos espaços físicos.

### 2.2 Descrição do Problema

<table>
  <tr><th> O problema de         </th><td> realizar a gestão de espaços físicos da UnB manualmente</td></tr>
  <tr><th> afeta                 </th><td> os membros responsáveis da Prefeitura </td></tr>
  <tr><th> cujo impacto é        </th><td> um processo de alocação lento e exaustivo</td></tr>
  <tr><th> uma boa solução seria </th><td> automatizar os pedidos de alocação e verificação de disponibilidade e recursos do espaço físico. </td></tr>
</table>
<hr>
<table>
  <tr><th> O problema de         </th><td> realizar a gestão de espaços físicos da UnB manualmente</td></tr>
  <tr><th> afeta                 </th><td> Professores e alunos </td></tr>
  <tr><th> cujo impacto é        </th><td> choque de salas entre duas turmas distintas</td></tr>
  <tr><th> uma boa solução seria </th><td> identificar disciplinas de horários concorrentes e adequar a utilização das salas para tal. </td></tr>
</table>
<hr>
<table>
  <tr><th> O problema de         </th><td> realizar a gestão de espaços físicos da UnB</td></tr>
  <tr><th> afeta                 </th><td> os alunos </td></tr>
  <tr><th> cujo impacto é        </th><td> disciplinas de um mesmo curso alocadas com uma grande distância entre elas em horários seguidos</td></tr>
  <tr><th> uma boa solução seria </th><td> agrupar por região as disciplinas de cada curso. </td></tr>
</table>

### 2.3 Sentença de Posição do Produto

<table>
  <tr><th>Para</th><td>Membros do corpo acadêmico da Universidade de Brasília.</td></tr>
  <tr><th>Que</th><td>necessitam automatizar o processo de alocação de salas</td></tr>
  <tr><th>O</th><td>Sistema Inteligente de Gestão de Salas</td></tr>
  <tr><th>Que</th><td>Gerencia os espaços físicos da Universidade</td></tr>
  <tr><th>Diferente do</th><td> Sistema de Alocação de Sala - SAS-FGA</td></tr>
  <tr><th>Nosso produto</th><td>Provê uma alocação ideal de salas baseado na capacidade de cada uma, bem como na proximidade entre as aulas de um mesmo curso.</td></tr>

</table>

## 3. Descrições dos Envolvidos e dos Usuários

### 3.1 Resumo dos Envolvidos

| Nome                           | Descrição                                                                 | Responsabilidades                                                                |
|--------------------------------|---------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Clientes               | Membros do corpo Acadêmico da UnB | Acompanhar o andamento  do projeto e disponibilizar  informações sobre o mesmo.    |
| Coaches                        | Alunos da UnB monitores  das disciplinas  de GPP e de MDS.                | Ajudar com as dificuldades  impostas à equipe de gestores e desenvolvedores. |
| Equipe de  Desenvolvimento     | Equipe de alunos da UnB  de Métodos de  Desenvolvimento  de Software.    | Planejar, desenvolver e  implementar o sistema.                                     |
| Equipe de Gestores  de Projeto | Equipe de alunos da UnB  de Gestão de Portfólios  e Projetos de Software. | Planejar, desenvolver e gerenciar o projeto.                 |

### 3.2 Resumo dos Usuários

|    Nome    |      Descrição      |                                   Responsabilidades                                  |       Envolvido      |
|:----------:|:-------------------:|:------------------------------------------------------------------------------------:|:--------------------:|
| Administrador | Operador do sistema no âmbito da Prefeitura | Reservar, avaliar, homologar e adequar as reservas de salas.| Prefeitura do Campus |
| Coordenador | Coordenador de um dado curso na universidade | Solicitar a pré-reserva das salas de acordo com as necessidades de cada disciplina | Symone Rodrigues Jardim |
| SAA | Órgão de execução diretamente vinculado à Vice-Reitoria | Solicitar a pré-reserva das salas para eventos, projetos e monitorias   | Usuário |


### 3.3 Perfis dos Envolvidos

##### 3.3.1 Clientes
<table>
  <tr>
    <td><b>Representantes</b></td>
    <td>Symone Rodrigues Jardim</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Professora do Curso de Design da Universidade de Brasília e Diretora de Inovação e Estratégia no Ensino de Graduação (DIEG) que está familiarizada com alocações de sala.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Cliente que requisitou o projeto.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Observar e validar o andamento do software, disponibilizar informações sobre o processo de alocação de sala na UnB.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Receber um software que faça de maneira automatizada a alocação das salas e permita o gerenciamento destas.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários</b></td>
    <td></td>
  </tr>
</table>

##### 3.3.2 Coaches
<table>
  <tr>
    <td><b>Representantes</b></td>
    <td>Sabryna de Sousa Pessoa</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Coache responsável pela equipe de GPP.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td> Graduanda da Universidade de Brasília no curso de Engenharia de Software, a qual exerce o cargo de monitora da disciplina de Gestão de Portfólios e Projetos de Software.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Observar e auxiliar ambas as equipes do projeto na questão de dúvidas e dificuldades no andamento do mesmo.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Ajudar as equipes na conquista de conclusão do projeto.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Médio.</td>
  </tr>
  <tr>
    <td><b>Comentários</b></td>
    <td></td>
  </tr>
</table>

#### 3.3.3 Equipe de Desenvolvedores
<table>
  <tr>
    <td><b>Representantes</b></td>
    <td>Ateldy Borges Brasil Filho<br>
    Bruno Matias Casas<br>
    Carlos Enrique Rodrigues Aragon<br>
		Daniel Marques Rangel<br>
		Francisco Wallacy Coutinho Braz<br>
		Iasmin Santos Mendes<br>
		Rodrigo Dadamos Lopes da Silva<br>
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Desenvolvedores do Projeto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Graduandos de Engenharia de Software na Universidade de Brasília, matriculados na disciplina de Métodos de Desenvolvimento de Software.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Projetar a aplicação, documentar a estrutura do software, programar os recursos definidos e realizar testes de implementação.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Entregar aplicação no prazo para a Universidade de Brasília e aumentar experiência na área de desenvolvimento de software.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários</b></td>
    <td></td>
  </tr>
</table>

#### 3.3.4 Equipe de Gestores
<table>
  <tr>
    <td><b>Representantes</b></td>
    <td>Caio Felipe Dias Nunes<br>
	  Gesiel dos Santos Freitas<br>
	  João Paulo Busche da Cruz<br>
	  Lucas Andrade Oliveira<br>
	  Vinícius da Silva Carvalho<br>
	  Vinicius Pinheiro da Silva Corrêa<br>
    </td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Gestores do Projeto.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Graduandos de Engenharia de Software na Universidade de Brasília, matriculados na disciplina de Gestão de Portfólios e Projetos de Software.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Efetuar todo o planejamento do projeto, projetar a aplicação, programar os recursos definidos do projeto e gerenciar a equipe de desenvolvedores, escopo, custos, riscos e requisitos.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Entregar aplicação no prazo para a Universidade de Brasília e aumentar experiência na área de desenvolvimento de software e gestão de projeto.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários</b></td>
    <td></td>
  </tr>
</table>

### 3.4 Perfil dos Usuários

#### 3.4.1 Administrador

| **Representante** | < Representante da Prefeitura > |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição** | Responsável atual pelo processo de alocação e gerenciamento das salas dentro do Campus Darcy Ribeiro. |
| **Tipo** | < Consultar grau de instrução das pessoas responsáveis pela alocação de salas na Prefeitura > |
| **Responsabilidades** | Homologar as reservas de salas e adequar os mapas das mesmas de acordo com a necessidade do campus. |
| **Critérios de Sucesso**  | Obter um software resultante capaz de automatizar o processo de alocação de salas, prevenindo choques de horários e longas distâncias entre salas do mesmo curso. |
| **Envolvimento** | Usuário final do sistema. |
| **Produtos Liberados** | - Relação de disponibilidade das salas; <br> - Informações técnicas de cada sala; <br> - Relatório de Disciplinas Alocadas com suas respectivas salas.|
| **Comentários** | |

#### 3.4.2 Coordenador

| **Representante** | Symone Rodrigues Jardim |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição** | Responsável pela listagem das disciplinas de seu respectivo curso, contendo a relaçao de demanda, horários e necessidades de cada disciplina.|
| **Tipo** | Mestres e Doutores que lecionam na universidade e atuam no cargo de Coordenador de Curso. |
| **Responsabilidades** | Fornecer as informações de cada turma necessárias para realizar a alocação da disciplina no sistema.|
| **Critérios de Sucesso**  | Obter um software resultante capaz de automatizar o processo de alocação de salas, prevenindo choques de horários e longas distâncias entre salas do mesmo curso. |
| **Envolvimento** | Usuário final do sistema. |
| **Produtos Liberados** | Solicitação contendo as informações necessárias para alocar as disciplinas do seu respectivo curso. |
| **Comentários** | |

#### 3.4.3 SAA

| **Representante** | Maria Luiza de Souza Rodrigues |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição** | Orgão executivo vinculado a Vice-Reitoria, ao qual compete o controle das atividades acadêmicas realizadas da Universidade. |
| **Tipo** | Secretários |
| **Responsabilidades** | Realizar a reserva de salas quanto às solicitações para projetos, monitoria e eventos externos à Universidade. |
| **Critérios de Sucesso** | Obter um software resultante capaz de indicar e reservar as salas disponíveis no sistema. |
| **Envolvimento** | Usuário final do sistema. |
| **Produtos Liberados** | Gerado documento de confirmação de reserva. |
| **Comentários**| |

### 3.5 Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidade | Prioridade | Preocupação | Solução Atual | Solução Proposta |
| ----------- | ---------- | ----------- | ------------- | ---------------- |
| Reservar Sala | |  Choque de horário entre disciplinas; Curso prioritário sob determinadas salas; Período de expiração da reserva para evitar a inutilização dos espaços físicos; Disciplinas comuns podem ter mais de um curso associado a mesma turma. | Verificação manual do mapa de sala elaborado para o semestre. | Categorizar as salas entre disponíveis e ocupadas, de forma que as salas já ocupadas em determinado horário não sejam dispostas para o usuário escolher. |
| Minimizar a distância percorrida pelo aluno entre as trocas de sala |  | Manter as aulas de um mesmo curso, preferencialmente, a no máximo 1km de distância das outras aulas do mesmo curso. | Não possui | Agrupar as salas com base em seus respctivos prédios e departamentos, além de segregar o espaço comum da faculdade em Norte e Sul, de forma que um dado curso ofereça todas as suas disciplinas somente em uma dessas regiões. |
| Notificar a Prefeitura quando houver uma troca de sala |  | Caso o professor opte por utilizar uma sala diferente da alocada para ele, o mesmo deve notificar a Prefeitura para que a sala originalmente alocada seja disponibilizada no sistema e evite a inutilização da mesma durante o semestre. | Não possui | O sistema deverá fornecer a possibilidade de solicitar troca de sala. |
| Sinalização de salas inapropriadas ou dificultosas para o uso. |  | Informar as condições e recursos dispostos na sala para evitar transtornos e a troca desnecessária de salas. | Não Possui | Disponibilizar ao usuário <Definir o usuario com a Cliente> um formulário para informar as condições de uso da sala. |


### 3.6 Alternativas e Concorrência

#### 3.6.1 UFSCar - Sistema de Alocação de Salas

Plataforma web desenvolvida pela Secretaria de Informática da Universidade Federal de São Carlos, para consulta e solicitação de horário somente de salas informatizadas. O filtro de busca utiliza o prédio localizado como base para pesquisa e são exibidas informações como código, capacidade, número de computadores e setor responsável.

![UFSCar_SAS](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/ufscar.png)

#### 3.6.2 Unicampi - Sistema de Reservas de Salas e Recursos

Sistema baseado em um modelo de agenda, o qual permite as secretarias e setores internos a instituição fazerem as reservas de salas, sendo que, cada departamento tem prioridade para alocar determinadas salas, antes destas ficarem a disposição de todas as alas. Professores possuem a possibilidade de realizar a pré-reserva da sala pelo sistema, a qual fica sob pendência de aprovação pelo setor responsável, enquanto que os alunos devem solicitar a reserva na própria secretaria.  Nos horários de 12h às 14h e 18h às 19h, a reserva das salas fica sob prioridade da secretaria para atender as demandas dos alunos quanto a monitoria. Existe no sistema uma classificação das salas quanto a nome, topologia, capacidade, tipo de utilização e prédio. Além de ser possível a solicitação de salas para eventos externos a instituição.

![Unicampi](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/unicamp.png)

#### 3.6.3 SAEF - Sistema de Acompanhamento de Espaços Físicos

Implantado na Pontífica Universidade Católia do Rio de Janeiro - PUC Rio, o SAEF consiste em uma plataforma Web desenvolvida pela Kogumelo Informática, a qual permite a reserva de salas e auditórios para as aulas da própria instituição, assim como, para eventos paralelos, tendo todo o procedimento para este último caso online.

![SAEF_PUC_RIO](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/pucRio.png)

#### 3.6.4 SAS-FGA - Sistema de Alocação de Salas

Software desenvolvido diretamente para o contexto da FGA, um dos quatros campus que compõem a Universidade de Brasília, com o intuito de automatizar e simplificar o processo de alocação de salas dentro do campus. O projeto visou dar maior autonomia aos membros do Corpo Acadêmico, retirando a necessidade de aprovação da reserva, ou seja, uma vez que uma sala consta como disponível no sistema é possível reservá-la imediatamente, sem etapas intermediárias. Em termos de usabilidade, o sistema não foi bem contemplado exigindo muitos passos do usuário para executar tarefas simples.

![SAS_FGA](https://raw.githubusercontent.com/wiki/fga-gpp-mds/Grupo---7-GPP-MDS/images/sas_fga.png)

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto

O produto irá sistematizar o processo de alocação de salas referente às disciplinas oferecidas pela Universidade de Brasília. Com a demanda e as informações necessárias para a alocação de sala de uma disciplina, como horário, quantidade de vagas para alunos e o departamento a que pertence, o sistema vai organizar da melhor forma possível o arranjo de alocação. Tem como expectativa facilitar e agilizar o processo de alocação de sala da UnB e evitar qualquer inconsistência em relação às salas e horários, como por exemplo choques de disciplinas alocadas a mesma sala em um mesmo horário, uma turma alocada a uma sala com espaço inadequado a quantidade requerida pela disciplina ou até mesmo disciplinas alocadas longe de seu departamento.

### 4.2 Resumo dos Recursos

| Código |Recurso | Benefício|
|:------:|--------|----------|
| R01 | Sistematização do processo de alocação de salas.| Agiliza o processo de alocação de salas para disciplinas, um processo que  atualmente é feito de maneira mecânica, com a utilização de ferramentas como planilhas. Além disso, evita choque de horários entre disciplinas, adequação da capacidade das salas e  também grandes distâncias entre disciplinas de um mesmo curso. |
| R02 | Fornecer um panorama da atual situação das salas referentes às suas respectivas alocações.|Permite uma maior organização uma vez que que o sistema garantirá que não haja nenhum tipo de inconsistência em relação às salas e horários. |

## 5. Requisitos Funcionais

<table>
  <tr>
    <td><b>Alto</b></td>
    <td>Requisito fundamental para o sistema.</td>
  </tr>
  <tr>
    <td><b>Intermediário</b></td>
    <td>Requisito importante, mas não é fundamental para o funcionamento do sistema.</td>
  </tr>
  <tr>
    <td><b>Baixo</b></td>
    <td>Requisito não fundamental e pouco usado no sistema.</td>
  </tr>
</table>

| Código | Requisito Funcional | Depende | Prioridade |
|:------:| ------------------- |:-------:| --------- |
| RF01 | O sistema deve permitir o usuário se cadastrar. |  | Alta |
| RF02 | O sistema deve permitir o usuário logar-se, com diferentes perfis e permissões. | RF01 | Alta |
| RF03 | O sistema deve permitir o usuário alterar seus dados da conta. | RF02 | Alta |
| RF04 | O sistema deve permitir o usuário remover sua conta. | RF02 | Alta |
| RF05 | O sistema deve permitir o usuário visualizar seus dados da conta. | RF02 | Alta |
| RF06 | O sistema deve permitir o usuário visualizar a disponibilidade de todas as salas. | RF02 | Alta |
| RF07 | O sistema deve permitir o usuário coordenador solicitar a alocação de sala em um determinado horário para uma certa disciplina. | RF02 | Alta |
| RF08 | O sistema deve permitir o administrador confirmar a solicitação de alocação de sala feita pelo usuário coordenador. | RF07 | Alta |
| RF09 | O sistema deve processar as solicitações de alocação de sala e propor a melhor sala para essa solicitação. | RF07 | Alta |
| RF10 | O sistema deve evitar o choque de horários numa sala entre as disciplinas. | RF09 | Alta |
| RF11 | O sistema deve permitir o administrador aprovar o cadastro do usuário Coordenador ou SAA. | RF02 | Alta |
| RF12 | O sistema deve permitir o administrador adicionar, alterar, visualizar e excluir curso. | RF02 | Alta |
| RF13 | O sistema deve permitir o administrador adicionar, alterar, visualizar e excluir disciplina de um curso. | RF10 | Alta |
| RF14 | O sistema deve permitir o administrador adicionar, alterar, visualizar e excluir prédio. | RF02 | Alta |
| RF15 | O sistema deve permitir o administrador adicionar, alterar, visualizar e excluir sala. | RF14 | Alta |

## 6. Restrições

* O cadastro do usuário coordenador ou SAA deve ser aprovada pelo administrador.

* A alocação de sala feita pelo coordenador deve ser aprovada pelo administrador.

* O sistema só funcionará com uma conexão de rede de internet e mantido em um servidor Rails.

* A parte funcional designada a alocação de sala  é restrito aos coordenadores de cada curso, membros da prefeitura da Universidade de Brasília - UnB e da secretaria da mesma.

* A documentação do sistema será escrita em sua maioria na língua portuguesa, assim restringindo o entendimento da documentação só para pessoas com conhecimento na língua.


## 7. Requisitos Não Funcionais

### 7.1 Requisito do Sistema

* O sistema deve estar hospedado em um servidor da mesma linguagem de programação e versão do software, e também ter acesso a uma rede estável para a conexão com os usuários.

* Para acessar a página do servidor é necessário o usuário ter um navegador de internet e conexão com a internet.

### 7.2 Requisito de Desempenho

* O sistema deve ter o tempo de execução e resposta de acordo com a qualidade da conexão de internet, sendo assim, a velocidade de rede irá impactar diretamente o sistema em todas as suas funcionalidades.

### 7.3 Requisito de Design

* O sistema deve ter uma interface organizada e intuitiva suficiente para o uso adequado, tendo também cores indicadoras para diferenciar as distâncias entre salas e ícones para diferenciar cada funcionalidade.

### 7.4 Requisito de Confiabilidade

* O sistema deve evitar o choque de horários de uma determinada sala entre disciplinas, tendo como dependência as informações trazidas pela solicitação da alocação de sala.

### 7.5 Requisito de Arquitetura

* O sistema deve seguir a arquitetura MVC (Model View Controller) do Ruby on Rails.

### 7.6 Requisito de Usabilidade

* O sistema deve ser responsivo com a interação com o usuário, principalmente na parte de formulário e validações, exibindo mensagens de instruções para as devidas correções e preenchimentos.

### 7.7 Requisito de Suportabilidade

* O sistema deve ser compatível com as versões de navegadores Google Chrome, Mozilla Firefox e Internet Explorer que são compatíveis com HTML5, CSS3 e JavaScript.

### 7.8 Requisito de Segurança

* Apenas o administrador poderá aprovar o cadastro dos usuários do tipo coordenador, SAA e também do administrador, e assim como confirmar as solicitações de alocação de salas feitas pelo coordenador.

* Apenas o usuário de perfil coordenador poderá solicitar alocação de sala no sistema.

* Apenas o usuário do tipo SAA  poderá alocar salas durante o semestre para outros eventos que ocorrerão.
