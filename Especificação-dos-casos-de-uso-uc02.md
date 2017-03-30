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
