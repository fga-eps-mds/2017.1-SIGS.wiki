### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|**19/04/2017** |  0.1   | Descrição dos resultados obtidos após execução do plano de qualidade | Caio Nunes |
----------

# 1. Iteração 1

Nessa iteração não foram coletadas métricas pelo fato de se tratar da fase de iniciação do projeto, e não ter sido desenvolvido nenhum código.

# 2. Iteração 2

Nessa iteração não foram coletadas métricas pelo fato de ter sido iniciada a fase de Elaboração do projeto, onde a arquitetura do mesmo estava sendo moldada e não foi desenvolvido nenhum código.

# 3. Iteração 3

Abaixo encontram-se as métricas relativas à iteração 3, onde foram desenvolvidos os seguintes casos de uso:

* __Gerenciar Usuário__
* __Solicitar Cadastro__
* __Aprovar Cadastro__
* __Manter Sessão__

Vale ressaltar que nem todos os arquivos do projeto serão considerados nas tomadas de decisões derivadas da coleta e análise das métricas, devido ao fato da convenção sobre configuração do Rails gerar diversos arquivos que não são modificados diretamente pelos desenvolvedores, mas podem ter problemas acusados pelas ferramentas de análise de código.

## 3.1 Cobertura de testes

## 3.2 Complexidade Ciclomática (Flog)

![Complexidade](images/qualidade1.png)
![Complexidade](images/qualidade2.png)

- Durante a coleta de métricas de complexidade, foram identificados arquivos onde a complexidade dos métodos alcançou índices que, de acordo com o plano GQM, exigem refatoração dos métodos. Por isso serão elaboradas atividades de análise e refatoração baseados nos problemas apontados.

## 3.3 Duplicações de Código (*Flay*)

- Durante a coleta de métricas foram identificados arquivos com duplicação de código extremamente elevada, o que indica necessidade de atividades rápidas de análise e refatoração destes arquivos. A maioria deles entretanto, aconteceu em arquivos de testes (Spec), o que pode amenizar a preocupação da equipe em relação a essa duplicação devido a maneira como os testes funcionam. Entretanto, a equipe tentará ao máximo reduzir esses índices.

## 3.4 Turbulência (*Churn* x Complexidade)

![Turbulência](images/churn.png)

- De acordo com o gráfico de turbulência apresentado, existem arquivos com alta complexidade e que tem sido modificados diversas vezes, o que pode indicar dificuldade da equipe em manutenções relacionadas a estes arquivos. Também indica arquivos complexos que não tem sido muito modificados, mas que precisam de refatoração para reduzir ainda mais os indicadores.

## 3.5 Checkstyles

![Checkstyle1](images/rubocop1.png)
![Checkstyle2](images/rubocop2.png)


- Diversas ofensas de estilos foram apontadas pela ferramenta em relação a folha de estilo baseadas nas convenções do Rails. Como isso afeta diretamente a equipe de desenvolvimento e não o funcionamento do projeto em si, as correções deste tipo serão inclusivas em atividades de refatoração do código mais preocupantes e posteriormente, contemplar as correções que faltarem, bem como alocar tempo para treinamento da equipe em relação dessas boas práticas de forma a evitar a repetição dos mesmos erros.

A ferramenta utilizada, *"Rubocop"*, permite uma configuração extremamente abrangente, caso haja necessidade de modificação de quais arquivos serão monitorados e quais convenções e medidas serão consideradas. Com isso, o arquivo de configuração seguirá a folha de estilo definida pela equipe, além de convenções padrões da linguagem que agreguem valor ao projeto.

## 3.6 Falhas de Segurança

![Segurança](images/seguranca.png)

De acordo com a ferramenta, não foram identificados _warnings_ de segurança nas _controllers_ e _models_ exploradas

## 3.7 *Smells*

![Smells](images/smells.png)

- Diversas *"smells"* foram identificadas pela ferramenta *Rubycritic*, de forma a fazer apontas em relação ao código. Vamos considerar alguns desses apontamentos dentro dos arquivos que estamos monitorando, desde que eles indiquem mudanças que realmente afetarem a qualidade do projeto em relação a manutenibilidade.

## 4. Considerações Finais

De acordo com as métricas coletadas e as análises feitas, a decisão será de definir diversas atividades de refatoração, bem como treinamentos para auxiliar a equipe a não cometer os mesmo erros, de forma a melhorar ao máximo a manutenibilidade do projeto no começo da troca de metodologia.
