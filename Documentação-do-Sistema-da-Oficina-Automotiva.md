

# _**Menu Principal**_

# _**Cliente**_

### Parte 1: Menu de Clientes (Menu_Clientes)
Esta parte do código representa o menu Secundário do programa, que permite ao utilizador interagir com as operações relacionadas aos clientes, como adicionar, visualizar, editar e eliminar. O loop while mantém o programa em execução até que o utilizador escolha a opção "0" para sair.

### Parte 2: Operações de Clientes (adicionar_cliente, visualizar_cliente, atualizar_cliente, eliminar_cliente)
Essas funções realizam operações específicas relacionadas aos clientes e interagem com a Base de dados SQLite. Aqui está uma breve descrição de cada função:

adicionar_cliente: Solicita informações do utilizador para adicionar um novo cliente ao banco de dados.

visualizar_cliente: Obtém informações de um cliente com base no NIF (Número de Identificação Fiscal) fornecido e exibe essas informações.

atualizar_cliente: Permite ao utilizador atualizar as informações de um cliente específico com base no NIF fornecido.

eliminar_cliente: Permite ao utilizador excluir um cliente com base no NIF fornecido, solicitando confirmação antes da exclusão.

### Parte 3: Conexão com a Base de Dados (conectar_banco_dados, fechar_conexao)
Essas funções são responsáveis por conectar e fechar a conexão com a Base de dados SQLite. Elas são chamadas dentro das funções relacionadas às operações de clientes para garantir que a conexão seja adequadamente gerida.

### Parte 4: Visualizar Cliente sem Modificação (visualizar_cliente)
Essa parte parece ser uma duplicata da função visualizar_cliente com algumas modificações na forma como é chamada. No entanto, a função em si realiza a mesma tarefa de obter e exibir informações sobre um cliente com base no NIF fornecido.

# _**Veiculos**_

# _**Faturas**_