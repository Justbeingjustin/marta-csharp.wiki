```csharp
using Marta.Services;

namespace ConsoleApp1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var apiKey = "API_KEY";
            IBusRepository busRepository = new BusRepository(apiKey);
            var buses = busRepository.GetBusesAsync().Result;
            var route3Buses = busRepository.GetBusByRouteAsync(3);
        }
    }
}
```