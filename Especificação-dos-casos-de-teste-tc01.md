#Teste de caso TC01 do UC01 - Manter usuário

##Histórico de Revisão
Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|30-03-2017| Wallacy  Braz | 0.1 | TC01-1 Formulário de cadastro correto adicionado|
|30-03-2017| Wallacy Braz | 0.2 | TC01-2 Campos inválidos|
|30-03-2017| Wallacy Braz | 0.3 | TC01-3 Logon sucesso |
|30-03-2017| Wallacy Braz | 0.4 | TC01-4 Logon inválido|


## TC01-1 : formulário de cadastro correto

### Descrição

Testa a condição de quando o usuário insere dados válidos durante o processo de cadastro

### Pré-condições

O usuário deve possuir acesso à internet e estar na página de cadastro

### Inputs do teste

O usuário entra com nome completo, cpf, email, tipo de conta, curso, senha e confirmar senha. logo em seguida clicar em confirmar cadastro.

### Resultados esperados

É mostrado uma mensagem ao usuário dizendo que ele deve aguardar a confirmação do administrador de sistema.

### Pós-condições

O usuário se encontra na página inicial do sistema, porém ainda não logado no mesmo.


## TC01-2 : formulário possui campos inválidos

### Descrição

Testa a condição de quando o usuário insere dados inválidos durante o preechimento do formulário

### Pré-condições

O usuário deve possuir acesso à internet e estar na página de cadastro

### Inputs do Teste

O usuário deixa de preencher pelo menos um campo obrigatório e clica em confirmar cadastro.

### Resultados esperados

O sistema exibe uma mensagem notificando ao usuário de qual campo ele preencheu incorreto ou deixar vazio.

### Pós-condições

O usuário está na página de preechimento do formulário de cadastro.

## TC01-3 : Usuário loga no sistema com sucesso

### Descrição

Testa a condição de quando o usuário entra com usuário e senha válidos na tela de login.

### Pré-condições

O usuário se encontra na tela de login e possui cadastro validado por administrador no banco de dados.

### Inputs do Teste

O usuário preenche os campos de login e senha com valores válidos e clica em logar.

### Resultados esperados

O usuário é redirecionado a página inicial do sistema.

### Pós-condições

O usuário se encontra na página principal do sistema.


## TC01-4 : Usuário insere login ou senha inválidos

### Descrição

Visa testar a condição existente quando na tela de login, o usuário digita ou login ou senha inválidos.

### Pré-condições

O usuário deve estar na tela de login.

### Inputs do Teste

O usuário digita login ou senha inválida nos respectivos campos.

### Resultados esperados

Uma mensagem é mostrado notificando o usuário de que login ou senha são inválidos.

### Pós-condições

O usuário se encontra na página de login.

## TC01-5 : Usuário altera dados

### Descrição



### Pré-condições

### Inputs do Teste

### Resultados esperados

### Pós-condições
