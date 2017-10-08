This Step by Step guide explains the functionality of this parser, why and how to use it. 

### 1. What is an expression parser and why should I use it ?
When coding in certain environments, you might quickly come to the need of a formula to calculate a value. One or another hardcoded object might not hurt, but it could become inconvenient and messy once you need a lot of different formulae. Wouldn't it be great to simply write the mathematical expression and get a value from it, instead of creating a hardcoded object over and over again ? That's exactly what you can do with this parser. The parser takes a string, parses it and returns a value [a expression tree]. This is also incredibly useful once you get into serialization, for example.

### 2. There is a parser, an expression and some other files, I feel lost?!
There are different objects which are essential in the process of a string becoming a value. 

[ExpParser](https://github.com/Ardenian/ExpressionParser/blob/master/ExpressionParser/Ardenian/Libraries/ExpressionParser/ExpParser.cs) - Here is where the magic happens. Create an object of this type and you can give it a string to produce something else, like a value. 

[ParserData](https://github.com/Ardenian/ExpressionParser/blob/master/ExpressionParser/Ardenian/Libraries/ExpressionParser/Data) - How does the parser know what is an operator, what is a function and how to deal with them ? Everything can be found in the ParserData. Some value types, like `int` and `double`, are supported by default, but you can also add your own definitions by giving the parser via constructor an object implementing the interface `IParserData`.

[Expression](https://github.com/Ardenian/ExpressionParser/blob/master/ExpressionParser/Ardenian/Libraries/ExpressionParser/Expression.cs) - The Parser does not actually produce a value, but an expression tree. An expression trees consist of parsed parts, easily allowing to change values like variables and even functions and operators, if you need to. If you need a value from a string more than once, don't parse the string again and again, but keep the parsed expression being returned by the parser and return the value from it. 

### 3. First Example 

First of all, we need to create the parser. As long as the type is supported, we can use the parameterless constructor. You might want to take a look on [how to support a new data type by default](https://github.com/Ardenian/ExpressionParser/wiki/Guides#supporting-a-new-data-type). By default, `int`, `float` and `double` are supported.

`var parser = new ExpParser<int>();`

Now we can use this parser to get want we want from the parser.
```
var s = "MaX(5+11, 1-9)";
var expression = parser.ParseToExpression(s);
var value = expression.ToValue()
```

### 4. Working with the Expression Tree
