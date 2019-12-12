### Consumer Example:

```c#
public abstract class Services
{
  private HttpClient Client { get; set; }
  public string Url { get; }

  public Services(HttpClient client, string url)
  {
         Client = client
	 Client.DefaultRequestHeaders.TryAddWithoutValidation("Content-Type", 
             "application/json; charset=utf-8");
	 Url = url;
  }
  public async Task<T> PostAsync<T>(TypeQL typeQL)
  {
	 StringContent content = new StringContent(typeQL, 
            Encoding.UTF8, 
            "application/json"
         );
	 HttpResponseMessage message = await Client.PostAsync(Url, content);
	 if (message.StatusCode == System.Net.HttpStatusCode.OK)
	 {
		string json = await message.Content.ReadAsStringAsync();
		T data = JsonSerializer.Deserialize<T>(json);
		return data;
	 }
	 return default;
  }
}
```

#

```C#
public class CarService : Services
{
  public CarService(HttpClient client)
	 : base(client)
  {
  }

  private async Task<Car> CreateOrUpdateAsync(Car car, string name)
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType(name, "data",
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active"),
			  new Field("time")
		   ),
		   new Arguments(
			  new Argument("input", car)
		   )
		)
	 );
	 var result = await PostAsync<CarRoot>(typeQL);
	 return result.Data.Data;
	 #region createoraddwithvariables
	 //try
	 //{
	 //   TypeQL typeQL = new TypeQL(
	 //      new Variables("getCars",
	 //         new Variable<object>("input", car, "car_input")
	 //      ),
	 //      new QueryType(name,
	 //         new Fields(
	 //            new Field("id"),
	 //            new Field("title"),
	 //            new Field("purchase"),
	 //            new Field("value"),
	 //            new Field("active"),
	 //            new Field("time")
	 //         ),
	 //         new Arguments(
	 //            new Argument(new Parameter("input"))
	 //         )
	 //      )
	 //   );
	 //   var result = await PostAsync<CarRoot>(typeQL);
	 //   return result.Data.Data;
	 //}
	 //catch (System.Exception ex)
	 //{
	 //   throw ex;
	 //}
	 #endregion
  }
  public async Task<Car> AddAsync(Car car)
  {
	 return await CreateOrUpdateAsync(car, "car_add");
  }

  public async Task<Car> EditAsync(Car car)
  {
	 return await CreateOrUpdateAsync(car, "car_edit");
  }

  public async Task<Car> FindAsync(int id)
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType("car_find","data",
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active"),
			  new Field("time")
		   ),
		   new Arguments(
			  new Argument("id", id)
		   )
		)
	 );
	 var result = await PostAsync<CarRoot>(typeQL);
	 return result.Data.Data;
  }
  public async Task<IList<Car>> ToListAsync()
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType("cars",
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active"),
			  new Field("time")
		   )
		)
	 );
	 var result = await PostAsync<CarListRoot>(typeQL);
	 return result.Data.Cars;
  }

  public async Task<DeletedTypeData> RemoveAsync(int id)
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType("car_remove", "data",
		   new Fields(
			  new Field("count"),
			  new Field("status"),
			  new Field("description")
		   ),
		   new Arguments(
			  new Argument("id", id)
		   )
		)
	 );
	 var result = await PostAsync<DeletedTypeData>(typeQL);
	 return result;
  }
}
```

### Models

```C#
public class ReturnType
{
  [JsonPropertyName("status")]
  public bool Status { get; set; }

  [JsonPropertyName("description")]
  public string Description { get; set; }

  [JsonPropertyName("count")]
  public int Count { get; set; }
}
public class DeletedTypeData
{
  [JsonPropertyName("data")]
  public DeletedType Data { get; set; }
}
public class DeletedType
{
  [JsonPropertyName("data")]
  public ReturnType Deleted { get; set; }
}

public class CarDataArray
{
  [JsonPropertyName("data")]
  public Car[] Data { get; set; }
}

public class CarData
{
  [JsonPropertyName("data")]
  public Car Data { get; set; }
}
public class Car
{
  [JsonPropertyName("id")]
  public int Id { get; set; }

  [JsonPropertyName("title")]
  public string Title { get; set; }
  
  [JsonPropertyName("purchase")]
  public DateTime Purchase { get; set; }
  
  [JsonPropertyName("value")]
  public decimal Value { get; set; }

  [JsonPropertyName("active")]
  public bool Active { get; set; }
}
```

### Controller

```c#
using Microsoft.AspNetCore.Mvc;
using System.Threading.Tasks;
using WebAppConsumer.Models;
using WebAppConsumer.Services;

namespace WebAppConsumer.Controllers
{
   public class CarController : Controller
   {
      public CarService CarService { get; }

      public CarController(CarService carService)
      {
         CarService = carService;
      }
      // GET: Car
      public async Task<ActionResult> Index()
      {
         return View(await CarService.ToListAsync());
      }

      // GET: Car/Details/5
      public async Task<ActionResult> Details(int id)
      {
         return View(await CarService.FindAsync(id));
      }

      // GET: Car/Create
      public ActionResult Create()
      {
         return View();
      }

      // POST: Car/Create
      [HttpPost]
      [ValidateAntiForgeryToken]
      public async Task<ActionResult> Create(Car car)
      {
         try
         {
            // TODO: Add insert logic here
            await CarService.AddAsync(car);
            return RedirectToAction(nameof(Index));
         }
         catch
         {
            return View();
         }
      }

      // GET: Car/Edit/5
      public async Task<ActionResult> Edit(int id)
      {
         return View(await CarService.FindAsync(id));
      }

      // POST: Car/Edit/5
      [HttpPost]
      [ValidateAntiForgeryToken]
      public async Task<ActionResult> Edit(int id, Car car)
      {
         try
         {
            // TODO: Add update logic here
            if (id == car.Id)
            {
               await CarService.EditAsync(car);
            }
            return RedirectToAction(nameof(Index));
         }
         catch
         {
            return View();
         }
      }

      // GET: Car/Delete/5
      public async Task<ActionResult> Delete(int id)
      {
         return View(await CarService.FindAsync(id));
      }

      // POST: Car/Delete/5
      [HttpPost]
      [ValidateAntiForgeryToken]
      public async Task<ActionResult> Delete(int id, Car car)
      {
         try
         {
            // TODO: Add delete logic here
            await CarService.RemoveAsync(id);
            return RedirectToAction(nameof(Index));
         }
         catch
         {
            return View();
         }
      }
   }
}
```
#

[Link Project Complete](https://github.com/fulviocanducci/WebGraphQLConsumer)
