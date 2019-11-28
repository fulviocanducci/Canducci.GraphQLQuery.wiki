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