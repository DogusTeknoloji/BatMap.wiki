### İşte kopyalama için kullanabileceğimiz yöntemler.
***
* Map metodunu iki tip parametresi ile çağırabiliriz. **MapConfiguration**'ın varsayılan **preserveReferences** ayarını da burada ezebiliriz.
```csharp
public TOut Map<TIn, TOut>(TIn inObj, bool? preserveReferences = null)

// bu kopyalama için referansları koruyoruz, MapConfiguration için bu ayar kapalı (false) olsa bile
var customerDto = config.Map<Customer, CustomerDTO>(customer, true);
```
***
* We can let **BatMap** to get the type for *inObj*.
```csharp
public TOut Map<TOut>(object inObj, bool? preserveReferences = null)

var customerDto = config.Map<CustomerDTO>(customer);
```
***
* We can let **BatMap** figure out the target type. This method requires at least one registration for *inObj*'s type.
```csharp
public object Map(object inObj, bool? preserveReferences = null)

// BatMap will use the first match from registered mappings for inObj's type
var customerDto = config.Map(customer);
```
***
* We can explicitly tell BatMap the destination type. This method is useful when we can't use generic versions.
```csharp
public object Map(object inObj, Type outType, bool? preserveReferences = null)

var customerDto = (CustomerDTO) config.Map(customer, typeof(CustomerDTO));
```
***
* We can Map whole IEnumerable<TIn>. This method will be faster than calling Map for each item in a loop. Because internally **BatMap** will get the MapDefinition for given types only once ⚡️
```csharp
public IEnumerable<TOut> Map<TIn, TOut>(IEnumerable<TIn> source, bool? preserveReferences = null)

var customerDtos = config.Map<Customer, CustomerDTO>(customers); 
```
***
* Like we did with IEnumerable<TIn>, we can do the same for dictionaries too.
```csharp
public Dictionary<TOutKey, TOutValue> Map<TInKey, TInValue, TOutKey, TOutValue>(
    IDictionary<TInKey, TInValue> source, bool? preserveReferences = null)

// Customer will be mapped to CustomerDTO
var customerDtoDict = config.Map<int, Customer, int, CustomerDTO>(customerDict);
// This will work too. Keys will also be mapped when necessary
var customerDtoDict = config.Map<Customer, int, CustomerDTO, int>(customerDict);
```

## Static API
Mapper static class has all of the above methods with only one difference:
```csharp
public static IEnumerable<TOut> Map<TIn, TOut>(this IEnumerable<TIn> source, bool? preserveReferences = null)

customers.Map<Customer, CustomerDTO>();
```
It has an extension method for IEnumerable 💯 

⏩ [Yansıtma](./Yansıtma)