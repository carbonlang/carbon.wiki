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

type union Result : tagged int
    float output
    error err

type union Result : tag int
    float output
    error err

type union Result : int
    float output
    error err

Result r
r = calc(100)

match r
    case r.output : return r.output
    case r.err : return e.err

match calc(100)
    case this.output : return this.output
    case this.err : return this.err

match r
    case .output : return .output
    case .err : return .err

match calc(100)
    case .output : return .output
    case .err : return .err

check calc(100)
    printf(this.err)

// Tagged union //

type union Result : tag int
    float output
    error err

Result r
r = calc(100)

match r
    case r.output : return r.output
    case r.err : return e.err

match r
    case .output : return .output
    case .err : return .err

match calc(100)
    case .output : return .output
    case .err : return .err

check calc(100)
    printf(.err)

```