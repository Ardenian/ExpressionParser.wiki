# Features

## Example
```
var parser = new ExpParser<float>();
var expression = "Min((2+x)*5-Sin(PI), --5+2^4%2);
var parsedExpression = parser.ParseToExpression(expression);
```

### What you can do vs. what you cannot do
This parser is written to support most conventions known from your math classes, however, please pay close attention to what is supported and what isn't. 

## Overview

### Operators

`2+5*6/7-13%2^2`

Operators can be used as known from math conventions. There has to be a value on the left and there has to be a value on the right. An important exception is [this](https://github.com/Ardenian/ExpressionParser/wiki/Features#leading-operators). You can also add [your own special behaviour](https://github.com/Ardenian/ExpressionParser/wiki/Guides#add-special-behaviour-to-an-operator) to an operator.

You can [add new operators](https://github.com/Ardenian/ExpressionParser/wiki/Guides#add-a-new-operator).

### Functions

`Sign(Max(4,-4))`

Functions take arguments and return a value based on them.

You can [add new functions](https://github.com/Ardenian/ExpressionParser/wiki/Guides#add-a-new-function).

### Variables

`a*x^2+b*x+c`

You can [add new variables](https://github.com/Ardenian/ExpressionParser/wiki/Guides#add-a-new-variable), even to parsed expressions. 

Constants like `PI` or `e` are also located here. 

### Supported

##### Multiple '-'-operator changing sign
###### Example
- `----5` is `5`
- `---5` is `-5`

### Not supported
##### Hidden '*'-Operator
###### Examples
- `(2*x)(+2+x)`
- `2(x+2)`
###### Instead
- `(2*x)*(+2+x)`
- `2*(x+2)`
##### Leading operators
###### Example
- `+2-5`
- `+(2+x)`
###### Instead
- `2-5`
- `(2+x)`
###### Note
This does not concern the '-' operator, you can make it a lead as in `-(5+x)`. If you would like an operator to have a certain behaviour and supporting being lead, check out [Guide: Add special behaviour to an operator](https://github.com/Ardenian/ExpressionParser/wiki/Guides#add-special-behaviour-to-an-operator)