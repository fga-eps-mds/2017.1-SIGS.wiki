# Teste de caso TC02 do UC02 - Manter sessão

## Histórico de Revisão
Data       | Responsável          |Versão   | Mudança realizada                                  |  
|------------|----------------------|---|--------------------------------------------------- |
|30-03-2017| Bruno Matias Casas | 0.1 | TC02-1 Formulário de login correto|
|30-03-2017| Bruno Matias Casas | 0.2 | TC02-2 Formulário possui campos incorretos|


## TC02-1 : Formulário de login correto

### Descrição

Testa condição que usuário insere dados válidos na página de login.

### Pré-condições

O usuário deve estar na página de login e com o cadastro validado pelo administrador.

### Inputs do teste

O usuário entra com CPF e senha, logo em seguida clica em entrar.

### Resultados esperados

É mostrado uma mensagem ao usuário dizendo que ele foi logado com sucesso além de ser direcionado a página inicial do sistema.

### Pós-condições

O usuário se encontra na página principal do sistema.

## TC02-2 : Formulário possui campos incorretos

### Descrição

Testa a condição na qual o usuário insere dados incorretos durante o preechimento do formulário.

### Pré-condições

O usuário deve estar na página de login e com o cadastro validado pelo administrador.

### Inputs do teste

O usuário entra ou com CPF ou senha incorretos, logo em seguida clica em entrar.

### Resultados esperados

É mostrado uma mensagem ao usuário dizendo que ou CPF ou senha estão incorretos.

### Pós-condições

O usuário se encontra na mesma página de login.
