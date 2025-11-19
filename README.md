import matplotlib.pyplot as plt

estoque = []
id_produto = 1

# =============================================
# CADASTRAR PRODUTO
# =============================================
def cadastrar_produto():
    global id_produto
    try:
        nome = input("Digite o nome do produto: ")
        categoria = input("Digite a categoria do produto: ")
        preco = float(input("Digite o preço do produto (R$): "))
        quantidade = int(input("Digite a quantidade inicial: "))

        produto = {
            "id": id_produto,
            "nome": nome,
            "categoria": categoria,
            "preco": preco,
            "quantidade": quantidade
        }

        estoque.append(produto)
        print(f"\nProduto '{nome}' cadastrado com sucesso! ID: {id_produto}\n")
        id_produto += 1

    except ValueError:
        print("\nErro: Digite valores numéricos válidos para preço e quantidade.\n")

# =============================================
# EXCLUIR PRODUTO
# =============================================
def excluir_produto():
    if not estoque:
        print("\nNenhum produto cadastrado.\n")
        return

    try:
        id_excluir = int(input("Digite o ID do produto a excluir: "))
        for produto in estoque:
            if produto["id"] == id_excluir:
                estoque.remove(produto)
                print(f"\nProduto '{produto['nome']}' excluído com sucesso!\n")
                return
        print("\nProduto não encontrado.\n")

    except ValueError:
        print("\nID inválido. Digite apenas números.\n")

# =============================================
# RELATÓRIO SIMPLES
# =============================================
def relatorio():
    if not estoque:
        print("\nNenhum produto cadastrado.\n")
        return

    print("\nRELATÓRIO DE PRODUTOS")
    print("-" * 60)
    for produto in estoque:
        alerta = "ESTOQUE BAIXO" if produto["quantidade"] < 5 else ""
        print(
            f"ID: {produto['id']} | "
            f"Nome: {produto['nome']} | "
            f"Categoria: {produto['categoria']} | "
            f"Preço: R${produto['preco']:.2f} | "
            f"Quantidade: {produto['quantidade']} {alerta}"
        )
    print("-" * 60 + "\n")

# =============================================
# GRÁFICO DE LINHA SIMPLES — EVOLUÇÃO DO TOTAL DO ESTOQUE
# =============================================
def grafico_total_estoque():
    if not estoque:
        print("\nCadastre produtos antes de gerar gráficos.\n")
        return

    valores = []
    ids = []

    for produto in estoque:
        total_item = produto["preco"] * produto["quantidade"]
        valores.append(total_item)
        ids.append(produto["id"])

    plt.plot(ids, valores, marker="o")
    plt.title("Evolução do Valor Total por Produto")
    plt.xlabel("ID do Produto")
    plt.ylabel("Valor Total (R$)")
    plt.grid(True)
    plt.show()

# =============================================
# MENU PRINCIPAL
# =============================================
def menu():
    while True:
        print("=== MINI ERP - ESTOQUE SIMPLES + GRÁFICOS ===")
        print("1 - Cadastrar produto")
        print("2 - Excluir produto")
        print("3 - Mostrar relatório")
        print("4 - Mostrar gráfico do estoque")
        print("5 - Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            cadastrar_produto()
        elif opcao == "2":
            excluir_produto()
        elif opcao == "3":
            relatorio()
        elif opcao == "4":
            grafico_total_estoque()
        elif opcao == "5":
            print("\nSaindo do sistema...")
            break
        else:
            print("\nOpção inválida, tente novamente.\n")

menu()
