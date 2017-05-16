# Processos - Sprint 03

## 1. Processo Geral de Alocação de Salas

![Processo de Alocação](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-SIGS/images/processos/sprint-3/alocar_sala_geral.png)

[Ampliar Imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-SIGS/images/processos/sprint-3/alocar_sala_geral.png)

### 1.1 Descrição das Atividades

**Cadastrar Turma**<br>
**Identificador:** 01<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Atividade designada para o registro das informações sobre a turma a ser alocada no sistema.<br>
**Entrada:** Informações de Disciplina, cursos associados a turma, recursos necessários a aula e número de vagas.<br>
**Saída:** Registro da turma no sistema<br>

----

**Cadastrar Horários**<br>
**Identificador:** 02<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Registro dos horários de aula relacionados a uma turma.<br>
**Entrada:** <br>
**Saída:** <br>

----

**Cadastrar Extensão**<br>
**Identificador:** 03<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Descrição do projeto ou evento a ser alocado, contendo nome e responsável.<br>
**Entrada:** <br>
**Saída:** <br>

----

**Cadastrar data, horários e periodicidade**<br>
**Identificador:** 04<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Registro dos horários em que ocorre as atividades da extensão, incluindo a periodicidade do evento.<br>
**Entrada:** <br>
**Saída:** <br>

----

**Buscar salas no departamento**<br>
**Identificador:** 05<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Filtro de salas que irá listar as salas disponíveis nos horários cadastrados, levando em consideração as informações de número de vagas e recursos solicitados pela turma.<br>
**Entrada:** Informações sobre a turma e seus respectivos horários.<br>
**Saída:** Salas disponíveis com os recursos solicitados<br>

----

**Solicitar Sala**<br>
**Identificador:** 06<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Processo de solicitação de salas para uso, as quais pertençam a outro departamento ou a Prefeitura da Universidade.<br>
**Entrada:** Turma a ser alocada.<br>
**Saída:** Resultado da solicitação.<br>

----

**Alocar Sala**<br>
**Identificador:** 07<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação<br>
**Descrição:** Finalização do processo de alocação com a confirmação por parte do responsável do departamento da alocação da sala naqueles horários.<br>
**Entrada:** <br>
**Saída:** Turma com horário definitivamente alocado e registrado no sistema.<br>

## 2. Processo Solicitar Alocação

  **História Associada:** EP01FE01US05 - Solicitar Alocação

  ![Solicitar Alocação](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-SIGS/images/processos/sprint-3/solicitar_alocação.png)

  [Ampliar Imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-SIGS/images/processos/sprint-3/solicitar_alocação.png)


### 2.1 Descrição das Atividades

**Indicar o departamento a ser solicitado ou a Prefeitura**<br>
**Identificador:** 01<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitante<br>
**Descrição:** Durante o período de alocação, se o solicitante vai alocar uma turma para um curso fora do seu departamento, o mesmo pode indicar em qual departamento alocar com base nos cursos relacionados a turma.<br>
**Entrada:** <br>
**Saída:** Departamento a ser solicitado.<br>

----

**Justificar**<br>
**Identificador:** 02<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitante<br>
**Descrição:** Justificativa plausível para solicitação da sala em outro departamento, de forma que o responsável solicitado possa avaliar o pedido.<br>
**Entrada:**<br>
**Saída:** Justificativa do pedido de alocação.<br>

----

**Buscar salas**<br>
**Identificador:** 03<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitante<br>
**Descrição:** Lista de salas baseadas nos recursos necessários para a turma e que estejam mais próximas do curso relacionado a turma.<br>
**Entrada:** Recursos, cursos e capacidade da turma e horário das aulas.<br>
**Saída:** Salas disponíveis mais próximas que atendam os requisitos.<br>

----

**Indicar possíveis salas**<br>
**Identificador:** 04<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitante<br>
**Descrição:** O usuário poderá indicar a quais salas ele quer enviar a solicitação, de forma a garantir que as salas cedidas atenderão as necessidades da turma.<br>
**Entrada:** Lista de salas disponíveis<br>
**Saída:** Lista de salas de maior preferência para a solicitação.<br>

----

**Enviar solicitação**<br>
**Identificador:** 04<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitante<br>
**Descrição:** Confirmação e envio dos dados referentes a solicitação de sala em outro departamento ou no espaço comum.<br>
**Entrada:** Salas solicitadas e justificativa<br>
**Saída:** Solicitação completa.<br>

----

**Exibir salas disponíveis**<br>
**Identificador:** 05<br>
**Papel responsável:** Sistema<br>
**Descrição:** Lista de salas disponíveis no departamento para que o responsável do departamento solicitado possa avaliar as solicitações.<br>
**Entrada:** <br>
**Saída:** Lista de salas disponíveis no departamento solicitado<br>

----

**Avaliar Solicitação**<br>
**Identificador:** 06<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitado ou membro da PRC<br>
**Descrição:** Com base na justificativa e na visão geral sobre as salas do departamento, o usuário deverá avaliar o pedido de solicitação para apresentar uma posição quanto ao mesmo.<br>
**Entrada:** Solicitação<br>
**Saída:** Resultado da solicitação.<br>

----

**Alocar Sala**<br>
**Identificador:** 07<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitado ou membro da PRC<br>
**Descrição:** Finalização do processo de alocação com a confirmação por parte do responsável do departamento do emprestímo da sala nos horários solicitados.<br>
**Entrada:** <br>
**Saída:** Turma com horário definitivamente alocado e registrado no sistema.<br>

----

**Negar Solicitação**<br>
**Identificador:** 08<br>
**Papel responsável:** Coordenadores e Assistente da Coordenação do departamento solicitado ou membro da PRC<br>
**Descrição:** Após avaliação, caso a sala não seja alocada deve-se indicar a justificativa para negação do pedido.<br>
**Entrada:** <br>
**Saída:** Justificativa pela reusa na alocação<br>

----

**Atualizar Status**<br>
**Identificador:** 09<br>
**Papel responsável:** Sistema<br>
**Descrição:** O sistema deve atualizar o status da solicitação com o resultado final, para que o solicitante obtenha a resposta sobre o pedido.<br>
**Entrada:** Novo status da solicitação<br>
**Saída:**<br>
