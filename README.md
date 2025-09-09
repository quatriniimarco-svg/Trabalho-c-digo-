import java.util.ArrayList;
import java.util.Scanner;

class Cliente {
    private String nomeCompleto;
    private String endereco;
    private String telefone;
    private String profissao;
    private String rg;
    private String cpf;

    // Construtor
    public Cliente(String nomeCompleto, String endereco, String telefone,
                   String profissao, String rg, String cpf) {
        this.nomeCompleto = nomeCompleto;
        this.endereco = endereco;
        this.telefone = telefone;
        this.profissao = profissao;
        this.rg = rg;
        this.cpf = cpf;
    }

    // Exibir dados do cliente
    public void exibirDados() {
        System.out.println("---- Dados do Cliente ----");
        System.out.println("Nome Completo: " + nomeCompleto);
        System.out.println("Endereço: " + endereco);
        System.out.println("Telefone: " + telefone);
        System.out.println("Profissão: " + profissao);
        System.out.println("RG: " + rg);
        System.out.println("CPF: " + cpf);
        System.out.println("--------------------------");
    }
}

public class CadastroClientes {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<Cliente> listaClientes = new ArrayList<>();
        int opcao;

        do {
            System.out.println("\n==== Sistema de Cadastro de Clientes ====");
            System.out.println("1 - Cadastrar novo cliente");
            System.out.println("2 - Listar clientes cadastrados");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opção: ");
            opcao = sc.nextInt();
            sc.nextLine(); // limpar buffer

            switch (opcao) {
                case 1:
                    System.out.print("Nome completo: ");
                    String nome = sc.nextLine();

                    System.out.print("Endereço: ");
                    String endereco = sc.nextLine();

                    System.out.print("Telefone: ");
                    String telefone = sc.nextLine();

                    System.out.print("Profissão: ");
                    String profissao = sc.nextLine();

                    System.out.print("RG: ");
                    String rg = sc.nextLine();

                    System.out.print("CPF: ");
                    String cpf = sc.nextLine();

                    Cliente cliente = new Cliente(nome, endereco, telefone, profissao, rg, cpf);
                    listaClientes.add(cliente);

                    System.out.println("Cliente cadastrado com sucesso!");
                    break;

                case 2:
                    if (listaClientes.isEmpty()) {
                        System.out.println("Nenhum cliente cadastrado ainda.");
                    } else {
                        for (Cliente c : listaClientes) {
                            c.exibirDados();
                        }
                    }
                    break;

                case 0:
                    System.out.println("Encerrando o sistema...");
                    break;

                default:
                    System.out.println("Opção inválida. Tente novamente.");
            }
        } while (opcao != 0);

        sc.close();
    }
}