``` C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Properties
{
    class Speedometer
    {
        public string PartName => "Speedometer";
        //{
        //    get
        //    {
        //        Console.WriteLine("Running Get PartName");
        //        return "Speedometer";
        //    }
        //}
        /*        double currentSpeedKph;

                public double CurrentSpeedKph
                {
                    get
                    {
                        return currentSpeedKph;
                    }
                    set
                    {
                        currentSpeedKph = value;
                    }
                }*/

        public double CurrentSpeedKph { get; set; }
        public double CurrentSpeedMph
        {
            get
            {
                return CurrentSpeedKph /1.6;
            }
            set
            {
                CurrentSpeedKph = value *1.6;
            }
        }

        public void ShowCurrentSpeed()
        {
            Console.WriteLine($"Kph: {CurrentSpeedKph}");
            Console.WriteLine($"Mph: {CurrentSpeedMph}");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            var meter = new Speedometer();
            Console.WriteLine($"Part name: {meter.PartName}");
            meter.CurrentSpeedKph = 50;
            meter.ShowCurrentSpeed();
            meter.CurrentSpeedMph = 60;
            meter.ShowCurrentSpeed();
        }
    }
}
```