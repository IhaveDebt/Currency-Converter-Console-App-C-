using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Console.WriteLine("=== Currency Converter ===");

        // Simple fixed exchange rates (example, not live data)
        var rates = new Dictionary<string, double>(StringComparer.OrdinalIgnoreCase)
        {
            { "USD", 1.0 },      // base
            { "EUR", 0.92 },
            { "GBP", 0.78 },
            { "JPY", 150.0 },
            { "CAD", 1.36 }
        };

        Console.Write("Enter amount: ");
        if (!double.TryParse(Console.ReadLine(), out double amount) || amount <= 0)
        {
            Console.WriteLine("Invalid amount.");
            return;
        }

        Console.Write("From currency (e.g. USD): ");
        string? from = Console.ReadLine()?.ToUpper();

        Console.Write("To currency (e.g. EUR): ");
        string? to = Console.ReadLine()?.ToUpper();

        if (from is null || to is null || !rates.ContainsKey(from) || !rates.ContainsKey(to))
        {
            Console.WriteLine("Invalid currency code.");
            return;
        }

        // Convert
        double usd = amount / rates[from];
        double converted = usd * rates[to];

        Console.WriteLine($"\n{amount} {from} = {converted:F2} {to}");
    }
}
