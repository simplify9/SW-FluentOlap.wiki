You can get the differences between two `TypeMap`s using
`TypeMapDifferences`. 

## API

Getting a valid `TypeMapDifferences` instance can be achieved in two ways:

1. Manually constructing it.

```csharp
  TypeMap a = new TypeMap();
  TypeMap b = new TypeMap();
  TypeMapDifferences differences = new TypeMapDifferences(a, b);
```

2. Or, calling `.GetDiffrences(TypeMap other)` on a `TypeMap`.

```csharp
  TypeMap a = new TypeMap();
  TypeMap b = new TypeMap();
  TypeMapDifferences differences = a.GetDiffrences(b);
```

## Use

This might come in really handy when developing a plugin
for FluentOlap, for example the Ingestion plugins.
