## Nuget

 ```
    PM> Install-Package marta-csharp
```
## API Key
Obtain an API Key [here](https://www.itsmarta.com/developer-reg-rtt.aspx).

## Useage
```csharp
using Marta.Services;

namespace ConsoleApp1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var apiKey = "API_KEY"
            ITrainRepository trainRepository = new TrainRepository(apiKey);
            var trains = trainRepository.GetTrainsAsync().Result;
        }
    }
}
```