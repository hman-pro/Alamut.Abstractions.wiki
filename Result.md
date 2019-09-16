## Result<T>  
### The [Result](https://github.com/SorenZ/Alamut.Abstractions/blob/master/src/Alamut.Abstractions/Structure/Result%5BT%5D.cs) data type is a container for an element of the given type or null.
It's created for this purpose to return back more (useful) information to the (service) caller. 
like for something that can partially succeed, something calling across a network boundary, and provide further information about error or warning consisting of StatusCode and Message.

