# UC04 - Aprovar cadastro

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 01/04/2017 | 1.0    | Revisão | Carlos Aragon                 |
| 09/04/2017 | 1.1    | Correção dos atores, fluxo principal, fluxos alternativos, mensagens e regra de negócio | Daniel Marques                 |
| 15/04/2017 | 1.2    | Revisão | Carlos Aragon                 |

## Descrição:
Aprovar solicitações de cadastro no sistema.

## Atores:
* Assistente Administrativo.

## Precondição:
* A funcionalidade Solicitar Cadastro deve ter sido executado antes por algum visitante ao site.
* O usuário do tipo Assistente Administrativo deve estar logado no sistema.

## Pós-Condição:
O usuário solicitante que possuir seu cadastro aprovado pelo usuário Administrador, passa a possuir acesso ao sistema de acordo com os privilégios associados pelo seu tipo de usuário definido no momento da aprovação.

## Regra de Negócio (Campos e Validação):

|      Campo      |             Formato             | Obrigatoriedade |                     Valor                    |
|:---------------:|:-------------------------------:|:---------------:|:--------------------------------------------:|
| Tipo de Conta  | Campo de Droplist         | Sim             | Coordenador, Auxiliar de Departamento e Assistente Administrativo    |

* [RN01] Se não houver nenhuma solicitação pendente, o sistema deve mostrar uma mensagem que não há nenhuma solicitação pendente.
* [RN02] A visualização das solicitações deve ter um filtro por tipo de Conta.
* [RN03] As solicitações devem ser apresentadas por meio de tabela.
* [RN04] Deve haver um botão detalhes para apresentar de forma completa todos os campos do usuário que solicitou o cadastro.
* [RN05] Caso houver reprovação de solicitação de cadastro é necessário relatar o motivo da recusa da solicitação para o mesmo usuário que solicitou.

## Fluxo Principal:
1. O usuário do tipo Assistente Administrativo acessa sua página de perfil.
2. O usuário do tipo Assistente Administrativo acessa a página de aprovação de cadastro [FA01].
3. O sistema mostra as solicitações pendentes.
4. O usuário do tipo Assistente Administrativo visualiza as solicitações pendentes [FA02] [FA03].
5. O usuário do tipo Assistente Administrativo checa as informações do usuário que solicitou o cadastro.
6. O usuário do tipo Assistente Administrativo clica em Aprovar [M1] [FA04].
7. O sistema notifica o usuário da solicitação que houve a aprovação de seu cadastro.
8. O sistema libera as funcionalidades para o usuário com o cadastro aprovado.
9. Caso de uso encerrado.

## Fluxo Alternativo:
### [FA01] Não há nenhuma solicitação pendente:
1. O sistema mostra uma mensagem dizendo que não há nenhuma solicitação pendente.
2. O sistema vai para o passo 9 do fluxo principal.

### [FA02] O usuário usa o filtro por Tipo de Conta :
1. O sistema mostra somente as solicitações de cadastro com o tipo de conta pedido.
2. O sistema vai para o passo 5 do fluxo principal.

### [FA03] O usuário clica em Detalhar:
1. O sistema redireciona para a página de detalhamento de informações da solicitação.
2. O sistema vai para o passo 5 do fluxo principal.

### [FA04] O usuário clica em Recusar:
1. O sistema solicita o motivo da recusa da solicitação por escrito para o usuário do tipo Assistente Administrativo.
2. O sistema notifica o usuário da solicitação que houve a recusa de seu cadastro [M2].
3. O sistema vai para o passo 9 do fluxo principal.

## Mensagem:
* [Um campo específico, com identificador das mensagens que serão apresentadas pelo sistema]
* [M1] A solicitação foi aprovada com sucesso.
* [M2] A solicitação foi recusada e a justificativa foi enviada ao usuário da solicitação.
