```

import "lib/fmt"

module global
  int ratio = 10

type struct Person
  char[10] name
  int age
  float weight
  DressColor dc

type enum DressColor
  Red
  Green
  Blue

func main() -> int
  Person  p1
  ptr : Person x
  int counter
  x = @p1
  p1.name = "Albert Ein"
  p1.age = 40
  p1.weight = 60.3
  p1.dc = DressColor.Red
  if ((*x).dc == DressColor.Red)
    for (counter = 1; counter <= 5; counter++)
      fmt.Println("%s is aged %d years", (*x).name, (*x).age)
  return 0

module 