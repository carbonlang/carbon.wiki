```
def calc(int c) -> (int r, err e)
   if c < 0
       return 0, 1
   r = c * 100
   return r

int x = 0
x, e = calc(1000)
check e != null
    case IO_ERR
    case IO_NOT_FOUND


print "Result  = %d", x
exit(0)
```