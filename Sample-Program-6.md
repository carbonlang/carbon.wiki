Using keyword "module"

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

Using keyword "package"

```
# file : ./compress/gzip.crb
package compress
   package gzip

#file : ./compress/lzw.crb
package compress.lzw
   print("Inside module")

#file : ./sample.crb
import "compress/gzip"

h = compress.gzip.header()
```

Using keyword "ns"

```
# file : ./compress/gzip.crb
ns compress
   ns gzip

#file : ./compress/lzw.crb
ns compress.lzw
   print("Inside module")

#file : ./sample.crb
import "compress/gzip"

h = compress.gzip.header()
```

Using keyword "namespace"

```
# file : ./compress/gzip.crb
namespace compress
   namespace gzip

#file : ./compress/lzw.crb
namespace compress.lzw
   print("Inside module")

#file : ./sample.crb
import "compress/gzip"

h = compress.gzip.header()
```