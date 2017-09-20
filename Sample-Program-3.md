$define DEBUG(a) puts "The value of " a " = #{a}"
[define] JOIN(a, b) puts "The value of " a#b " = #{a#b}"
<define> JOIN(a, b) puts "The value of " a#b " = #{a#b}"

? #define DEBUG(a) puts "The value of " a " = #{a}"

X @define DEBUG(a) puts "The value of " a " = #{a}"
X :define: JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X {define} JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X /define/ JOIN(a, b) puts "The value of " a#b " = #{a#b}"