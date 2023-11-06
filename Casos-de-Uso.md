# Casos de uso Completos
### Login - CDU002
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja utilizar as funcionalidades da aplicação
* **Fluxo Principal:**
* * Usuário informa seu e-mail e sua senha
* * Sistema verifica se o e-mail existe no sistema
* * Sistema verifica se a senha informada é a mesma senha vinculada aquele e-mail
* * Sistema permite o acesso do usuário a sua conta
* **Fluxo Alternativo:**
* 1. E-mail não existe no sistema
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos
* 2. Senha informada não está vinculada ao e-mail informado
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos

### Edição de conta - CDU004
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja fazer modificações na sua conta
* **Fluxo Principal:**
* * Usuário acessa a funcionalidade de Edição de conta
* * Usuário informa novo nome para conta
* * Usuário informa novo e-mail para conta
* * Usuário informa nova senha para conta
* * Sistema exige que o usuário informe seu e-mail e senha atual para confirmação
* * Sistema realiza as modificações
* **Fluxo Alternativo:**
* 1. E-mail e senha atual informados não correspondem ao e-mail e senha atuais
* * * Sistema pede para que o usuário informe seu e-mail e senha atuais

### Envio e recebimento de mensagem - CDU006
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Remetente e Destinatário
* **Interessados:**
* * Usuário deseja enviar uma mensagem para outro usuário
* * Usuário deseja receber uma mensagem de outro usuário
* **Fluxo Principal:**
* * Usuário seleciona um contato ou grupo
* * Remetente escreve e envia a mensagem
* * Sistema envia a mensagem até o destinatário
* * Sistema confirma o envio para o remetente da mensagem e notifica o destinatário de uma nova mensagem
* * Destinatário visualiza a mensagem
* * Sistema confirma a visualização da mensagem para o remetente
* **Fluxo Alternativo:**
* 1. Remetente está sem conexão
* * * Sistema envia a mensagem quando tem acesso a internet
* * * Sistema confirma recebimento quando tem acesso a internet
* * * Sistema confirma visualização quando tem acesso a internet
* 2. Destinatário está sem conexão
* * * Destinatário só recebe a mensagem quando tem acesso a internet
* 3. Mensagem não pode ser exibida
* * * Sistema informa ao usuário que a mensagem não pode ser exibida

# Casos de uso Informais
### Criação de conta - CDU001
* Usuário informa seu nome, e-mail e sua senha.
* Usuário confirma seu e-mail e sua senha.
* Sistema verifica se o e-mail existe no sistema. Caso exista, informa ao usuário que já há uma conta vinculada aquele e-mail. Caso não exista, prossegue para o próximo passo.
* Sistema cria a conta do usuário e o redireciona a página de Login.
### Logout - CDU003
* Usuário opta por encerrar sua sessão ativa no sistema.
* Sistema exibe uma mensagem de confirmação.
* Após a confirmação, o sistema encerra a sessão do usuário. Caso contrário, fecha-se a mensagem de confirmação.
* Após o logout bem-sucedido, o sistema pode redirecionar o usuário para a página inicial ou outra página apropriada.
### Grupo de usuários - CDU010
Caso o usuário deseje conversar com mais de uma pessoa simultaneamente, ele pode criar um grupo de usuários onde um ou mais usuários serão administradores do grupo e poderão adicionar ou remover outros usuários do grupo.

# Casos de uso Resumidos
### Remoção de conta - CDU005
* Usuário acessa a opção "Excluir conta".
* Sistema abre uma janela e pede para que o usuário informe seu e-mail e senha.
* Sistema exclui a conta do usuário.
### Visualização de mensagem - CDU007
* Mensagem é vista pelo usuário.
* Sistema marca mensagem como vista.
### Remoção de mensagem - CDU008
* Mensagem é selecionada.
* Sistema exibe a opção de excluir.
* A mensagem é excluída para remetente e destinatário.
### Busca por mensagem - CDU009
* A funcionalidade de busca é acessada.
* Digita-se palavras-chave ou frases para que sejam localizadas.
* O sistema realiza uma pesquisa nas mensagens armazenadas.
* O sistema exibe os resultados da busca, destacando as mensagens que correspondem aos critérios de busca.
* O usuário pode selecionar uma mensagem nos resultados da busca para visualizá-la na íntegra.