```

// Structure definition
struct Person
  string name
  int age
  def print()
    print "name = #{name} and age = #{age}"
  end
end

// Global variable
module Global
  int timestamp = 0 
end

// Global constants
module Global
  const float PI = 3.14
end

def main() -> int
  int i = 0
  char c = '\0'
  float f = 0.0
  int addr = 16xFFFFFFFF
  int code = 8x7777
  int bit = 2x01010101
  struct Person p1 # On stack
  const ptr r1 : int = @i
  ptr r2 : const int

  i = 0
  c = 'a'
  f = Global.PI + 23.45

  p1.name = "Carbon"
  p1.age = 1

  # On heap
  ptr p2 : struct Person = Person.new do
    return 1
  end
  *p2.name = "Lang"
  *p2.age = 2

  // This is a single line comment
  for i = 0; i < 100; i++
    puts "The value of i = #{i}"
  end

  Global.timestamp = 1

  // Exit main program with success
  return 0
end
```