Home2

using Marta.Services;

namespace ConsoleApp1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var apiKey = "API_KEY";
            ITrainRepository trainRepository = new TrainRepository(apiKey);
            IBusRepository busRepository = new BusRepository(apiKey);

            var trains = trainRepository.GetTrainsAsync().Result;

            var buses = busRepository.GetBusesAsync().Result;

            var route3Buses = busRepository.GetBusByRouteAsync(3);
        }
    }
}