Transformations can be achieved currently using:

- `HasTransformation(Func<object, object> transformation)` 
- More ways in the future :)

During the definition phase.

## HasTransformation

HasTransformation takes in a lambda and runs it on the field after population.

```csharp

class SomeClass {
  public int x {get; set;}
  public string y {get; set;}
}

public Analyzer : AnalyticalObject<SomeClass> {
  Property(s => s.x).HasTransformation(p => {
    int num = (int)p;
    return num * 2;
  });
  Property(s => s.y).HasTransformation(p => {
    int text = (string)p;
    return text + 'b';
  });
}

```

If the initial result from population looked like this:

```csharp
{
  ["x"] = 21,
  ["y"] = "Bo"
}
```

It would be transformed into:


```csharp
{
  ["x"] = 42,
  ["y"] = "Bob"
}
```






