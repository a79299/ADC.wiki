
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
Foi criado um Menu principal para uma melhor organização e facilidade de acesso nas abas apresentadas no menu!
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
