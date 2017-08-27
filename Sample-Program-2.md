```
#define DEBUG(a) puts "The value of " a " = #{a}"
@define DEBUG(a) puts "The value of " a " = #{a}"
[define] JOIN(a, b) puts "The value of " a#b " = #{a#b}"
<define> JOIN(a, b) puts "The value of " a#b " = #{a#b}"
:define: JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X {define} JOIN(a, b) puts "The value of " a#b " = #{a#b}"
X /define/ JOIN(a, b) puts "The value of " a#b " = #{a#b}"

# Pointer program addr/ptr
def main() -> int
  int i = 100
  ptr a1 : int # Pointer to integer
  ptr a2 : ptr : ptr : int[] # Pointer to pointer to pointer to integer array
  ptr a3 : int[100] # Pointer to integer array of 100 elements
  ptr a4[100] : int # Array of 100 integer pointers

  ptr f1 : (int, int) -> ptr : float[]

  a1 = @i

  int a1 = 16#FFFFFFFF
  int a2 = 8#77777777
  int a3 = 2#00001111
  int a1 = 16xFFFFFFFF
  int a2 = 8x77777777
  int a3 = 2x00001111
end
```