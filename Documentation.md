### Definitions : 
* RPN : acronym for Reverse Polish Notation. Also known as Postfix Notation or just postfix. The postfix notation is a mathematical notation where operators are placed *after* their operands. Regular mathematical notation is called infix notation (aka `5 + 2`). Infix `5 + 2` translates to `5 2 +` in RPN. RPN is commonly used as an intermediate step to evaluating infix expressions. RPN is easier to understand for computers because there is no such thing as operator precedence in RPN.
* Levenshtein distance : A number representing the number of edits needed to go from one string to another. The smaller this number is, the closest are the two strings. An edit consists of one of the following actions : 
    * Adding a letter
    * Replacing a letter
    * Removing a letter

### Syntaxes 👍 
* **Effects** : 
  * Register Constant : 
```autohotkey
register [new] constant [[with] symbol] %string% [(and|with)] value %number%
```
          
Registers a constant (duh), which can be used in the evaluate expression (described below). The symbol cannot be a variable nor an expression. A constant symbol must consist of one letter optionally followed by one or more letters or digits. If that's any clearer to you, the regex Skuared uses is `[A-Za-z][A-Za-z\\d]*`.

* **Expressions** : 
    * Levenshtein distance : `(levenshtein|string) distance between %string% and %string% [(ignor(e|ing) case)]`.

        Calculates the levenshtein distance between two strings. If the `ignore case` part is included, then the algorithm will, well... ignore case. I think you get the terminology here !
    * Evaluate math expression : `eval[uate] [[math[ematic]] expr[ession]] %string%`.

        Do I really need to explain *what* this does ? Although, READ the functioning of this expression, well... below.


### Functioning of the evaluate expression  

The evaluate expression respects operator priority, otherwise there would be no point in doing it. Speaking of operators, here are all default operators : `+`, `-`, `/`, `*`, `%` (modulus, aka remainder of division), `^` (exponentation).

Skuared also provides bitwise operators for more complex operations. If you don't know what purpose these serve, you probably don't need them. Here they are : `<<` (left bit shift), `>>` (right bit shift), `>>>` (unsigned right bit shift). 
Skuared also provides default constant they you may encounter often. Here they are : `pi`, `e`, `NaN` (Not a Number), `Infinity` (positive) and `phi` (the golden number/ratio). **All constant names are case insensitive**. 

If an operator has higher operator priority than another one, then it will be computed first. The higher the operator is in the list, the more it has priority. Here are operator priorities : 
* `^` 
* `*`, `/` and `%` 
* `+` and `-` 
* `>>`, `<<` and `>>>`.

Since I couldn't make an operator for every operation, here are some function Skuared registers and you can use anywhere. They are bitwise operations. Same, you most likely don't need them if you don't know what they are. Here they are : 
`or`, `and`, `xor`, `nor`, `nand`, `nxor`.

Now for the interesting part. You may use any function you like in the evaluate expression as long as it returns a number and has one or more arguments all consisting of a single number.
NOTE : here, `number` includes all subtypes such as `int`, `long`, `float`, etc.

Finally, implicit multiplication is supported. Meaning that `2(5 * pi)`, `(5 + 2)(pi / 180)` and `3pi` is perfectly valid code. 

For now, Skuared prints an error in the console and return null if something has fucked up. In the future, the error will be stored in a `skuared error` expression.




    


