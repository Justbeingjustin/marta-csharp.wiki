Start at one of these places:


## Nuget

 ```
    PM> Install-Package marta-csharp
```


## Useage
Obtain an API Key [here](https://www.itsmarta.com/developer-reg-rtt.aspx).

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