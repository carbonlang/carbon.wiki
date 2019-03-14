```
def calc(int c) -> (int r)
   if c < 0
       r = nil
   r = c * 100
   return r

int x = 0
x = calc(1000)
if (x == nil)
    print "Error"
    exit(-1)
else
    print "Result  = %d", x
exit(0)
```