| Data       | Responsável   |Versão| Mudança realizada              |  
|------------|---------------|------|--------------------------------|
|**08/05/17**| Caio Nunes    | 0.1  | Coleta de métricas da sprint 0 |

## 1. Resultado das métricas

### 1.1 Cobertura de Testes
![Cobertura](images/coberturasprint0.png)

De acordo com o a cobertura, ainda não conseguimos alcançar a cobertura de testes de 100%, devido a algumas dificuldades de teste em determinados pontos. Foram definidas histórias técnicas para completar os testes unitários e de aceitação, sendo que nesta sprint somente os de aceitação foram concluídos.

### 1.2 Complexidade Ciclomática (_Flog_) e Duplicações de Código (_Flay_)

|          Arquivo        |Flog|Flay|
|-------------------------|----|---|
|users_controller.rb      |16.5|32 |
|parsers_controller.rb    |13.0|155|
|parser.rb                |11.6|0  |
|application_controller.rb|0   |0  |
|sessions_controller.rb   |11.3|0  |
|department_assistants_controller.rb|0 | 0 |
|coordinators_controller.rb|0  |0  |
|administrative_assistants_controller.rb|5.2|0|
|sessions_helper.rb       |5.0|0   |
|department_assistant_helper.rb|0|0|
|application_helper.rb    |8   | 0 |
|coordinator_helper.rb    |0   | 0 |
|user_helper.rb           |0   | 0 |
|administrative_assistant_helper|0 | 0 |
|parsers_helper.rb        |0   | 0 |
|discipline.rb            |0   | 0 |
|course.rb                |0   | 0 |
|administrative_assistant.rb|0 | 0 |
|user.rb                  |0   | 0 |
|department.rb            |0   | 0 |
|department_assistant.rb  |0   | 0 |
|room.rb                  |2   | 0 |
|coordinator.rb           |0   | 0 |
|building.rb              |4   | 0 |

Devido as histórias técnicas definidas para refatoração das models e helpers, os índices de dupllicação das mesmas foram reduzidas. Entretanto, a não conclusão da história de refatoração das controllers é indicada pelos índices manterem-se os mesmos.

### 1.3 Turbulência (*Churn* x Complexidade)
![Turbulência](images/turbulenciasprint0.png)

De acordo com os apontamentos do gráfico, ainda existem problemas significativos no arquivo "UsersController.rb", o que é justificado pela não conclusão da história técnica de refatoração das controllers.

### 1.4 Checkstyles

A ferramenta rubocop foi configurada para considerar arquivos relevantes ao projeto, e modificados pelos desenvolvedores. Foi definida uma história técnica de refatoração da folha de estilo, mas ela ainda não foi alocada para esta sprint,e por isso, ainda apresenta problemas em relação a folha de estilo.

![Checkstyle](images/checkstylesprint0.png)


### 1.5 Falhas de Segurança

Nenhuma falha havia sido identificada na análise das falhas de segurança ao final da primeira release, e o resultado permanece o mesmo.

![Brakeman](images/brakemansprint0.png)


### 1.6 *Smells*

Foram definidas atividades para refatoração de Smells, mas elas não foram alocadas para esta sprint em questão.
