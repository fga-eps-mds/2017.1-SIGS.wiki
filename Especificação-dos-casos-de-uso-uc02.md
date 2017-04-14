# UC02 - Manter Sessão

### Histórico da Revisão

|    Data    | Versão |                  Descrição                 |      Autor      |
|:----------:|:------:|:------------------------------------------:|:---------------:|
| 27/03/2017 | 0.1    | Documento inicial                          | Rodrigo Dadamos |
| 27/03/2017 | 0.2    | Fluxo de Eventos                           | Rodrigo Dadamos |
| 27/03/2017 | 0.3    | Requisitos Especiais e Condições Prévias   | Rodrigo Dadamos |
| 27/03/2017 | 0.4    | Condições Posteriores e Pontos de Extensão | Rodrigo Dadamos |
| 30/03/2017 | 1.0    | Revisão                                    | Ateldy Brasil   |
| 08/04/2017 | 1.1 | Revisão | Rodrigo Dadamos |
| 08/04/2017 | 1.2 | Revisão Markdown | Rodrigo Dadamos |
| 14/04/2017 | 1.3 | Desmembramento dos Fluxos | Rodrigo Dadamos |

## Descrição:
Essa especificação de caso de uso trata sobre a ação de logar em uma sessão no sistema. Para utilizar o sistema os usuários deverão efetuar o login no mesmo, ou seja, os usuários devem se identificar com o seu nome de usuário e senha previamente cadastrados. Dessa forma o sistema valida a autenticação do usuário.

Os usuários, previamente cadastrados, devem acessar o sistema pelo endereço eletrônico (url) em um navegador de um computador com acesso à internet. Então os usuários devem identificar a área de login no sistema e preencher os campos nome de usuário e senha corretamente para que possam logar no sistema. Após ocorrer a verificação pelo sistema dos dados informados pelo usuário e, estando correta as informações, o usuário é logado no sistema sendo encaminhado para a tela principal do mesmo onde uma mensagem de boas-vindas é exibida. É possível também acessar a área restrita de visualização de salas.

## Atores:

* Coordenador
* Auxiliar do Departamento
* Assistente Administrativo


## Pré-condição:
Acessar o sistema por um navegador web de um computador com acesso a internet. Para se logar o usuário deverá estar cadastrado no sistema.

## Pós-Condição:
Após o usuário informar o Nome de Usuário e Senha corretamente e clicar em enviar, o sistema define o estado do usuário em questão como logado, o que permite o usuário acessar a área restrita de Visualizar Salas para usuários devidamente cadastrados e logados redirecionando o usuário para a tela principal do sistema emitindo uma mensagem de boas-vindas.

## Regra de Negócio (Campos e Validação):

|     Campo     |             Formato             | Obrigatoriedade | Valor |
|:-------------:|:-------------------------------:|:---------------:|:-----:|
| E-mail | String (de 3 a 50 caracteres)         | Sim             | Não   |
| Senha         | Password (de 6 a 20 caracteres) | Sim             | Não   |

* [RN01] O e-mail deve ser preenchido somente a parte antes do “@unb.br”.


## Fluxo Principal:

1. O usuário acessa o sistema.
2. O usuário identifica a área de login [FA01] [FA02].
3. O usuário preenche os campos Nome de Usuário e Senha corretamente [RN01] [FA03] [FA04].
4. O usuário clica em Logar.
5. O sistema verifica se os dados informados correspondem aos cadastrados no sistema.
6. O sistema encaminha o usuário logado para a tela principal.
7. O sistema emite [M1].
8. O caso de uso é encerrado.


## Fluxo Alternativo:

### [FA01] Usuário não lembra seu Nome de Usuário e/ou Senha
1. O usuário identifica o Esqueci Senha.
2. O usuário clica em Esqueci Senha.
3. O sistema pede para o usuário informar seu e-mail.
4. O usuário informa seu e-mail cadastrado no sistema.
5. O usuário clica em Enviar.
6. O sistema verifica se o e-mail está cadastrado.
7. O sistema envia um e-mail com a senha para o e-mail informado.
8. O sistema emite [M4].
9. O usuário acessa seu e-mail e recupera sua senha.

### [FA02] Usuário não lembra seu Nome de Usuário e/ou Senha e informa e-mail não cadastrado
1. O usuário identifica o Esqueci Senha.
2. O usuário clica em Esqueci Senha.
3. O sistema pede para o usuário informar seu e-mail.
4. O usuário informa um e-mail não cadastrado no sistema.
5. O usuário clica em Enviar.
6. O sistema verifica se o e-mail está cadastrado.
7. O sistema emite [M5].

### [FA03] Usuário informa Nome e/ou Senha incorreta(s)
1. O usuário preenche os campos Nome de Usuário e/ou Senha incorretamente.
2. O usuário clica em Logar.
3. O sistema não efetua o login mantendo o usuário na mesma tela.
4. O sistema emite [M2].

### [FA04] Usuário não preenche Nome e/ou Senha
1. O usuário não preenche os campos Nome de Usuário e/ou Senha.
2. O usuário clica em Logar.
3. O sistema não efetua o login mantendo o usuário na mesma tela.
4. O sistema emite [M3].
5. O sistema foca o usuário no campo Nome de Usuário.

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] Bem-vindo(a) <usuário>.
* [M2] Usuário e/ou senha desconhecido(s).
* [M3] Favor preencher os campos Nome de Usuário e Senha corretamente.
* [M4] E-mail enviado com sucesso.
* [M5] Usuário não cadastrado.
