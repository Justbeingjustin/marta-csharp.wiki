

```csharp
using Marta.Services;

namespace ConsoleApp1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var apiKey = "API_KEY";
            ITrainRepository trainRepository = new TrainRepository(apiKey);
            var trains = trainRepository.GetTrainsAsync().Result;
        }
    }
}
```


