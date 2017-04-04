### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 02/04/2017 | 1.0 | Elaboração do Documento | Vinícius Carvalho |

# GQM (Goal, Question, Metric)

## OBJETIVOS ESTRATÉGICOS

O.1 - Qualidade do produto

<p align="justify">Dado que o sistema proposto deverá abranger as localidades da Universidade de Brasília e seus funcionários utilizaram o sistema posteriormente. O software em produção será mantido pela equipe do CPD - Centro de Informática da UnB, existe a necessidade de fazer um software com alta manutenibilidade, para que o cliente não tenha problemas em preservá-lo. Isto é, um produto de software documentado, altamente padronizado e com bons indicadores de orientação a objeto. Maior foco será na parte de padronização de código (Folha de estilo) e bons indicadores de orientação a objeto, que serão evidenciados neste plano. Desta forma, o objetivo do GQM é:</p>

|**Analisar**          |código|
|:---:|:---:|
|**Com o propósito de**|melhorar|
|**Com respeito a**    |Manutenibilidade do software|
|**Sobre o ponto de vista do**|desenvolvedor|
|**No contexto do**   |projeto SIGS|
------------------------------------

## QUESTÕES

|||
|:---:|:---:|
|**Foco na qualidade** <br/> **- Q.1.1** O produto apresenta uma boa manutenibilidade? <br/>|**Fatores de variação** <br/> - A produtividade não atender a expectativa; <br/> - Conhecimento da equipe limitado;|
|**Hipótese de baseline** <br/> - 30% de cobertura de teste até a primeira release; <br/> - 90% de cobertura de teste até a segunda release;|**Impacto das hipóteses de base line**<br/> - Baixa qualidade do produto de software;<br/> - Baixa manutenibilidade.|

## MÉTRICAS

<p align="justify">Para análise das métricas,  </p>

|Métrica|M.1.1.1 - Cobertura de teste|
|---|---|
|**Objetivo da Medição**|Garantir que o software não contenha erros de lógica ou digitação, assim tendo uma garantia de qualidade.|
|**Descrição**|A cobertura de deste é dada pela proporção entre linhas testadas e a quantidade total de linhas de código. A cobertura de código é importante para acompanhar o andamento dos desenvolvimento dos testes. Testes estes que garantem a qualidade e quantidades mínimas de erros de desenvolvimento.|
|**Fórmula**|Cobertura = Linhas testadas / Linhas totais|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração.<br/>Ferramenta: Rubycritic|
|**Procedimentos**| Será feito o uso da ferramenta no ultimo commit para obter os dados. Será mantido junto com as outras métricas numa tabela para acompanhar o software.|
|**Análise**| Primeira release:<br/> “Dentro do esperado” dado por CoberturaTeste > 30%<br/>“fora do planejado” dado por CoberturaTeste < 30% <br/> Segunda release: <br/> “Dentro do esperado” dado por CoberturaTeste > 90%<br/>“fora do planejado” dado por CoberturaTeste < 90%|
|**Providências**| Caso a métrica esteja abaixo do esperado na primeira release, em qualquer uma das iterações que envolvam desenvolvimento, a equipe de gerência deve ser alertada e a coach (Monitora) deve ser procurada em caso de dificuldades.<br/> Caso a métrica esteja abaixo do esperado na segunda release, na primeira semana a equipe de desenvolvimento deve ser alertada apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência deve interferir, participando do desenvolvimento de testes.|

|Métrica|M.1.1.2 - Complexidade ciclomática (Flog)|
|---|---|
|**Objetivo da Medição**|Garantir a manutenibilidade do código, garantindo que o cliente será capaz de evoluir o código.|
|**Descrição**|Complexidade ciclomática é o número de caminhos independentes dentro do grafo de nós dentro do sistema. Cada nó é um bloco de código sequencial do sistema.<br/>De forma resumida e sucinta, complexidade ciclomática equivale ao número de desvios (ou estruturas condicionais) mais 1. Como a coleta consiste em contar o número de condicionais, a métrica também é chamada de complexidade condicional. Ela indica o número de testes que o fragmento de software precisa ter para cobrir todos caminhos linearmente independentes de execução.[5]|
|**Fórmula**||
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração. <br/>Ferramenta: Rubycritic|
|**Procedimentos**| Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas numa tabela para acompanhar o software.|
|**Análise**| |
|**Providências**|Como a métrica de complexidade ciclomática verifica o numero de caminhos independentes no código, é necessário diminuir o número de estruturas que causem isso. Loops, Condicionais e recursividades. Caso a métrica esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código.|

|Métrica|M.1.1.3 - Duplicações de Código (Flay)|
|---|---|
|**Objetivo da Medição**||
|**Descrição**||
|**Fórmula**||
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração. <br/>Ferramenta: Rubycritic|
|**Procedimentos**| Será feito o uso da ferramenta no último commit da interação para obter os dados. Será mantido junto com as outras métricas numa tabela para acompanhar a evolução do software.|
|**Análise dos indicadores**| |
|**Providências**| Como a métrica de conexões aferente se refere a acoplamento, então esta deve ser tratada diminuindo o número de classes que conversão com a classe em questão. Talvez isso se dê por uma falta de coesão, ou seja, informações que deveriam estar juntas estão em lugares diferentes. Caso a métrica esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código.|

|Métrica|M.1.1.4 - Quantidade de Alterações (Churn)|
|---|---|
|**Objetivo da Medição**||
|**Descrição**| |
|**Fórmula**||
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração. <br/>Ferramenta: Rubycritic|
|**Procedimentos**| Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas numa tabela para acompanhar o software.|
|**Análise**||
|**Providências**|Caso o indicador esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código.|

|Métrica|M.1.1.5 - Checkstyle|
|---|---|
|**Objetivo da Medição**||
|**Descrição**||
|**Fórmula**|Não se aplica|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/>Periodicidade ou Evento: A cada interação.<br/> Ferramenta: Rubocop|
|**Procedimentos**| Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas numa tabela para acompanhar o software.|
|**Análise dos indicadores**||
|**Providências**|  Coesão é um principio que diz que diz que informações conexas devem estar juntas. Para corrigir o problema, provavelmente o agrupamento de informações das classes devem ser mudadas de lugar, até mesmo criando outra classe. Caso a métrica esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código.|

|Métrica|M.1.1.6 - Falhas de Segurança |
|---|---|
|**Objetivo da Medição**| Garantir a segurança do software. Contribuir para redução de vulnerabilidades em sistemas complexos.|
|**Descrição**| Esta medição atuará sobre a vulnerabilidade de código. A ferramenta auxilia a analisar esteticamente o código do aplicativo Rails para encontrar problemas de segurança em qualquer estágio de desenvolvimento.|
|**Fórmula**|Não se aplica|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Equipe de gerência.<br/> Periodicidade ou Evento: A cada iteração. <br/>Ferramenta: Brakeman|
|**Procedimentos**| Será feito o uso da ferramenta no último commit para obter os dados. Será apresentado um relatório de todos os problemas de segurança encontrados pela ferramenta.|
|**Análise e indicadores**| A ferramenta Brakeman oferece as seguintes diretrizes:<br/><br/> **Alto**: Muito provável que entrada do usuário seja usada de forma insegura. <br/> **Médio**:Uso inseguro de uma variável, podendo ou não ser entrada do usuário. <br/>**Fraca**:Normalmente significa que a entrada do usuário foi indiretamente usada de uma maneira potencialmente insegura. <br/><br/> O considerado ideal para este projeto é o indicador **Alta**. |
|**Providências**| Mitigação de vulnerabilidades.|

