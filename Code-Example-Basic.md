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