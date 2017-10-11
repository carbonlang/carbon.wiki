```
module demo

// Public and private access specifier

// Structure definition
public struct Person
  string name
  int age
  def print()
    puts "name = #{name} and age = #{age}"
  end
end

public def calculate() -> int
  return 10
end

private def math() -> float
  return 0.0
end

protect def sin()
  return 0.0
end

```