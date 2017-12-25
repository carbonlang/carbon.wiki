```
module demo

// Public and private access specifier

// Structure definition
public struct Person
  string name
  int age
  def print()
    puts "name = #{name} and age = #{age}"

public def calculate() -> (int)
  return 10

private def math() -> (float)
  return 0.0

protected def sin()
  return 0.0

```