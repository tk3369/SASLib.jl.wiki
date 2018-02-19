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
getindex(rs::ResultSet, c::Symbol)               # rs[:col]   => one column
getindex(rs::ResultSet, row::Int, col::Int)      # rs[1,1]    => one cell 
getindex(rs::ResultSet, row::Int, col::Symbol)   # rs[1,:col] => one cell 
getindex(rs::ResultSet, row::Int, ::Colon)       # rs[1,:]    => one row (tuple)
names(rs::ResultSet)                             # names(rs)  => column symbols (vector)
size(rs::ResultSet)                              # size(rs)   => (rows, cols)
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
 

