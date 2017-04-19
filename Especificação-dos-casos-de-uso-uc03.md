# UC03 - Solicitar Cadastro

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 01/04/2017 | 1.0    | Descrição, Atores, Pré-Condição e Pós-Condição. | Carlos Aragon                 |
| 09/04/2017 | 1.1    | Correção dos atores, fluxo principal, fluxos alternativos, mensagens e regra de negócio. | Daniel Marques                 |
| 15/04/2017 | 1.2    | Revisão.                                         | Carlos Aragon                 |

## Descrição:
Realizar a solicitação do cadastro de um usuário no sistema.

## Atores:
* Usuário não cadastrado. 

## Precondição:
Não há pré condição.

## Pós-Condição:
Após o usuário enviar o formulário de cadastro, é necessário ter a aprovação do usuário Secretaria da Prefeitura para ter o cadastro concluído com êxito.

## Regra de Negócio (Campos e Validação):

|      Campo      |             Formato             | Obrigatoriedade |                     Valor                    |
|:---------------:|:-------------------------------:|:---------------:|:--------------------------------------------:|
| Nome completo   | String (de 3 a 100 caracteres)         | Sim             | Não                                          |
| CPF             | String (exatamente 11 caracteres)          | Sim             | 000.000.000-00                               |
| Email           | String (de 3 a 50 caracteres)          | Sim             | Não                                          |
| Tipo de Usuário | Campo de Droplist               | Sim             | Coordenador, Auxiliar de Departamento e Assistente Administrativo |
| Matrícula       | Integer (exatamente 9 caracteres) | Sim | 000000000 |
| Curso           | Campo de Droplist               | Coordenador     | Todos os cursos                              |
| Departamento           | Campo de Droplist               | Auxiliar de Departamento     | Todos os departamentos   |
| Senha           | Password (de 6 a 20 caracteres) | Sim             | Não                                          |
| Confirmar Senha | Password (de 6 a 20 caracteres) | Sim             | Não                                          |

* [RN01] O CPF deve conter exatamente 11 caracteres e somente números.
* [RN02] O CPF deve ser único no banco de dados do sistema.
* [RN03] O campo Curso só estará visível para contas do tipo Coordenador.
* [RN04] O campo Departamento só estará visível para contas do tipo Auxiliar do Departamento.
* [RN05] Não pode haver mais de um usuário do tipo Coordenador do mesmo curso.


## Fluxo Principal:

1. O usuário acessa a página de cadastro do sistema.
2. O sistema solicita ao usuário o preenchimento dos campos.
3. O usuário preenche os campos solicitados [RN01] [RN02] [RN03] [RN04].
4. O usuário clica em Solicitar Cadastro.
5. O sistema irá validar os campos preenchidos [FA01] [FA02].
6. O sistema irá validar se há duplicidade de cpf no banco dados [RN02] [FA03].
7. O sistema irá validar se há a existência de algum usuário do tipo Coordenador do mesmo curso ou usuário do tipo Auxiliar de Departamento do mesmo departamento no banco de dados [RN05] [FA04].
8. O sistema irá cadastrar o usuário no banco de dados.
9. O sistema exibe que o usuário deve esperar a aprovação do administrador.
10. O caso de uso é encerrado.



## Fluxo Alternativo:
### [FA01] Usuário não preenche algum campo:
1. O sistema irá detectar que os campos não estão preenchidos.
2. O sistema retorna para o passo 2 do fluxo principal com [M1].

### [FA02] Usuário preenche algum campo incorretamente:
1. O sistema irá detectar que os campos foram preenchidos de forma incorretamente.
2. O sistema retorna para o passo 2 do fluxo principal com [M2].

### [FA03] Usuário informa cpf, email ou matrícula já cadastrado:
1. O sistema irá detectar duplicidade de cpf, email ou matrícula no banco de dados do sistema.
2. O sistema retorna para o passo 2 do fluxo principal com [M3].

### [FA04] Duplicidade de coordenadores
1. O sistema irá detectar duplicidade de Coordenador do mesmo curso no banco de dados do sistema.
2. O sistema retorna para o passo 2 do fluxo principal com [M4].

### [FA05] Duplicidade de auxiliares
1. O sistema irá detectar duplicidade de Auxiliar de Departamento do mesmo departamento.
2. O sistema retorna para o passo 2 do fluxo principal com [M5].

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] Os campos <nomes de cada campo> devem ser preenchidos.
* [M2] Os campos <nomes de cada campo> foram preenchidos de forma incorreta.
* [M3] O campo(s) <nome dos campos> já foram cadastrados.
* [M4] Não é possível cadastrar mais de um Coordenador em um mesmo curso.
* [M5] Não é possível cadastrar mais de um Auxiliar de Departamento em um mesmo departamento.
