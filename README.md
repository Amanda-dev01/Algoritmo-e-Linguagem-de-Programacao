# Algoritmo-e-Linguagem-de-Programacao
Análise e Desenvolvimento de Sistemas - 1º Termo

# Dicionário para armazenar os dados dos funcionários
funcionarios = {}  # Armazena nome, cargo e tempo de serviço dos funcionários

def cadastrar_funcionario():  # Função para cadastrar um novo funcionário
    nome = input("Informe o Nome do funcionário: ")  # Solicita o nome do funcionário
    cargo = input("Informe o Cargo: ")  # Solicita o cargo do funcionário
    anos = int(input("Informe o Tempo de serviço (em anos): "))  # Solicita e converte o tempo de serviço para inteiro

    funcionarios[nome] = {"cargo": cargo, "anos": anos}  # Armazena os dados no dicionário

    print("Funcionário registrado com sucesso!")  # Confirmação do cadastro

def calcular_ferias():  # Função para calcular férias de um funcionário cadastrado
    if not funcionarios:  # Verifica se há funcionários cadastrados
        print("Nenhum funcionário cadastrado. Cadastre um funcionário primeiro!")  # Mensagem de erro caso não haja funcionários
        return  # Retorna ao menu principal

    nome = input("Informe o Nome do funcionário: ")  # Solicita o nome do funcionário

    if nome in funcionarios:  # Verifica se o nome está cadastrado
        cargo = funcionarios[nome]["cargo"]  # Obtém o cargo correspondente
        anos = funcionarios[nome]["anos"]  # Obtém o tempo de serviço correspondente

        dias_ferias = anos * 5  # Calcula os dias de férias (5 dias por ano de serviço)
        if dias_ferias > 30:  # Garante que o máximo de dias de férias seja 30
            dias_ferias = 30

        print(f"{nome}, {cargo}, tem direito a {dias_ferias} dias de férias.\n")  # Exibe o resultado do cálculo
    else:
        print("Funcionário não encontrado!")  # Mensagem de erro caso o funcionário não esteja cadastrado

def menu():  # Função principal para exibir o menu e interagir com o usuário
    while True:  # Loop infinito para manter o programa rodando até o usuário decidir sair
        print("Bem-vindo ao Sistema de Cálculo de Férias!")  # Mensagem de boas-vindas
        print("1. Cadastro de Funcionário")  # Opção para cadastrar funcionário
        print("2. Calcular Férias")  # Opção para calcular férias
        print("3. Sair")  # Opção para sair do programa
        opcao = input("Escolha uma opção (1-3): ")  # Solicita a escolha do usuário
        print("")  # Espaço extra para organização visual

        if opcao == "1":  # Se a opção for 1, chama a função de cadastro
            cadastrar_funcionario()
        elif opcao == "2":  # Se a opção for 2, chama a função de cálculo de férias
            calcular_ferias()
        elif opcao == "3":  # Se a opção for 3, encerra o programa
            print("Obrigado por usar o Sistema de Cálculo de Férias. Até mais!")  # Mensagem de despedida
            break  # Sai do loop encerrando o programa
        else:
            print("Opção inválida! Tente novamente.")  # Mensagem de erro para opção inválida

# Executa o menu principal
menu()  # Chama a função menu para iniciar o programa
