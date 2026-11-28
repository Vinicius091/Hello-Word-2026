using System;

class Program
{
    static void Main()
    {
        int opcao = -1;

        while (opcao != 0)
        {
            Console.WriteLine("\nCalculadora\n");
            Console.WriteLine("1 - Adição");
            Console.WriteLine("2 - Subtração");
            Console.WriteLine("3 - Multiplicação");
            Console.WriteLine("4 - Divisão");
            Console.WriteLine("0 - Sair\n");
            Console.Write("Opção: ");
            opcao = int.Parse(Console.ReadLine());

            if (opcao >= 1 && opcao <= 4)
            {
                Console.Write("Primeiro número: ");
                double n1 = double.Parse(Console.ReadLine());

                Console.Write("Segundo número: ");
                double n2 = double.Parse(Console.ReadLine());

                if (opcao == 1) Adicao(n1, n2);
                if (opcao == 2) Subtracao(n1, n2);
                if (opcao == 3) Multiplicacao(n1, n2);
                if (opcao == 4) Divisao(n1, n2);
            }
        }
    }

    static void Adicao(double a, double b)
    {
        Console.WriteLine("Resultado: " + (a + b));
    }

    static void Subtracao(double a, double b)
    {
        Console.WriteLine("Resultado: " + (a - b));
    }

    static void Multiplicacao(double a, double b)
    {
        Console.WriteLine("Resultado: " + (a * b));
    }

    static void Divisao(double a, double b)
    {
        if (b == 0)
            Console.WriteLine("Não é possível dividir por zero.");
        else
            Console.WriteLine("Resultado: " + (a / b));
    }
}
