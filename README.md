using LINQ.Model;
using LINQ.Model.Enums;
using LINQ.OutputTypes;

namespace LINQ;

public class QueryHelper : IQueryHelper
{
    // 1. Знайдіть всі оплачені доставки (0.5)
    public IEnumerable<Delivery> Paid(IEnumerable<Delivery> elements) =>
        elements.Where(d => !string.IsNullOrEmpty(d.PaymentId));

    // 2. Знайдіть усі доставки, що зараз опрацьовуються системою (не скасовані і не виконані) (0.5)
    public IEnumerable<Delivery> NotFinished(IEnumerable<Delivery> elements) =>
        elements.Where(d => d.Status != DeliveryStatus.Cancelled && d.Status != DeliveryStatus.Done);

    // 3. Сформуйте DeliveriesShortInfo з усіх доставок певного клієнта (1)
    public IEnumerable<DeliveryShortInfo> DeliveryInfosByClient(IEnumerable<Delivery> elements, string clientId) =>
        elements
            .Where(d => d.ClientId == clientId)
            .Select(d => new DeliveryShortInfo
            {
                Id = d.Id,
                StartCity = d.Direction.Origin.City,
                EndCity = d.Direction.Destination.City,
                ClientId = d.ClientId,
                Type = d.Type,
                LoadingPeriod = d.LoadingPeriod,
                ArrivalPeriod = d.ArrivalPeriod,
                Status = d.Status,
                CargoType = d.CargoType
            });

    // 4. Поверніть перших 10 доставок певного типу, що починаються з певного міста (1)
    public IEnumerable<Delivery> DeliveriesByCityAndType(IEnumerable<Delivery> elements, string cityName, DeliveryType type) =>
        elements
            .Where(d => d.Direction.Origin.City == cityName && d.Type == type)
            .Take(10);

    // 5. Відсортуйте записи по їх статусу, якщо статуси однакові — за часом початку завантаження (за зростанням) (1)
    public IEnumerable<Delivery> OrderByStatusThenByStartLoading(IEnumerable<Delivery> elements) =>
        elements
            .OrderBy(d => d.Status)
            .ThenBy(d => d.LoadingPeriod.Start);

    // 6. Підрахуйте кількість унікальних типів вантажів (1)
    public int CountUniqCargoTypes(IEnumerable<Delivery> elements) =>
        elements
            .Select(d => d.CargoType)
            .Distinct()
            .Count();

    // 7. Згрупуйте доставки за їх статусом та підрахуйте кількість доставок в кожній групі (1.5)
    public Dictionary<DeliveryStatus, int> CountsByDeliveryStatus(IEnumerable<Delivery> elements) =>
        elements
            .GroupBy(d => d.Status)
            .ToDictionary(g => g.Key, g => g.Count());

    // 8. Згрупуйте доставки за парами «місто старту-місто фінішу» та порахуйте середній проміжок
    // між кінцем часу завантаження та початком часу прибуття (1.5)
    public IEnumerable<AverageGapsInfo> AverageTravelTimePerDirection(IEnumerable<Delivery> elements) =>
        elements
            .GroupBy(d => new { StartCity = d.Direction.Origin.City, EndCity = d.Direction.Destination.City })
            .Select(g => new AverageGapsInfo
            {
                StartCity = g.Key.StartCity,
                EndCity = g.Key.EndCity,
                AverageGap = g.Average(d => (d.ArrivalPeriod.Start.Value - d.LoadingPeriod.End.Value).TotalMinutes)
            });

    // 9. Пагінація з фільтрацією та сортуванням (2)
    public IEnumerable<TElement> Paging<TElement, TOrderingKey>(
        IEnumerable<TElement> elements,
        Func<TElement, TOrderingKey> ordering,
        Func<TElement, bool>? filter = null,
        int countOnPage = 100,
        int pageNumber = 1) =>
        elements
            .Where(filter ?? (_ => true))
            .OrderBy(ordering)
            .Skip((pageNumber - 1) * countOnPage)
            .Take(countOnPage);
}
