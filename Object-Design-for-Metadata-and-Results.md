## Data Structures

### ResultSet

```
struct ResultSet
    columns::AbstractVector{AbstractVector}
    names::AbstractVector{Symbol}
end
```

Functions
```
getindex(rs::ResultSet, c::Symbol)               # returns column as Vector
getindex(rs::ResultSet, row::Int, col::Int)      # returns cell 
getindex(rs::ResultSet, row::Int, col::Symbol)   # returns cell 
size(rs::ResultSet)                              # returns Tuple(rows, cols)
start, next, done                                # iterator, use NamedTuple?
```

Usage patterns
```
rs = readsas("abc.sas7bdat")
rs[:column1]
rs[1,2]
rs[2,:column3]
for row in rs println(row) end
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

## Interface Changes

`readsas` returns `::ResultSet`

`open` returns `::Handler`

`read` returns `::ResultSet`

`metadata` (a new function) returns `::Metadata`
 

