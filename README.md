using System;

class Program
{
    static void Main(string[] args)
    {
        int opcao = 1;

        while (opcao != 0)
        {
            Console.WriteLine("Calculadora\n");
            Console.WriteLine("1 - Adição");
            Console.WriteLine("2 - Subtração");
            Console.WriteLine("3 - Multiplicação");
            Console.WriteLine("4 - Divisão");
            Console.WriteLine("0 - Sair\n");
            Console.Write("Opção: ");
            opcao = int.Parse(Console.ReadLine());

            if (opcao >= 1 && opcao <= 4)
            {
                Console.Write("Digite o primeiro número: ");
                double num1 = double.Parse(Console.ReadLine());
                Console.Write("Digite o segundo número: ");
                double num2 = double.Parse(Console.ReadLine());

                if (opcao == 1) Adicao(num1, num2);
                else if (opcao == 2) Subtracao(num1, num2);
                else if (opcao == 3) Multiplicacao(num1, num2);
                else if (opcao == 4) Divisao(num1, num2);
            }
            else if (opcao == 0)
            {
                Console.WriteLine("Saindo...");
            }
            else
            {
                Console.WriteLine("Opção inválida!");
            }

            Console.WriteLine();
        }
    }

    static void Adicao(double a, double b)
    {
        Console.WriteLine("O resultado é: " + (a + b));
    }

    static void Subtracao(double a, double b)
    {
        Console.WriteLine("O resultado é: " + (a - b));
    }

    static void Multiplicacao(double a, double b)
    {
        Console.WriteLine("O resultado é: " + (a * b));
    }

    static void Divisao(double a, double b)
    {
        if (b == 0)
            Console.WriteLine("Erro: não pode dividir por zero!");
        else
            Console.WriteLine("O resultado é: " + (a / b));
    }
}
