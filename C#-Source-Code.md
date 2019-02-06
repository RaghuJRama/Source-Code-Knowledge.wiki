## Building strings with StringBuilder
### String Concatenation

```cs
var stringOne = "Hello ";
var stringTwo = "I love you ";
var stringThree = "Won't you tell me your name?";

Console.WriteLine(stringOne + stringTwo + stringThree);
```

###  String Builder

##### Example 1

```cs
var sb = new StringBuilder();
sb.Append("It was the best of times, it was the worst of times");
sb.Append("it was the age of wisdom");
sb.Append("it was the age of foolishness");
Console.WriteLine(sb.ToString());
```