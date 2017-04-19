

# SIGS

Relatório de Casos de Teste

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 18/04/2017 | 1.0 | Versão inicial do documento | Wallacy Braz |



## Caso de teste:  Gerenciar Usuário


**Precondição:**  **O usuário com cadastro válido e com sessão devidamente ativa, seja ele assistente administrativo, coordenador ou auxiliar de departamento.**

**RCT1.1**  **-  O usuário tenta visualizar seus dados.**

**RCT1.2**  **- O usuário tenta editar seus dados.**

**RCT1.3 - O usuário tenta editar seus dados com dados inválidos.**

**RCT1.4 - O usuário tenta excluir seu cadastro.**



| Relatório do Caso de Teste | Entrada | Resultados esperados | Resultados obtidos | Status |
| --- | --- | --- | --- | --- |
| RCT1.1 | O usuário clica em visualizar cadastro , seja ele qualquer tipo de usuário. | Os dados do usuário devem ser atualizados e o sistema deve redirecionar o mesmo para sua página de visualização. |            O usuário teve seus dados atualizados e foi direcionado para sua página de visualização. | ok |
| RCT1.2 | O usuário entra com os seus dados que deseja editar(Nome,senha e confirmar senha) válidos e solicita a edição. | O usuário é notificado de que a atualização dos dados foi bem sucedida e é redirecionado para sua página de visualização | Os dados foram validados com sucesso e o foi obtida a notificação e o redirecionamento completo. | ok |
| RCT1.3 | O usuário entra com nome,senha e confirmar senha  que deseja editar, porém inválidos. | O usuário deverá ser notificado de que há campos inválidos e os dados não devem ser alterados. | Os dados foram atualizados e o mesmo continua na mesma página. | ok |
| RCT1.4 | O usuário tenta deletar seu próprio cadastro. | O usuário deverá ser redirecionado para a página de log\_in. | O usuário foi notificado da exclusão da conta e foi direcionado para o log\_in. | ok |
