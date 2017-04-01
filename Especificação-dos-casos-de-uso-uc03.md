# UC03 - Solicitar Cadastro

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 01/04/2017 | 1.0    | Descrição, Atores, Pré-Condição e Pós-Condição. | Carlos Aragon                 |

## Descrição:
Realizar a solicitação do cadastro de um usuário no sistema.

## Atores:
* Coordenador.
* SAA.
* Secretaria da Prefeitura.

## Precondição:
É essencial enviar o formulário de dados da pessoa física para o sistema.  

## Pós-Condição:
Após o usuário enviar o formulário de cadastro, é necessário ter a aprovação do usuário Secretaria da Prefeitura para ter o cadastro concluído com êxito.

## Regra de Negócio (Campos e Validação):

|      Campo      |             Formato             | Obrigatoriedade |                     Valor                    |
|:---------------:|:-------------------------------:|:---------------:|:--------------------------------------------:|
| Nome completo   | String (100 caracteres)         | Sim             | Não                                          |
| CPF             | String (11 caracteres)          | Sim             | 000.000.000-00                               |
| Email           | String (50 caracteres)          | Sim             | Não                                          |
| Tipo de Conta   | Campo de Droplist               | Sim             | Coordenador, SAA ou Secretaria da Prefeitura |
| Curso           | Campo de Droplist               | Coordenador     | Todos os cursos                              |
| Senha           | Password (de 6 a 20 caracteres) | Sim             | Não                                          |
| Confirmar Senha | Password (de 6 a 20 caracteres) | Sim             | Não                                          |

* [RN1] A senha deve conter no mínimo uma letra maiúscula, deve conter letras e números e não pode conter caracteres especiais (*$#@).
* [RN2] O nome deve conter no mínimo 3 caracteres.
* [RN3] O CPF deve conter exatamente 11 caracteres.
* [RN4] O email deve conter no mínimo 10 caracteres.
* [RN5] O campo curso só está ativo para contas do tipo coordenador.

## Fluxo Principal:

* O usuário acessa a página de cadastro do sistema.
* O sistema solicita ao usuário o preenchimento  dos campos.
* O usuário preenche os campos solicitados.
* O sistema irá validar os campos preenchidos.
* Os dados serão cadastrados no banco de dados.
* O sistema exibe que o usuário deve esperar a aprovação do administrador.
* O administrador irá aprovar o cadastro.


## Fluxo Alternativo:
### Fluxo alternativo 1:
* O usuário acessa a página de login do sistema.
* O sistema solicita as informações do usuário.
* O usuário não preenche algum ou nenhum campo obrigatório;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário;
* [M1]

### Fluxo alternativo 2:
* O usuário acessa a página de login do sistema.
* O sistema solicita as informações do usuário.
* O usuário preenche de forma errônea algum campo obrigatório;
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar erro no formulário;
* [M2]

### Fluxo alternativo 3:
* O usuário acessa a página de login do sistema.
* O sistema solicita as informações do usuário.
* O usuário preenche o  formulário corretamente.
* O usuário clica em Enviar;
* O sistema irá validar os campos preenchidos.
* O sistema irá detectar duplicidade de cpf;
* [M3]

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] Preencha os campos <nome dos campos> que são obrigatórios.
* [M2] Este(s) campos foram preenchidos de forma errônea.
* [M3] O campo CPF já foi cadastrado.
* [M4] Tem certeza que deseja excluir?
