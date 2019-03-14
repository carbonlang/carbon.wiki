```
def calc(int c) -> (int r)
   if c < 0
       throw
   r = c * 100
   return r

int x = 0
x, e = calc(1000)
switch e != null
    print "Error"
    exit(-1)

print "Result  = %d", x
exit(0)
```