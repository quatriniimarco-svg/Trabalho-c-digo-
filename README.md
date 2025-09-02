# Cadastro de Cliente Simples

class Cliente:
    def __init__(self, nome, idade, endereco):
        self.nome = nome
        self.idade = idade
        self.endereco = endereco

def cadastrar_cliente():
    nome = input("Digite o nome do cliente: ")
    idade = int(input("Digite a idade do cliente: "))
    endereco = input("Digite o endereço do cliente: ")
    cliente = Cliente(nome, idade, endereco)
    return cliente

def mostrar_cliente(cliente):
    print("\nDados do Cliente:")
    print(f"Nome: {cliente.nome}")
    print(f"Idade: {cliente.idade}")
    print(f"Endereço: {cliente.endereco}")

# Exemplo de uso
cliente = cadastrar_cliente()
mostrar_cliente(cliente)

# Trabalho-c-digo-
Codig-trabalho
