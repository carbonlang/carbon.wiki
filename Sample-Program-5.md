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

// Tagged union //

X union Result
    @tag int
    float output
    error err

union Result : tagged int
    float output
    error err

union Result : tag int
    float output
    error err

union Result : int
    float output
    error err

Result r
r = calc(100)

match r
    case r.output : return r.Op
    case r.err : return e.Error

match calc(100)
    case this.output : return this.output 
    case this.err : return this.err 

check calc(100)
    printf(this.err)

```