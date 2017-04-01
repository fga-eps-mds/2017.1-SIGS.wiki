# UC04 - Aprovar cadastro

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 01/04/2017 | 1.0    | Revisão | Carlos Aragon                 |

## Descrição:
Aprovar solicitações de cadastro no sistema. 

## Atores:
* Secretaria da Prefeitura.

## Precondição:
* Cadastrar deve ter sido executado antes por algum visitante ao site.;
* O usuário Administrador deve estar logado no sistema.

## Pós-Condição:
O usuário solicitante que possuir seu cadastro aprovado pelo usuário Administrador, passa a possuir acesso ao sistema de acordo com os privilégios associados pelo seu tipo de usuário definido no momento da aprovação.

## Regra de Negócio (Campos e Validação):

|      Campo      |             Formato             | Obrigatoriedade |                     Valor                    |
|:---------------:|:-------------------------------:|:---------------:|:--------------------------------------------:|
| Perfil de Usuário  | String (100 caracteres)         | Sim             | Administrador Coordenador SAA     |

## Fluxo Principal:
* Selecionar Gerenciar Usuários.
* Selecionar um usuário com cadastro pendente.
* Visualizar as informações fornecidas durante o cadastro.
* Selecionar a opção “Aprovar”.
* Indicar o tipo de usuário.
* Confirmar Cadastro.

## Fluxo Alternativo:
### Fluxo alternativo 1:
* Selecionar a opção “Recusar”.
* Indicar o motivo da Recusa.
* Confirmar Recusa.

### Fluxo alternativo 2:
* Selecionar a opção “Recusar”.
* Cancelar a recusa.
* Aprovar o usuário.
