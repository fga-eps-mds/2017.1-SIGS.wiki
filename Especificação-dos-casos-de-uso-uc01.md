# UC01 - Alteração, Visualização e Exclusão de Usuário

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


## Descrição:
Realizar as funções de gerenciamento de conta do usuário, sendo elas alteração dos dados, visualização dos dados e  exclusão da conta.

**Alteração:** o usuário pode alterar dados da sua conta.

**Visualização:** o usuário pode visualizar seus dados da sua conta.

**Exclusão:**  o usuário pode excluir sua conta do sistema.

## Atores:
* Coordenador.
* SAA.
* Secretaria da Prefeitura.

## Precondição:
Para realizar as operarações de gerenciamento de conta é necessário estar cadastrado e logado no banco de dados do sistema.

## Pós-Condição:

**Alteração:** Abrir a página com as funcionalidades do sistema que o usuário pode realizar.

**Visualização:** Abrir a página com as funcionalidades do sistema que o usuário pode realizar.

**Exclusão:** Abrir página de login inicial. Abrir a janela com as funcionalidades do sistema que o usuário pode realizar.

## Regra de Negócio (Campos e Validação):

### Alteração:
|      Campo      |             Formato             | Obrigatoriedade | Valor |
|:---------------:|:-------------------------------:|:---------------:|:-----:|
| Nome completo   | String (100 caracteres)         | Sim             | Não   |
| Email           | String (50 caracteres)          | Sim             | Não   |
| Senha           | Password (de 6 a 20 caracteres) | Sim             | Não   |
| Confirmar Senha | Password (de 6 a 20 caracteres) | Sim             | Não   |

### Exclusão:
|     Campo     |             Formato             | Obrigatoriedade | Valor |
|:-------------:|:-------------------------------:|:---------------:|:-----:|
| Nome completo | String (100 caracteres)         | Sim             | Não   |
| Senha         | Password (de 6 a 20 caracteres) | Sim             | Não   |

* [RN1] A senha deve conter no mínimo uma letra maiúscula, deve conter letras e números e não pode conter caracteres especiais (*$#@).
* [RN2] O nome deve conter no mínimo 3 caracteres.
* [RN3] O CPF deve conter exatamente 11 caracteres.
* [RN4] O email deve conter no mínimo 10 caracteres.

## Fluxo Principal:

### Alteração:
* O usuário acessa sua página de perfil.
* O usuário acessa a opção de alterar seus dados.
* O usuário altera os dados respeitando as regras de negócio RN01, RN02 e RN04.
* O usuário confirma a alteração.
* O sistema salva as alterações no usuário.
* O sistema redireciona o usuário para a página inicial.

### Visualização:
* O usuário acessa sua página de perfil.
* O usuário visualiza seus dados.
* O usuário clica para voltar para a página inicial.
* O sistema retorna para a página inicial.

### Exclusão:
* O usuário acessa sua página de perfil.
* O usuário seleciona a opção de excluir seu cadastro.
* [M4]
* O sistema exclui o usuário.
* O sistema retorna para a página inicial apresentando a mensagem de sucesso.

## Fluxo Alternativo:

### Alteração:
### Fluxo alternativo 1:
* O usuário acessa sua página de perfil.
* O usuário acessa a opção de alterar seus dados.
* O usuário omiti algum campo em branco;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário;
* [M1]

### Fluxo alternativo 2:
* O usuário acessa sua página de perfil.
* O usuário acessa a opção de alterar seus dados.
* O usuário preenche de forma errônea qualquer campo;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário;
* [M2]

### Exclusão:
### Fluxo alternativo 1:
* O usuário acessa sua página de perfil.
* O usuário seleciona a opção de excluir seu cadastro.

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] Preencha os campos <nome dos campos> que são obrigatórios.
* [M2] Este(s) campos foram preenchidos de forma errônea.
* [M3] O campo CPF já foi cadastrado.
* [M4] Tem certeza que deseja excluir?
