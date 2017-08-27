```
struct Person
  string name
  int age
  def init(string n, int a)
    name = n
    age = a
  end
end

int $timestamp = 0 

def main() -> int
  int i
  char c
  float f
  struct Person p1 # On stack

  i = 0
  c = 'a'
  f = 23.45

  p1.name = "Carbon"
  p1.age = 1

  # On heap
  p2 = Person.new {
    return 1
  }
  *p2.name = "Lang"
  *p2.age = 2

  # This is a single line comment
  for i = 0; i < 100; i++
    puts "The value of i = #{i}"
  end

  $timestamp = 1
end
```