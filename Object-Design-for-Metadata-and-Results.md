## Data Structures

### ResultSet

```
struct ResultSet
    columns::AbstractVector{AbstractVector}
    names::AbstractVector{Symbol}
    size::NTuple{2, Int}
end
```

Functions
```
names(rs)
columns(rs)
size(rs)
```

Usage
```
rs = readsas("abc.sas7bdat")
df = DataFrame(columns(rs), names(rs))
```

### Metadata

```
struct Metadata
    filename::AbstractString
    encoding::AbstractString
    endianness::Symbol
    pagesize::Int
    pagecount::Int
end
```

Usage
```
metadata("abc.sas7bdat")

handler = SASLib.open("abc.sas7bdat")
metadata(handler)
```

## Interface Changes

`readsas` returns `::ResultSet`

`open` returns `::Handler`

`read` returns `::ResultSet`

`metadata` (a new function) returns `::Metadata`
 

