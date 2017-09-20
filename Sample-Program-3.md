```

# Preprocessor program

$define DEBUG(a) puts "The value of " a " = #{a}"
[define] JOIN(a, b) puts "The value of " a#b " = #{a#b}"
<define> JOIN(a, b) puts "The value of " a#b " = #{a#b}"

? #define DEBUG(a) puts "The value of " a " = #{a}"

X @define DEBUG(a) puts "The value of " a " = #{a}"
X :define: JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X {define} JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X /define/ JOIN(a, b) puts "The value of " a#b " = #{a#b}"

require "fmt" # import libraries
require "./math/advance" # import libraries from relative path

include "lib.crb" # actual include the file

$define PI 3.146

def main() -> int
  float f = 0.0

  $ifdef PI
    f = PI
  $endif

  <ifdef> PI
    f = PI
  <endif>

  [ifdef] PI
    f = PI
  [endif]

end

```