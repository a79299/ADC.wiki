
# _**Base de dados**_

### Tabelas

#### Tabela: `clientes`
- **Campos:**
  - `nif` (INTEGER, PRIMARY KEY)
  - `nome` (TEXT)
  - `apelido` (TEXT)
  - `telefone` (TEXT)
  - `data_nascimento` (DATE)
  - `email` (TEXT)
  - `password` (TEXT)

#### Tabela: `veiculos`
- **Campos:**
  - `id_veiculo` (INTEGER, PRIMARY KEY)
  - `marca` (TEXT)
  - `modelo` (TEXT)
  - `cor` (TEXT)
  - `ano` (DATE)
  - `matricula` (TEXT)
  - `nif` (INTEGER, FOREIGN KEY REFERENCES clientes(nif))

#### Tabela: `faturas`
- **Campos:**
  - `numero_fatura` (INTEGER, PRIMARY KEY)
  - `nif_cliente` (INTEGER, FOREIGN KEY REFERENCES clientes(nif))
  - `nome_cliente` (TEXT)
  - `apelido_cliente` (TEXT)
  - `telefone_cliente` (TEXT)
  - `matricula` (TEXT)
  - `marca` (TEXT)
  - `modelo` (TEXT)
  - `descricao_servico` (TEXT)
  - `valor` (DECIMAL)
  - **Chaves Estrangeiras:**
    - `nif_cliente` referencia `clientes(nif)`
    - `(matricula, marca, modelo)` referencia `veiculos(matricula, marca, modelo)`

### Criação da Base de Dados
A base de dados é criada executando o seguinte código:

```python
import sqlite3

conexao = sqlite3.connect('./database.db')
cursor = conexao.cursor()

cursor.execute('''CREATE TABLE IF NOT EXISTS clientes (
                    nif INTEGER PRIMARY KEY,
                    nome TEXT,
                    apelido TEXT,
                    telefone TEXT,
                    data_nascimento DATE,
                    email TEXT,
                    password TEXT
                )''')

cursor.execute('''CREATE TABLE IF NOT EXISTS veiculos (
                    id_veiculo INTEGER PRIMARY KEY,
                    marca TEXT,
                    modelo TEXT,
                    cor TEXT,
                    ano DATE,
                    matricula TEXT,
                    nif INTEGER,
                    FOREIGN KEY (nif) REFERENCES clientes(nif)
                )''')

cursor.execute('''CREATE TABLE IF NOT EXISTS faturas (
                    numero_fatura INTEGER PRIMARY KEY,
                    nif_cliente INTEGER,
                    nome_cliente TEXT,
                    apelido_cliente TEXT,
                    telefone_cliente TEXT,
                    matricula TEXT,
                    marca TEXT,
                    modelo TEXT,
                    descricao_servico TEXT,
                    valor DECIMAL,
                    FOREIGN KEY (nif_cliente) REFERENCES clientes(nif),
                    FOREIGN KEY (matricula, marca, modelo) REFERENCES veiculos(matricula, marca, modelo)
                )''')

conexao.commit()
conexao.close()

print("Base de dados criada com sucesso!")
```

# _**Menu Principal**_
Foi criado um `Menu principal` para uma melhor organização e facilidade de acesso nas abas apresentadas no menu!
```
import sqlite3
from Clientes import *
from Faturas import menu_faturas

# Connect to the database
conn = sqlite3.connect('database.db')
cursor = conn.cursor()

def clientes_exists(cursor, email, password):
    """
    Verifica se o utilizador existe na base de dados.

    :param cursor: Cursor para executar consultas na base de dados.
    :type cursor: sqlite3.Cursor

    :param email: Email do utilizador.
    :type email: str

    :param password: Senha do utilizador.
    :type password: str

    :return: True se o utilizador existe, False caso contrário.
    :rtype: bool
    """
    cursor.execute("SELECT * FROM clientes WHERE email = ? AND password = ?", (email, password))
    return cursor.fetchone() is not None

print('###############################')
print('BEM VINDO À OFICINA AUTOMÓVEL!')
print('###############################')
print("\n")

registro = input('Você já tem uma conta? (S/N) ')

if registro.lower() == 's':
    utilizador = input('Digite seu nome de Utilizador: ')
    password = input('Digite sua senha: ')

    # Check if the user exists
    if clientes_exists(cursor, utilizador, password):
        print('\n' * 2)
        print('Login realizado com sucesso!')
        print('Bem-vindo, {}! É bom vê-lo!'.format(utilizador.title()))
    else:
        print('Email ou senha inválidos. Encerrando o programa...')
        conn.close()
        exit()
else:
    adicionar_cliente()

while True:
    print("\n")
    print("##################################")
    print("#          MENU PRINCIPAL         #")
    print("##################################")
    print("\n")
    print("Escolha uma opção:")
    print("1 - Clientes")
    print("2 - Veiculos")
    print("3 - Faturas")
    print("0 - SAIR")
    opcao = input('Digite sua opção: ')

    if opcao == '0':
        print('Até breve!')
        print('Fechando o programa...')
        break
    elif opcao == '1':
        Menu_Clientes()
    elif opcao == '2':
        print('Opção de veículos escolhida')
    elif opcao == '3':
        menu_faturas() 
    elif opcao == '4':
        print('')
    else:
        print('Opção inválida. Tente novamente.')

conn.close()
```

# _**Cliente**_

### Parte 1: Menu de Clientes (Menu_Clientes)
Esta parte do código representa o menu Secundário do programa, que permite ao utilizador interagir com as operações relacionadas aos clientes, como adicionar, visualizar, editar e eliminar. O loop while mantém o programa em execução até que o utilizador escolha a opção "0" para sair.
```
def Menu_Clientes():
    """
    Exibe um menu interativo para gerir os clientes.
    """
    while True:
        print("\n===================================")
        print("=          MENU PRINCIPAL         =")
        print("===================================\n")
        print("Escolha uma opção:")
        print("1 - Adicionar Cliente")
        print("2 - Visualizar Cliente")
        print("3 - Editar Cliente")
        print("4 - Eliminar Cliente")
        print("0 - SAIR")
        opcao = input('Digite sua opção: ')

        if opcao == '0':
            print('Até breve!')
            print('Fechando o programa...')
            break
        elif opcao == '1':
            adicionar_cliente()
        elif opcao == '2':
            nif_cliente = input("Digite o NIF do cliente que deseja visualizar: ")
            visualizar_cliente(nif_cliente)
        elif opcao == '3':
            nif_cliente = input("Digite o NIF do cliente que deseja atualizar: ")
            atualizar_cliente(nif_cliente)
        elif opcao == '4':
            nif_cliente = input("Digite o NIF do cliente que deseja eliminar: ")
            eliminar_cliente(nif_cliente)
        else:
            print("Opção inválida. Tente novamente.")
```

### Parte 2: Operações de Clientes (adicionar_cliente, visualizar_cliente, atualizar_cliente, eliminar_cliente)
Essas funções realizam operações específicas relacionadas aos clientes e interagem com a Base de dados SQLite. Aqui está uma breve descrição de cada função:

- `adicionar_cliente`: Solicita informações do utilizador para adicionar um novo cliente ao banco de dados.

```
def adicionar_cliente():
    """
    Solicita informações do utilizador para adicionar um novo cliente a Base de dados.
    
    :raises sqlite3.Error: Se ocorrer um erro durante a execução da consulta SQL.
    """
    nome = input("Digite o seu nome: ")
    apelido = input("Digite o seu apelido: ")
    telefone = input("Digite o seu telefone: ")
    data_nascimento = input("Digite a sua data de nascimento: ")
    nif = input("Digite o seu nif: ")
    email = input("Digite o seu e-mail: ")
    password = input("Digite o sua password: ")

    try:
        conexao = conectar_banco_dados()
        cursor = conexao.cursor()

        consulta = "INSERT INTO clientes (nome, apelido, telefone, data_nascimento, nif, email, password) VALUES (?, ?, ?, ?, ?, ?, ?)"
        valores = (nome, apelido, telefone, data_nascimento, nif, email, password)
        cursor.execute(consulta, valores)
        conexao.commit()

        print(f"Cliente {nome} ({apelido}) adicionado com sucesso!")

    except sqlite3.Error as erro:
        print(f"Erro ao adicionar o cliente: {erro}")

    finally:
        fechar_conexao(conexao, cursor)
```

- `visualizar_cliente`: Obtém informações de um cliente com base no NIF (Número de Identificação Fiscal) fornecido e exibe essas informações.

```
def obter_cliente(nif):
    """
    
    Obtém as informações de um cliente com base no NIF

    :param nif: NIF do cliente

    :type nif: str

    :return: As informações do cliente

    :rtype: tuple or None

    :raises sqlite3.Error: Se ocorrer um erro durante a execução da consulta SQL
    """
    try:
        conexao = conectar_banco_dados()
        cursor = conexao.cursor()

        consulta = "SELECT * FROM clientes WHERE nif = ?"
        cursor.execute(consulta, (nif,))
        cliente = cursor.fetchone()

        return cliente

    except sqlite3.Error as erro:
        print(f"Erro ao obter cliente: {erro}")

    finally:
        fechar_conexao(conexao, cursor)

def visualizar_cliente(nif):
    """
    Visualiza as informações de um cliente com base no NIF

    :param nif: NIF do cliente

    :type nif: str
    """
    cliente = obter_cliente(nif)

    if not cliente:
        print(f"Nenhum cliente encontrado com NIF {nif}.")
    else:
        print("\nInformações do Cliente:")
        print("\n")
        print(f"Nome: {cliente[1]}")
        print(f"Apelido: {cliente[2]}")
        print(f"Telefone: {cliente[3]}")
        print(f"Data de Nascimento: {cliente[4]}")
        print(f"NIF: {cliente[0]}")
        print(f"E-mail: {cliente[5]}")
        print(f"Password: {cliente[6]}")
```

- `atualizar_cliente`: Permite ao utilizador atualizar as informações de um cliente específico com base no NIF fornecido.

```
def atualizar_cliente(nif):
    """
    Atualiza as informações de um cliente com base no NIF

    :param nif: NIF do cliente

    :type nif: str

    :raises sqlite3.Error: Se ocorrer um erro durante a execução da consulta SQL
    """
    cliente = obter_cliente(nif)

    if not cliente:
        print(f"Nenhum cliente encontrado com NIF {nif}.")
        return

    try:
        print("\nInformações do Cliente antes da atualização:")
        print("\n")
        print(f"Nome: {cliente[1]}")
        print(f"Apelido: {cliente[2]}")
        print(f"Telefone: {cliente[3]}")
        print(f"Data de Nascimento: {cliente[4]}")
        print(f"NIF: {cliente[0]}")
        print(f"E-mail: {cliente[5]}")
        print(f"Password: {cliente[6]}")

        novo_nome = input("Digite o novo nome: ")
        novo_apelido = input("Digite o novo apelido: ")
        novo_telefone = input("Digite o novo telefone: ")
        novo_data_nascimento = input("Digite a nova data de nascimento: ")
        novo_email = input("Digite o novo e-mail: ")
        novo_password = input("Digite o novo e-mail: ")

        with conectar_banco_dados() as conexao:
            cursor = conexao.cursor()
            consulta = "UPDATE clientes SET nome=?, apelido=?, telefone=?, data_nascimento=?, email=?, password=? WHERE nif=?"
            valores = (novo_nome, novo_apelido, novo_telefone, novo_data_nascimento, novo_email, novo_password, nif)
            cursor.execute(consulta, valores)
            conexao.commit()

        print(f"Informações do cliente com NIF {nif} atualizadas com sucesso.")

    except sqlite3.Error as erro:
        print(f"Erro ao atualizar cliente: {erro}")

    finally:
        fechar_conexao(conexao, cursor)
```

- `eliminar_cliente`: Permite ao utilizador excluir um cliente com base no NIF fornecido, solicitando confirmação antes da exclusão.

```
def eliminar_cliente(nif):
    """
    Exclui um cliente com base no NIF

    :param nif: NIF do cliente a ser excluído

    :type nif: str

    :raises sqlite3.Error: Se ocorrer um erro durante a execução da consulta SQL
    """
    cliente = obter_cliente(nif)

    if not cliente:
        print(f"Nenhum cliente encontrado com NIF {nif}.")
        return

    try:
        visualizar_cliente(nif)

        confirmacao = input(f"Tem certeza que deseja excluir o cliente com NIF {nif}? (s/n): ")
        if confirmacao.lower() == 's':
            with conectar_banco_dados() as conexao:
                cursor = conexao.cursor()
                consulta = "DELETE FROM clientes WHERE nif = ?"
                cursor.execute(consulta, (nif,))
                conexao.commit()

            print(f"Cliente com NIF {nif} excluído com sucesso.")
        else:
            print("Exclusão cancelada.")

    except sqlite3.Error as erro:
        print(f"Erro ao excluir cliente: {erro}")

    finally:
        fechar_conexao(conexao, cursor)
```

### Parte 3: Conexão com a Base de Dados (conectar_banco_dados, fechar_conexao)
Essas funções são responsáveis por conectar e fechar a conexão com a Base de dados SQLite. Elas são chamadas dentro das funções relacionadas às operações de clientes para garantir que a conexão seja adequadamente gerida.
```
def conectar_banco_dados():
    """
    Conexão a base de dados

    :return: Retorna uma conexão com a Base de dados SQLite.

    :rtype: sqlite3.Connection
    """
    return sqlite3.connect('database.db')

def fechar_conexao(conexao, cursor=None):
    """
    Fecha conexão base de dados

    :param conexao: Conexão com a Base de dados.

    :type conexao: sqlite3.Connection

    :param cursor: Cursor para executar consultas na Base de dados, defaults to None.

    :type cursor: sqlite3.Cursor, optional
    """
    if cursor:
        cursor.close()
    if conexao:
        conexao.close()
```
### Parte 4: Visualizar Cliente sem Modificação (visualizar_cliente)
Essa parte parece ser uma duplicata da função visualizar_cliente com algumas modificações na forma como é chamada. No entanto, a função em si realiza a mesma tarefa de obter e exibir informações sobre um cliente com base no NIF fornecido.

```
def visualizar_cliente_menu():
    """
    Solicita o NIF do cliente e exibe suas informações

    :raises sqlite3.Error: Se ocorrer um erro durante a execução da consulta SQL
    """
    try:
        nif_cliente = input("Digite o seu NIF: ")
        conexao = conectar_banco_dados()
        cursor = conexao.cursor()

        consulta = "SELECT * FROM clientes WHERE nif = ?"
        cursor.execute(consulta, (nif_cliente,))
        cliente = cursor.fetchone()

        if not cliente:
            print(f"Nenhum cliente encontrado com NIF {nif_cliente}.")
        else:
            print("\nInformações do Cliente:")
            print(f"Nome: {cliente[1]}")
            print(f"Apelido: {cliente[2]}")
            print(f"Telefone: {cliente[3]}")
            print(f"Data de Nascimento: {cliente[4]}")
            print(f"NIF: {cliente[0]}")
            print(f"E-mail: {cliente[5]}")
            print(f"Password: {cliente[6]}")

    except sqlite3.Error as erro:
        print(f"Erro ao visualizar cliente: {erro}")

    finally:
        fechar_conexao(conexao, cursor)
```

# _**Veiculos**_
## Parte 1: Menu de veículos (menu_veiculos)

Esta parte do código representa o menu secundário do programa, permitindo ao utilizador interagir com operações relacionadas os eiculos, como criar, visualizar, editar e eliminar. O loop while mantém o programa em execução até que o utilizador escolha a opção "5" para sair.

## Parte 2: Operações de veículos (criar_fatura, visualizar_faturas, editar_fatura, eliminar_fatura)

Essas funções realizam operações específicas relacionadas a faturas e interagem com a base de dados SQLite. Aqui está uma breve descrição de cada função:

### criar_fatura:

Cria uma nova fatura para um cliente e veículo específicos.

- `nif_cliente`: NIF do cliente
- `matricula`: Matrícula do veículo
- `descricao_servico`: Descrição do serviço
- `valor`: Valor da fatura

### visualizar_faturas:

Visualiza todas as faturas registradas no banco de dados.

### editar_fatura:

Edita uma fatura existente com base no número da fatura fornecida.

- `numero_fatura`: Número da fatura a ser editada

### eliminar_fatura:

Remove uma fatura com base no número da fatura fornecida.

- `numero_fatura`: Número da fatura a ser removida

## Parte 3: Conexão com a Base de Dados (conectar_banco_dados, fechar_conexao)

Essas funções são responsáveis por conectar e fechar a conexão com a base de dados SQLite. Elas são chamadas dentro das funções relacionadas às operações de faturas para garantir que a conexão seja adequadamente gerida.

## Parte 4: Visualizar Fatura sem Modificação (visualizar_faturas)

Esta parte parece ser uma duplicata da função `visualizar_faturas` com algumas modificações na forma como é chamada. No entanto, a função em si realiza a mesma tarefa de obter e exibir informações sobre uma fatura com base no número da fatura fornecido.

## Parte 5: Menu Interativo (menu_faturas)

Exibe um menu interativo para interagir com as faturas. O utilizador pode escolher entre criar, visualizar, editar, eliminar faturas ou voltar ao menu principal.

# _**Faturas**_

## Parte 1: Menu de Faturas (Menu_Faturas)

Esta parte do código representa o menu secundário do programa, permitindo ao utilizador interagir com operações relacionadas a faturas, como criar, visualizar, editar e eliminar. O loop while mantém o programa em execução até que o utilizador escolha a opção "0" para sair.

## Parte 2: Operações de Faturas (criar_fatura, visualizar_faturas, editar_fatura, eliminar_fatura)

Essas funções realizam operações específicas relacionadas a faturas e interagem com a base de dados SQLite. Aqui está uma breve descrição de cada função:

### criar_fatura:

Cria uma nova fatura para um cliente e veículo específicos.

- `nif_cliente`: NIF do cliente
- `matricula`: Matrícula do veículo
- `descricao_servico`: Descrição do serviço
- `valor`: Valor da fatura

### visualizar_faturas:

Visualiza todas as faturas registradas no banco de dados.

### editar_fatura:

Edita uma fatura existente com base no número da fatura fornecida.

- `numero_fatura`: Número da fatura a ser editada

### eliminar_fatura:

Remove uma fatura com base no número da fatura fornecida.

- `numero_fatura`: Número da fatura a ser removida

## Parte 3: Conexão com a Base de Dados (conectar_banco_dados, fechar_conexao)

Essas funções são responsáveis por conectar e fechar a conexão com a base de dados SQLite. Elas são chamadas dentro das funções relacionadas às operações de faturas para garantir que a conexão seja adequadamente gerida.

## Parte 4: Visualizar Fatura sem Modificação (visualizar_faturas)

Esta parte parece ser uma duplicata da função `visualizar_faturas` com algumas modificações na forma como é chamada. No entanto, a função em si realiza a mesma tarefa de obter e exibir informações sobre uma fatura com base no número da fatura fornecido.

## Parte 5: Menu Interativo (menu_faturas)

Exibe um menu interativo para interagir com as faturas. O utilizador pode escolher entre criar, visualizar, editar, eliminar faturas ou voltar ao menu principal.
