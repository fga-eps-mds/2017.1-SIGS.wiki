#Teste de caso TC01 do UC01 - Manter usuário

##Histórico de Revisão
Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|30-03-2017| Wallacy  Braz | 0.1 | TC01-1 Formulário de cadastro correto adicionado|
|30-03-2017| Wallacy Braz | 0.2 | TC01-2 Campos inválidos|

## TC01-1 : formulário de cadastro correto

### Descrição

Testa a condição de quando o usuário insere dados válidos durante o processo de cadastro

### pré-condições

O usuário deve possuir acesso à internet e estar na página de cadastro

### inputs do teste

O usuário entra com nome completo, cpf, email, tipo de conta, curso, senha e confirmar senha. logo em seguida clicar em confirmar cadastro.

### resultados esperados

É mostrado uma mensagem ao usuário dizendo que ele deve aguardar a confirmação do administrador de sistema.

### pós-condições

O usuário se encontra na página inicial do sistema, porém ainda não logado no mesmo.


## TC01-2 : formulário possui campos inválidos

### Descrição

Testa a condição de quando o usuário insere dados inválidos durante o preechimento do formulário

### pré-condições

O usuário deve possuir acesso à internet e estar na página de cadastro

### inputs do Teste

O usuário deixa de preencher pelo menos um campo obrigatório e clica em confirmar cadastro.

### resultados esperados

O sistema exibe uma mensagem notificando ao usuário de qual campo ele preencheu incorreto ou deixar vazio.

### pós-condições

O usuário está na página de preechimento do formulário de cadastro.
