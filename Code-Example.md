### Code: 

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

### Result:

```json
{"query":"{data:states{id,uf}}"}
```