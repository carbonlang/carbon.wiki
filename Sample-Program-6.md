```
# file : ./compress/gzip.crb
module compress
   module gzip

#file : ./compress/lzw.crb
module compress.lzw
   print("Inside module")

#file : ./sample.crb
import "compress/gzip"

h = compress.gzip.header()
```

```
# file : ./compress/gzip.crb
ns compress
   module gzip

#file : ./compress/lzw.crb
ns compress.lzw
   print("Inside module")

#file : ./sample.crb
import "compress/gzip"

h = compress.gzip.header()
```