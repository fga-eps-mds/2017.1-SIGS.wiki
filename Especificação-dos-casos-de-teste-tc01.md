# Teste de caso TC01 do UC01 - Manter usuário

## Histórico de Revisão
Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|30-03-2017| Wallacy  Braz | 0.1 | TC01-1 Formulário de cadastro correto adicionado|
|30-03-2017| Wallacy Braz | 0.2 | TC01-2 Campos inválidos|
|30-03-2017| Wallacy Braz | 0.3 | TC01-3 Alteração correta nos dados |
|30-03-2017| Wallacy Braz | 0.3 | TC01-4 Entrada inválida de dados - alteração |
|30-03-2017| Wallacy Braz | 0.4 | TC01-5 Visualização de dados |
|30-03-2017| Wallacy Braz | 0.5 | TC01-6 Exclusão de cadastro |

## TC01-1 : formulário de cadastro correto

### Descrição

Testa a condição na qual o usuário insere dados válidos durante o processo de cadastro

### Pré-condições

O usuário deve estar na página de cadastro.

### Inputs do teste

O usuário entra com nome completo, CPF, e-mail, tipo de conta, curso, senha e confirmar senha. logo em seguida clicar em confirmar cadastro.

### Resultados esperados

É mostrado uma mensagem ao usuário dizendo que ele deve aguardar a confirmação do administrador de sistema.

### Pós-condições

O usuário se encontra na página logon do sistema.


## TC01-2 : formulário possui campos inválidos

### Descrição

Testa a condição na qual o usuário insere dados inválidos durante o preechimento do formulário.

### Pré-condições

O usuário deve estar na página de cadastro.

### Inputs do Teste

O usuário deixa de preencher pelo menos um campo obrigatório dentre nome completo, CPF, e-mail, tipo de conta, curso, senha, confirmar senha, e clica em confirmar cadastro.

### Resultados esperados

O sistema exibe uma mensagem notificando ao usuário de qual campo ele preencheu incorreto ou deixou vazio.

### Pós-condições

O usuário está na página de preechimento do formulário de cadastro.


## TC01-3 : Usuário altera dados

### Descrição

Testa condição no qual o usuário tenta fazer alteração de seus dados e preenche o formulário com dados válidos.

### Pré-condições

Usuário se encontra na página de alteração de cadastro.

### Inputs do Teste

Usuário insere novo nome completo, E-mail, senha e confirmar senha. Além de submeter alterações.

### Resultados esperados

Uma mensagem de alteração bem sucedida é mostrada ao usuário além de redireciona-lo à página inicial do sistema.

### Pós-condições

O usuário se encontra na página inicial do sistema.


## TC01-4 : Usuário digita dados inválidos na alteração de cadastro

### Descrição

Testa condição na qual o usuário tenta alterar seus dados fornecendo ou uma entrada inválida, ou nula, ou redundante.

### Pré-condições

Usuário se encontra na página de alteração de cadastro.

### Inputs do Teste

O usuário insere nenhum ou deixa pelo menos um campo em branco, ou insere dados inválidos ou tenta inserir um dado que já existe em seu cadastro. Também confirma solicitação.

### Resultados esperados

Uma notificação adjacente ao campo inválido ou nulo ou redundante é mostrada ao usuário, fornecendo detalhes da invalidez e como corrigi-la.

### Pós-condições

O usuário permanece na página de alteração de cadastro. Os campos inválidos estão com as notificações e os campos válidos permanecem preenchidos.


## TC01-5 : Usuário visualiza seus dados

### Descrição

Testa condição na qual o usuário tenta visualizar seus dados.

### Pré-condições

Usuário está na pagina inicial do sistema.

### Inputs do Teste

Usuário seleciona opção de visualizar cadastro da página inicial.

### Resultados esperados

Usuário é redirecionado para página de visualização de dados, onde é possuir ver todos os seus dados cadastrados no sistema.

### Pós-condições

Usuário se encontra na pagina de visualização de dados.

## TC01-6 : Usuário exclui cadastro

### Descrição

Testa condição na qual usuário tenta excluir seu cadastro.

### Pré-condições

Usuário se encontra na pagina de exclusão de cadastro.

### Inputs do Teste

Usuário seleciona a opção de excluir seu cadastro do sistema, e confirma exclusão.

### Resultados esperados

Uma mensagem de confirmação de eclusão é mostrada ao usuário, e logo em seguida o mesmo é redirecionado a página de logon do sistema.

### Pós-condições

O usuário se encontra na página de logon do sistema.
