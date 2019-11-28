### GraphiQL

```
{
  data:states {
    id
    uf
  }
}
```

### Canducci GraphQLQuery Code: 

```c#
TypeQL typeQL = new TypeQL(
	new QueryType("states",
	   "data",
	   new Fields(
		  new Field("id"),
		  new Field("uf")
	   )
	)
);
var json = typeQL.ToStringJson();
```

### Canducci GraphQLQuery Result:

```json
{"query":"{data:states{id,uf}}"}
```

### Consumer Example:

```c#
public abstract class Services
{
  private HttpClient Client { get; set; }
  public string Url { get; }

  public Services(string url)
  {
	 Client = new HttpClient();
	 Client.DefaultRequestHeaders.TryAddWithoutValidation("Content-Type", "application/json; charset=utf-8");
	 Url = url;
  }
  public async Task<T> PostAsync<T>(TypeQL typeQL)
  {
	 StringContent content = new StringContent(typeQL, Encoding.UTF8, "application/json");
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
  public CarService(string url)
	 : base(url)
  {
  }

  private async Task<Car> CreateOrUpdateAsync(Car car, string name)
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType(name,
		   "data",
		   new Arguments(
			  new Argument("car", car)
		   ),
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active")
		   )
		)
	 );
	 var result = await PostAsync<CarData>(typeQL);
	 return result.Data;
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
		new QueryType("car_find",
		   "data",
		   new Arguments(
			  new Argument("id", id)
		   ),
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active")
		   )
		)
	 );
	 var result = await PostAsync<CarData>(typeQL);
	 return result.Data;
  }
  public async Task<IList<Car>> ToListAsync()
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType("cars",
		   "data",
		   new Fields(
			  new Field("id"),
			  new Field("title"),
			  new Field("purchase"),
			  new Field("value"),
			  new Field("active")
		   )
		)
	 );
	 var result = await PostAsync<CarDataArray>(typeQL);
	 return result.Data;
  }
  public async Task<Car> RemoveAsync(int id)
  {
	 using TypeQL typeQL = new TypeQL(
		new QueryType("car_delete",
		   "data",
		   new Arguments(
			  new Argument("id", id)
		   ),
		   new Fields(
			  new Field("operation"),
			  new Field("status"),
			  new Field("description")
		   )
		)
	 );
	 var result = await PostAsync<CarData>(typeQL);
	 return result.Data;
  }
}
```

### Models

```C#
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
