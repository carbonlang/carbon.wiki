```

// Preprocessor program

#define DEBUG(a) puts "The value of " a " = #{a}"

require "fmt" // import libraries
require "./math/advance" // import libraries from relative path

include "lib.crb" // actual include the file

#define PI 3.146

def main() -> int
  float f = 0.0

  #ifdef PI
    f = PI
  #end

  DEBUG(f)

end

```