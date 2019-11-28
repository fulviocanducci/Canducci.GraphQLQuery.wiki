### GraphiQL

```
{
  states {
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
```

### Canducci GraphQLQuery Result:

```json
{"query":"{data:states{id,uf}}"}
```