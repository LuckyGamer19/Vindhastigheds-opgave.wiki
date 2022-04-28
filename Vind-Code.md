Welcome to the Vindhastigheds-code:

koden er 



namespace Vindhastighedskonverter
{
	internal class Program
	{
		static void Main(string[] args)
		{
			string menu1, menuu, menu2, valg1, valg2;
			double SpeedIn, SpeedInn, SpeedOut = 0;
			bool backtop = true; while (backtop)
			{
				ConsoleKeyInfo Cho;

				Console.WriteLine("Vindhastighedskonverter");
				Console.WriteLine("[A] Converter [Q] Quit");
				Cho = Console.ReadKey(true);
				if (Cho.Key == ConsoleKey.A)
                {
					
					Console.WriteLine("Hvilken enhed vil du konvertere fra? ");
					Console.WriteLine("1. m/s");
					Console.WriteLine("2. km/h");
					Console.WriteLine("3. mph");
					Console.WriteLine("4. knots");
					menu1 = Console.ReadLine();
					Console.Write("Hvad er hastigheden:");
					SpeedInn = Convert.ToDouble(Console.ReadLine());
					string Menu1 = ("1");


					Console.WriteLine("Hvilken enhed vil du konvertere til? ");
					Console.WriteLine("1. m/s");
					Console.WriteLine("2. km/h");
					Console.WriteLine("3. mph");
					Console.WriteLine("4. knots");
					menuu = Console.ReadLine();
					Console.Write("Hvad er hastigheden:");
					SpeedInn = Convert.ToDouble(Console.ReadLine());
					string Menu2 = ("2");



					if (menu1 == Menu1)
                    {
						double speed = 0;
						
                    }

				}

				if (Cho.Key == ConsoleKey.Q)
                {
					break;
                }

}
			//Console.Clear();
			//Console.WriteLine("Hvilken enhed vil du konvertere til? ");
			//Console.WriteLine("1. m/s");
			//Console.WriteLine("2. km/h");
			//Console.WriteLine("3. mph");
			//Console.WriteLine("4. knots");
			//menu2 = Console.ReadLine();



			/*
			Console.WriteLine(valg1);
			Console.WriteLine(valg2);
			Console.WriteLine($"Hastigheden er {SpeedOut}");
		*/


			backtop = false;
		}
		
	}
}