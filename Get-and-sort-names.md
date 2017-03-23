``` C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            while (true)
            {
                GetAndSortNames();
                Console.Write("Run again?");
                var answer = Console.ReadLine();
                if (answer != "y")
                {
                    break;
                }
            }
        }

        private static void GetAndSortNames()
        {
            Console.Write("Enter list of names separated by comma: ");
            var names = Console.ReadLine();
            var nameArray = names.Split(',');
            Array.Sort(nameArray);
            foreach (var name in nameArray)
            {
                // var text = string.Format("Name: {1} {0} {0}", name, 7);
                Console.WriteLine($"Name: {name}");
            }
        }
    }
}
```