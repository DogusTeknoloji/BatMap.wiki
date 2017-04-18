Projection is getting a definitive expression to convert one object to another. We need to use it as the parameter for **IQueryable**'s **Select** method. That means we need to drop our **MapContext** parameter, get real mapping codes for **MapContext** calls and inject those codes to expression. Mainly we use this with **IQueryable**s.

```csharp
public IQueryable<TOut> ProjectTo<TOut>(IQueryable query, bool checkIncludes = true)
```
```csharp
public IQueryable<TOut> ProjectTo<TIn, TOut>(IQueryable<TIn> query, params Expression<Func<TIn, object>>[] includes)
```
```csharp
public IQueryable<TOut> ProjectTo<TOut>(IQueryable query, params IncludePath[] includes)
```
```csharp
public Expression<Func<TIn, TOut>> GetProjector<TIn, TOut>(bool includeNavigations = true)
```
```csharp
public Expression<Func<TIn, TOut>> GetProjector<TIn, TOut>(params Expression<Func<TIn, object>>[] includes)
```
```csharp
public Expression<Func<TIn, TOut>> GetProjector<TIn, TOut>(params IncludePath[] includes)
```