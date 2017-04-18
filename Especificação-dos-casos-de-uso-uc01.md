# UC01 - Gerenciar Usuário

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 27/03/2017 | 0.1    | Descrição, Atores, Pré-Condição e Pós-Condição. | Daniel Marques                 |
| 28/03/2017 | 0.2    | Regras de Negócio.                              | Daniel Marques                 |
| 28/03/2017 | 0.3    | Fluxo Principal.                                | Daniel Marques e Carlos Aragon |
| 29/03/2017 | 0.4    | Fluxo Alternativo e Mensagens                   | Daniel Marques                 |
| 30/03/2017 | 1.0    | Revisão                                         | Ateldy Brasil                  |
| 01/04/2017 | 1.1    | Fluxo principal cadastro                        | Carlos Aragon                  |
| 01/04/2017 | 1.2    | Alteração das funcionalidades do caso de uso    | Carlos Aragon                  |
| 08/04/2017 | 1.3    | Refatoração do documento                        | Daniel Marques                  |
| 15/04/2017 | 1.4    | Revisão                                         | Carlos Aragon                  |


## Descrição:
Realizar as funções de gerenciamento de conta do usuário, sendo elas alteração dos dados, visualização dos dados e  exclusão da conta.

**Alteração:** o usuário pode alterar dados da sua conta.

**Visualização:** o usuário pode visualizar seus dados da sua conta.

**Exclusão:**  o usuário pode excluir sua conta do sistema.

## Atores:
* Coordenador.
* Auxiliar de Departamento
* Assistente Administrativo


## Precondição:
Para realizar as operações de gerenciamento de conta é necessário estar cadastrado no banco de dados do sistema.

## Pós-Condição:

**Alteração:** Abrir a página inicial do sistema.

**Visualização:** Abrir a página inicial do sistema.

**Exclusão:** Abrir página inicial do sistema.

### Alteração:
|      Campo      |             Formato             | Obrigatoriedade |
|:---------------:|:-------------------------------:|:---------------:|
| Nome completo   | String (de 7 a 100 caracteres)  | Sim             |
| Email           | String (50 caracteres)          | Sim             |
| Senha           | Password (de 6 a 20 caracteres) | Sim             |
| Confirmar Senha | Password (de 6 a 20 caracteres) | Sim             |

* [RN01] O campo Nome Completo deve ter somente letras.
* [RN02] O e-mail deve ser preenchido somente a parte antes do domínio “@unb.br”.


### Exclusão:
|     Campo     |             Formato             | Obrigatoriedade |
|:-------------:|:-------------------------------:|:---------------:|
| Nome completo | String (100 caracteres)         | Sim             |
| Senha         | Password (de 6 a 20 caracteres) | Sim             |

* [RN03] O usuário só poderá excluir o seu perfil se existir pelo menos um usuário, além dele mesmo, que possua um cadastro com as mesmas permissões.

## Fluxo Principal:

### Alteração:
1. O usuário acessa sua página de perfil.
2. O usuário acessa a página de alteração de seus dados.
3. O sistema solicita ao usuário o preenchimento dos campos.
4. O usuário altera os dados [RN01] [RN02].
5. O usuário clica em Alterar.
6. O sistema irá validar os campos do formulário [FA01] [FA02].
7. O sistema irá validar duplicidade de e-mail no banco de dados [FA03].
8. O sistema salva as alterações no usuário.
9. O sistema redireciona o usuário para a página de usuário.
10. O caso de uso é encerrado.

### Visualização:
1. O usuário acessa sua página de perfil.
2. O usuário visualiza seus dados.
3. O usuário clica para voltar para a página inicial.
4. O sistema retorna para a página inicial.
5. O caso de uso é encerrado.


### Exclusão:
1. O usuário acessa sua página de perfil.
2. O usuário acessa a página de exclusão da sua conta.
3. O usuário digita a frase obrigatória e a senha da sua conta.
4. O usuário clica em Excluir.
5. O sistema irá validar a RN03 [FA03].
6. O sistema exclui o usuário.
7. O sistema retorna para a página inicial com [M4].
8. O caso de uso é encerrado.


## Fluxo Alternativo:

### Alteração:
#### [FA01] Usuário não preenche algum campo:
1. O sistema irá detectar que os campos não estão preenchidos.
2. O sistema retorna para o passo 2 do fluxo principal com [M1].

#### [FA02] Usuário preenche algum campo incorretamente:
1. O sistema irá detectar que os campos foram preenchidos de forma incorretamente.
2. O sistema retorna para o passo 2 do fluxo principal com [M2].

#### [FA03] Usuário informa email já cadastrado:
1. O sistema irá detectar duplicidade de e-mail no banco de dados.
2. O sistema retorna para o passo 2 do fluxo principal com [M3].

### Exclusão:
#### [FA01] Usuário não preenche algum campo:
1. O sistema irá detectar que os campos não estão preenchidos.
2. O sistema retorna para o passo 2 do fluxo principal com [M1].

#### [FA02] Usuário preenche algum campo incorretamente:
1. O sistema irá detectar que os campos foram preenchidos de forma incorretamente.
2. O sistema retorna para o passo 2 do fluxo principal com [M2].

#### [FA03] Usuário tenta excluir a única conta do mesmo tipo:
1. O sistema detecta que há somente uma conta de usuário no banco de dados.
2. O sistema retorna para o passo 2 do fluxo principal com [M5].

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] Os campos <nomes de cada campo> devem ser preenchidos.
* [M2] Os campos <nomes de cada campo> foram preenchidos de forma incorreta.
* [M3] Há somente uma conta do tipo <nome do tipo de conta>, sendo assim, ela não pode ser excluída.
* [M4] Perfil excluído com sucesso.
* [M5] Email já cadastrado.
