## Result<T>  
### The [Result](https://github.com/SorenZ/Alamut.Abstractions/blob/master/src/Alamut.Abstractions/Structure/Result%5BT%5D.cs) data type is a container for an element of the given type or null.
It's created for this purpose to return more (useful) information to the (service) caller. 
Like for something that can partially succeed, something calling across a network boundary, and provide further information about error or warning consisting of StatusCode and Message.

**Samples:**
```csharp  
private Result<Foo> ExternalService()
{
     // do some network comunication and return value
     var value = new Foo("bar");

     return Result<Foo>.Okay(value);
     // return Result<Foo>.Exception(new TimeoutException());
     // return Result<Foo>.Error("something bad happend");
}

public Foo Demo1()
{
    var result = ExternalService();

    if(result)
    { return result.Data; }
    else
    {
        _logger.LogError(result.Message);
        return NotFound();
    }
}
```

more samples for [Result[T]](https://github.com/SorenZ/Alamut.Abstractions/blob/master/test/Alamut.Abstractions.Test/Structure/ResultGenericTest.cs) and [Result](https://github.com/SorenZ/Alamut.Abstractions/blob/master/test/Alamut.Abstractions.Test/Structure/ResultTest.cs)