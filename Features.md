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

### Functions

### Variables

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