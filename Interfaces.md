# ICommand.cs
``` C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Interfaces
{
    interface ICommand
    {
        string Name { get; }
        void Execute();
    }

    public class HelloCommand : ICommand
    {
        public string Name => "hello";

        public void Execute()
        {
            Console.WriteLine("Hello world");
        }
    }

    public class CountCommand : ICommand
    {
        private int maxCount;

        public CountCommand(int maxCount)
        {
            this.maxCount = maxCount;
        }

        public string Name => "count" + maxCount;

        public void Execute()
        {
            for (int i = 0; i < maxCount; i++)
            {
                Console.WriteLine($"Number {i}");
            }
        }
    }
}
```
# Program.cs
``` C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Interfaces
{
    class Program
    {
        static void Main(string[] args)
        {
            var commands = new ICommand[] 
            {
                new HelloCommand(),
                new CountCommand(5),
                new CountCommand(10)
            };

            while (true)
            {
                Console.Write("> ");
                var commandName = Console.ReadLine();
                var command = FindCommand(commands, commandName);
                if (command == null)
                {
                    Console.WriteLine("Bad command");
                }
                else
                {
                    command.Execute();
                }
            }
        }

        private static ICommand FindCommand(ICommand[] commands, string commandName)
        {
            foreach (var command in commands)
            {
                if (command.Name == commandName)
                {
                    return command;
                }
            }
            return null;
        }
    }
}
```