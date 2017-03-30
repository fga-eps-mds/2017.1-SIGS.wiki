# UC01 - Manter Usuário 

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 27/03/2017 | 0.1    | Descrição, Atores, Pré-Condição e Pós-Condição. | Daniel Marques                 |
| 28/03/2017 | 0.2    | Regras de Negócio.                              | Daniel Marques                 |
| 28/03/2017 | 0.3    | Fluxo Principal.                                | Daniel Marques e Carlos Aragon |
| 29/03/2017 | 0.4    | Fluxo Alternativo e Mensagens                   | Daniel Marques                 |
| 30/03/2017 | 1.0    | Revisão                                         | Ateldy Brasil                  |

## Descrição:
Realizar as 4 funções de gerenciamento de conta do usuário, sendo elas, cadastro no sistema, alteração dos dados, visualização dos dados e  exclusão da conta. 

**Cadastro:** para utilizar as funcionalidades do sistema é necessário estar cadastrado no sistema.

**Alteração:** o usuário pode alterar dados da sua conta.

**Visualização:** o usuário pode visualizar seus dados da sua conta.

**Exclusão:**  o usuário pode excluir sua conta do sistema.

## Atores:
* Coordenador.
* SAA.
* Secretaria da Prefeitura.

## Precondição:
**Cadastro:** é essencial enviar o formulário de dados da pessoa física para o sistema.  Após os dois tipos de usuário Coordenador e SAA enviarem o formulário de cadastro, é necessário ter a aprovação do usuário Secretaria da Prefeitura para ter o cadastro concluído com êxito.

**Alteração:** para realizar essa função é necessário estar cadastrado e logado no banco de dados do sistema.

**Visualização:** para realizar essa função é necessário estar cadastrado e logado no banco de dados do sistema.

**Exclusão:** para realizar essa função é necessário estar cadastrado, logado no banco de dados do sistema e haver no mínimo duas ou mais contas do mesmo tipo, ou seja, o Coordenador só poderá excluir sua conta se houver mais uma conta do tipo Coordenador do mesmo curso designado.

## Pós-Condição:

**Cadastro:** Abrir a página de login inicial.

**Alteração:** Abrir a página com as funcionalidades do sistema que o usuário pode realizar.

**Visualização:** Abrir a página com as funcionalidades do sistema que o usuário pode realizar.

**Exclusão:** Abrir página de login inicial. Abrir a janela com as funcionalidades do sistema que o usuário pode realizar.

## Regra de Negócio (Campos e Validação):

### Cadastro:

|      Campo      |             Formato             | Obrigatoriedade |                     Valor                    |
|:---------------:|:-------------------------------:|:---------------:|:--------------------------------------------:|
| Nome completo   | String (100 caracteres)         | Sim             | Não                                          |
| CPF             | String (11 caracteres)          | Sim             | 000.000.000-00                               |
| Email           | String (50 caracteres)          | Sim             | Não                                          |
| Tipo de Conta   | Campo de Droplist               | Sim             | Coordenador, SAA ou Secretaria da Prefeitura |
| Curso           | Campo de Droplist               | Coordenador     | Todos os cursos                              |
| Senha           | Password (de 6 a 20 caracteres) | Sim             | Não                                          |
| Confirmar Senha | Password (de 6 a 20 caracteres) | Sim             | Não                                          |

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

### Cadastro:
* O usuário acessa a página de login do sistema.
* O sistema solicita nome completo, email, CPF, tipo de conta, curso, registro de funcionário, senha e confirmar senha ao ator Coordenador ou SAA.
* O usuário informa seu nome completo, email, CPF, o tipo de conta desejado, o curso, o registro de funcionário, senha e confirmação senha.
* O sistema irá validar os campos preenchidos.
* Os dados serão cadastrados no banco de dados.
* O sistema exibe que o usuário deve esperar a aprovação do administrador.
* O administrador irá aprovar o cadastro do ator Coordenador ou SAA.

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

### Cadastro:
### Fluxo alternativo 1:
* O usuário acessa a página de login do sistema.
* O sistema solicita nome completo, email, cpf, tipo de conta, curso, registro de funcionário, senha e confirmar senha ao ator Coordenador ou SAA.
* O usuário não preenche algum ou nenhum campo obrigatório;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário; 
* [M1]

### Fluxo alternativo 2:
* O usuário acessa a página de login do sistema.
* O sistema solicita nome completo, email, cpf, tipo de conta, curso, registro de funcionário, senha e confirmar senha ao ator Coordenador ou SAA.
* O usuário preenche de forma errônea algum campo obrigatório;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário;
* [M2]

### Fluxo alternativo 3:
* O usuário acessa a página de login do sistema.
* O sistema solicita nome completo, email, cpf, tipo de conta, curso, registro de funcionário, senha e confirmar senha ao ator Coordenador ou SAA.
* O usuário preenche o  formulário corretamente.
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar duplicidade de cpf;
* [M3]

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

# UC02 - Manter Sessão

### Histórico da Revisão

|    Data    | Versão |                  Descrição                 |      Autor      |
|:----------:|:------:|:------------------------------------------:|:---------------:|
| 27/03/2017 | 0.1    | Documento inicial                          | Rodrigo Dadamos |
| 27/03/2017 | 0.2    | Fluxo de Eventos                           | Rodrigo Dadamos |
| 27/03/2017 | 0.3    | Requisitos Especiais e Condições Prévias   | Rodrigo Dadamos |
| 27/03/2017 | 0.4    | Condições Posteriores e Pontos de Extensão | Rodrigo Dadamos |
| 30/03/2017 | 1.0    | Revisão                                    | Ateldy Brasil   |

## Descrição:
	Essa especificação de caso de uso trata sobre a ação de logar em uma sessão no sistema. Para utilizar o sistema os usuários deverão efetuar o login no mesmo, ou seja, os usuários devem se identificar com o seu nome de usuário e senha previamente cadastrados. Dessa forma o sistema valida a autenticação do usuário.
	Os usuários, previamente cadastrados, devem acessar o sistema pelo endereço eletrônico (url) em um navegador de um computador com acesso à internet. Então os usuários devem identificar a área de login no sistema e preencher os campos nome de usuário e senha corretamente para que possam logar no sistema. Após ocorrer a verificação pelo sistema dos dados informados pelo usuário e, estando correta as informações, o usuário é logado no sistema sendo encaminhado para a tela principal do mesmo onde uma mensagem de boas-vindas é exibida. É possível também acessar a área restrita de visualização de salas.

## Atores:

* Coordenador
* SAA 
* Secretaria de Prefeitura

## Precondição:
	Acessar o sistema por um navegador web de um computador com acesso a internet. Para se logar o usuário deverá estar cadastrado no sistema.

## Pós-Condição:
	Após o usuário informar o Nome de Usuário e Senha corretamente e clicar em enviar, o sistema define o estado do usuário em questão como logado, o que permite o usuário acessar a área restrita de Visualizar Salas para usuários devidamente cadastrados e logados redirecionando o usuário para a tela principal do sistema emitindo uma mensagem de boas-vindas.

## Regra de Negócio (Campos e Validação):

|     Campo     |             Formato             | Obrigatoriedade | Valor |
|:-------------:|:-------------------------------:|:---------------:|:-----:|
| Nome completo | String (100 caracteres)         | Sim             | Não   |
| Senha         | Password (de 6 a 20 caracteres) | Sim             | Não   |


## Fluxo Principal:

* A1 - O usuário acessa o sistema e identifica a área de login
* A2 - O usuário preenche os campos Nome de Usuário e Senha corretamente e clica em Logar
* S1 - O sistema verifica se os dados informados correspondem aos cadastrados no sistema
* S2 - O sistema encaminha o usuário logado para a tela principal e emite [M1]
* O caso de uso é encerrado.	

## Fluxo Alternativo:

### Usuário informa Nome e/ou Senha incorreta(s)
	Esse fluxo se inicia após o A1 do fluxo principal.
* A1 - O usuário preenche os campos Nome de Usuário e/ou Senha incorretamente e clica em Logar
* S1 - O sistema não efetua o login mantendo o usuário na mesma tela e emite [M2]
* Fim desse fluxo.


### Usuário não preenche Nome e/ou Senha
	Esse fluxo se inicia após o A1 do fluxo básico.
* A1 - O usuário não preenche os campos Nome de Usuário e/ou Senha e clica em Logar
* S1 - O sistema não efetua o login mantendo o usuário na mesma tela, emite [M3], e foca o usuário no campo Nome de Usuário
* Fim desse fluxo.

### Usuário não lembra seu Nome de Usuário e/ou Senha
	Esse fluxo se inicia após o A1 do fluxo básico.
* A1 - O usuário identifica e clica em Esqueci Senha
* S1 - O sistema pede para o usuário informar seu e-mail
* A2 - O usuário informa seu e-mail cadastrado no sistema em clica em Enviar
* S2 - O sistema verifica se o e-mail está cadastrado, se estiver envia um e-mail com a senha para o e-mail informado e emite [M4]. Se o e-mail não estiver cadastrado o sistema emite [M5]
* A3 - O usuário acessa seu e-mail e recupera sua senha
* Fim desse fluxo.

## Mensagem:
 
* [M1] Bem-vindo(a) <usuário>.
* [M2] Usuário e/ou senha desconhecido(s).
* [M3] Favor preencher os campos Nome de Usuário e Senha corretamente
* [M4] E-mail enviado com sucesso
* [M5] Usuário não cadastrado










