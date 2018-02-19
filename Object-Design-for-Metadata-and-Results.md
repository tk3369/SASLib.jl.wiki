## Data Structures

### Motivation
See issues
- [SASDataResult object](https://github.com/tk3369/SASLib.jl/issues/30)
- [read function should be more lean](https://github.com/tk3369/SASLib.jl/issues/31)

### ResultSet

A `ResultSet` may be returned by `reasas` or `read` functions.

```
struct ResultSet
    columns::AbstractVector{AbstractVector}
    names::AbstractVector{Symbol}
    size::NTuple{2, Int}
    perf::PerfStat        # see definition below
end
```

Accessors
```
names(rs)
columns(rs)
size(rs)
perf(rs)
```

Usage
```
rs = readsas("abc.sas7bdat")
df = DataFrame(columns(rs), names(rs))
size(rs)
```

Note: A design decision is made here to NOT include _file-specific_ meta data in the result set. 

### Metadata

SAS file-specific metadata is represented with this structure:

```
struct Metadata
    filename::AbstractString
    encoding::AbstractString          # e.g. "ISO8859-1"
    endianness::Symbol                # :LittleEndian, :BigEndian
    compression::Symbol               # :RDC, :RLE
    pagesize::Int
    npages::Int
    nrows::Int
    ncols::Int
    columnsinfo::Vector{Pair{Symbol, Type}}          # Column, array type (not element type)
    columnslayout::Vector{Tuple{Symbol, Int, Int}}   # Column, offset, length e.g. (:COUNTRY, 40, 10)
end
```

Usage
```
metadata("abc.sas7bdat")

handler = SASLib.open("abc.sas7bdat")
metadata(handler)

coltype(metadata, :ACTUAL)     # Array{Float64,1}
eltype(metadata, :ACTUAL)      # Float64
```

Note: Direct field access is encouraged for metadata.

## Performance Statistics

Performance statistics captured for any read operation is stored as follows:

```
struct PerfStat
    total::Dates.Millisecond
    read::Dates.Millisecond
    conversion::Dates.Millisecond
end
```
Note: Direct field access is encouraged for PerfStat.

## Interface Changes

`readsas` returns `::ResultSet`

`read` returns `::ResultSet`

`metadata` (a new function) returns `::Metadata`
 

