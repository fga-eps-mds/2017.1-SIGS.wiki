# SIGS

## Relatório de Casos de Teste

| Data       | Responsável          | Versão   | Mudança realizada                                 |
| ---------- | -------------------- |:--------:| ------------------------------------------------- |
|**18/04/17**| Bruno Matias Casas  | 1.0  | Versão inicial do documento                         |

## Caso de Teste: Manter sessão

RCT2.1 - Criar sessão com um usuário válido

RCT2.2 - Erro ao criar sessão com dados de usuario invalido(senha)

RCT2.3 - Erro ao criar sessão com dados de usuário nvalido(e-mail)

RCT2.4 -  Notificação ao logar usuário com conta não ativa

RCT2.5 - Destruir Sessão

RCT2.6 -  Notificação ao tentar criar uma sessão quando já está em uma.

RCT2.7 -  Verificar se a sessão foi criada

RCT2.8 -  Verificar o id do usuário logado é o mesmo do current_user

RCT2.9 -  Verificar se quando a sessão foi destrida o current_user se iguala a nulo

RCT2.10 -  Verificar se retornou um respectivo level de permissão para um usuário

|Relatório do Caso de Teste   |Entrada   |  Resultados esperados | Resultados obtidos  |Status   |
|-----------------------------|----------|-----------------------|---------------------|---------|
|RCT2.1   |Acessar a página de login da aplicação.Preencher o text field de "E-mail" com o dado "test123".Preencher o password field de "Senha" com o dado "test123" Clicar no botão "Entrar"   |O sistema redireciona para a página inicial com a mensagem "Login realizado com sucesso".   |O sistema redirecionou corretamente para a página inicial, logando o usuário no sistema.   |OK.   |
|RCT2.2   |Acessar a página de login da aplicação.Preencher o text field de "E-mail" com o dado "test123". Preencher o password field de "Senha" com “1231234” Clicar no botão "Entrar".   |A página de login é recarregada com a mensagem "E-mail ou senha inválidos".   |A página foi recarregada corretamente com a mensagem de erro.   |OK.   |
|RCT2.3   |Acessar a página de login da aplicação.Preencher o text field de "E-mail" com  "test123@unb.br".Preencher o password field de "Senha" com o dado “test123” Clicar no botão "Entrar".  |A página de login é recarregada com a mensagem "E-mail ou senha inválidos".   |A página foi recarregada corretamente com a mensagem de erro.   |OK.   |
|RCT2.4   |Acessar a página de login da aplicação.Preencher o text field de "E-mail" com o dado "test1234".Preencher o password field de "Senha" com o dado "test1234" Clicar no botão "Entrar"   | A página de login é recarregada com a mensagem "Sua conta não está ativa".  | A página foi recarregada corretamente com a mensagem de notificação.  |OK.   |
|RCT2.5   |Se logar no sistema.Já na tela inicial clicar no link de “logout”   |O sistema redireciona para a página inicial com a mensagem "Usuário deslogado com sucesso".   |O sistema redirecionou corretamente para a página inicial, deslogando o usuário do sistema.   |OK.   |
|RCT2.6   |Acessar a página de login da aplicação.Preencher o text field de "E-mail" com o dado "test123".Preencher o password field de "Senha" com o dado "test123" Clicar no botão "Entrar",Entrar pela url no metodo “new” da user   |O sistema redireciona para a página inicial com a mensagem "Login realizado com sucesso". E logo após a troca de url ele volta para para pagina inicial com a mensagem “Você já está logado”   |corretamente para a página inicial, logando o usuário no sistema.E foi redirecionado novamente após a troca de url.   |OK.   |
|RCT2.7   |O usuário @user logado é colocado no metodo sign_in()   |Sessions[:user_id] ser igual a @user.id   |A sessions[:user_id] é igual a @user.id   |OK.   |
|RCT2.8   |O usuário @user logado é colocado no metodo sign_in()   |@current_user deve ser igual a @user   |A @current_user é igual a @user   |OK.   |
|RCT2.9   |O usuário @user logado é colocado no metodo sign_in()   |@current_user ,session[:user_id] e permission ser igual a nil   |@current_user ,session[:user_id] e permission é igual a nil   |OK.   |
|RCT2.10   |O usuário @user logado é colocado no metodo sign_in() e logo após ser testato é deslogado.O usuário @user1 logado é colocado no metodo sign_in() e logo após ser testato é deslogado.O usuário @user2 logado é colocado no metodo sign_in() e logo após ser testato é deslogado.   |Para @user @permission[:level] ser igual a 1.Para @user1 @permission[:level] ser igual a 2.Para @user2 @permission[:level] ser igual a 3.   |@user @permission[:level] é igual a 1.@user1 @permission[:level] é igual a 2.@user2 @permission[:level] é igual a 3.   |OK.   |
