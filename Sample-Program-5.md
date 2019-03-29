```
type option Result
    uint8 _tag | _option | _selection
    Ok(int)
    Err(string)

type option Result<T, E>
    uint8 _tag | _option | _selection
    Ok(T)
    Err(E)

def calc(int c) -> (Result<int, string> r)
    if c < 0
        return r.Err("Error occurred")
    int x = c * 100
    return r.Ok(x)

match calc(1000)
    Ok =>
    Err =>


print "Result  = %d", x
exit(0)

union Result
    @tag int
    float Op
    err Error
```