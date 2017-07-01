# DASIC
DASIC is a programming language built specifically for HTNN. It is the primary(only) way to automate tasks and create programs within the game. DASIC is an extension of [Jasic](https://github.com/munificent/jasic), which itself is a dialect of [BASIC](https://en.wikipedia.org/wiki/BASIC). While DASIC resembles BASIC, it is likely that programs written in BASIC will need modification in order to function with DASIC, due to differences in commands and syntax. Programs written in DASIC are written in plain text and stored in .jas files.

## Running a DASIC program
Once you have written code in your text editor of choice (or the ingame one), make sure to save it as _something_.jas, so the game recognizes it. Place it anywhere in the game's /filesystem folder and use the run command to run it. If you want to force exit the program, press CTRL-T to terminate it.

## Variables
Variables are somewhat simple to use in DASIC. You can create one by simply assigning a value to it. This is done in the format <code>varName = value</code>, where <code>varName</code> is the name of the variable and <code>value</code> is the initial value of the variable. Variable names are alphanumeric, but cannot start with a number. To reference a variable, simply use its name.

## Data types
There are 3 basic data types that a variable can have:
* Number - A [number](https://en.wikipedia.org/wiki/Number), surprisingly. Numbers are stored as signed doubles, but can only be typed as positive integers due to the limitations of Jasic. In order to get a decimal, one must divide (Ex. <code>1/2</code>), and in order to get a negative, one must subtract (Ex. <code>0-2</code>).
* Strings - A [string](https://en.wikipedia.org/wiki/String_(computer_science)) or value representing text. Strings are typed inside quotes (Ex. <code>"hello"</code>).
* Arrays - An [array](https://en.wikipedia.org/wiki/Array_data_type) of values, which can be any of the available data types. To type an array, one can either create a blank array of a set length by surrounding a number by square brackets (Ex. <code>[6]</code>), or create an array with values already inside of it by surrounding a comma-seperated list of values with curly brackets (Ex. <code>{5,2,6,hi,there}</code>). _(Note that array literals cannot be typed directly into another array literal -_ <code>{1,2,{hello,6},world}</code> _and_ <code>{1,2,[3],world}</code> _will **not** work. In order to use nested arrays, the inside array must be stored in a variable, then put in the array literal) (Also notice that inside array literals, any text that is not a number is automatically turned into a string, so quotes are not used.)_. To access values from an array, one must use the name of the array followed by the index of the value surrounded by square brackets (Ex. <code>myValues[2]</code> gets the value at index 2 in <code>myValues</code>).

## Statements
* Comment (<code>'_any text_</code>) - A comment which is not run as part of the program. Any text on the same line and after a <code>'</code> is ignored.
* Assign (<code>_varName_ = _value_</code>) - Assign a value to a variable. If the variable does not exist, it is created.
* Print (<code>print _value_</code>) - Print a value to the console.
* Run (<code>run _value_</code>) - Make the console run a command (Ex. <code>run "cls"</code> will clear the screen).
* Int (<code>int _value_ _varName_</code>) - Rounds <code>value</code> down (casts to int) and stores the result in a variable.
* Rnd (<code>rnd _mode_ _varName_</code>) - Stores a random number and stores it in a variable. The way the number is generated depends on the mode. If <code>mode</code> is less than 0, a number is generated using a new RNG with <code>mode</code> as the seed. If <code>mode</code> is equal to 0, the last generated number is returned and no new number is generated. Otherwise, the next number is generated using the global RNG.
* Input (<code>input _varName_</code>) - Prompts the user for input and stores it in a variable.
* Remove (<code>remove _arrayVarName_ _index_</code>) - Removes the value at an index in an array. If index is <code>?</code>, the last element in the array is removed.
* Sleep (<code>sleep _milliseconds_</code>) - Delays for a time in milliseconds.
* Label (<code>_labelName_:</code>) - Marks a position in the code that can be jumped to.
* Goto (<code>goto _label_</code>) - Immediately jumps code execution to a label.
* Sub (<code>sub _label_</code>) - Same to goto, but stores the <code>sub</code> statement's location internally for <code>return</code>s to use
* Return (<code>return</code>) - Immediately jumps code execution to after the last <code>sub</code> statement.
* If then (<code>if _value_ then _label_</code>) - Immediately jumps code execution to a label if <code>value</code> is 1.

## Operators
Operators compare or perform a mathematic operation on two values or variables. **Please note that as in Jasic, numerical operators all have the same precedence, and are processed left to right.** This means that something like <code>1 + 2 \* 3</code> will be interpreted as <code>(1 + 2) \* 3</code>. In order to get the desired effect, make use of parentheses (Ex. <code>1 + (2 \* 3)</code>).
* = - Test if two values are equal (used in <code>if then</code> statements). If the values are equal, returns 1. Otherwise returns 0. Works on both strings and numbers. _Should not be confused with the assign statement._
* \# - Test if two values are not equal (used in <code>if then</code> statements). If the values are not equal, returns 1. Otherwise returns 0. Works on both strings and numbers.
* \+ - Add two values. For numbers\*, this performs mathematical addition and returns the result. For Strings, this performs [concatenation](https://en.wikipedia.org/wiki/Concatenation) and returns the result.
* \- - Subtract one value from another. Only works for numbers\*.
* \* - Multiply value from another. Only works for numbers\*.
* \/ - Divide one value by another. Only works for numbers\*.<br>
\* _For mathematical operations, any non-numeric values are transformed into numbers. For strings, any numeric strings (Like "14" or "2.5") will be transformed into the corresponding number. Any non-numeric strings will be transformed into -1. For arrays, the resulting number will be the length of the array. _(See the examples section for some uses of these properties)__
## Things that aren't in DASIC
* [For loops](https://en.wikipedia.org/wiki/For_loop) - When needed, for loops can be recreated using the following setup. If nested for loops are required, be sure to use different names for the label for each different simultaneous loop.<pre><code>I = 0
    ITER = 10
    loop:
    ' do stuff
    I = I + 1
    if I<ITER then loop
</code></pre>
* [While loops](https://en.wikipedia.org/wiki/While_loop) - When needed, while loops can be recreated using the following setup. If nested for loops are required, be sure to use different names for the label for each different simultaneous loop.<pre><code>loop:
    ' do stuff
    if <i>condition</i> then loop
</code></pre>

## Examples
### Get array size
This works because during mathematical operations, arrays are transformed into the number of values in them.<pre><code>myArray = {a,b,c,1,2,3}
    arraySize = 0+myArray
    ' arraySize will be 6
</code></pre>
### Test if string is numeric / turn string into number
This works because during mathematical operations, numeric strings are transformed into their corresponding number, but -1 if they are not numeric.<pre><code>
myString1 = "14" ' _a number_
myString2 = "hello" ' _not a number_
<br>
' _convert string to number_
string1Number = 0+myString1 ' _will be 14_
string2Number = 0+myString2 ' _will be -1_
<br>
' _test for not -1_
if string1Number # (0-1) then ' _do whatever (will occur)_
if string2Number # (0-1) then ' _do whatever (will not occur)_
</code></pre>
### Passing arguments to subroutines and returning values
 <pre><code>' make some numbers
number1 = 6
number2 = 2

' set the arguments
arg_num1 = number1
arg_num2 = number2

' call the subroutine
sub minMax

' print the result
print "Min = " + ret_min
print "Max = " + ret_max

' skip over the subroutines so they aren't called on their own
goto exit

minMax: ' finds the minimum and maximum number
  ' default return
  ret_min = arg_num1
  ret_max = arg_num2

  if ret_min < ret_max then noSwap ' if the min and max are not reversed then don't swap them
    ' if the min and max are reversed then swap them
    ret_min = arg_num2
    ret_max = arg_num1
  noSwap: 
return 

exit:
</code></pre>
## Downloads ##
**Programs:**<br>
[Hello World!](http://www.thepierealm.coffeecup.com/hackerTyperNeoNeo/programs/hello.jas) (from Jasic)<br>
[Mandelbrot](http://www.thepierealm.coffeecup.com/hackerTyperNeoNeo/programs/mandel.jas) (modified from Jasic)<br>
[Hunt the Wumpus](http://www.thepierealm.coffeecup.com/hackerTyperNeoNeo/programs/wumpus.jas) (port of original)<br>
[Undertale in Text](http://www.thepierealm.coffeecup.com/hackerTyperNeoNeo/programs/utt.jas) (by me (parody of Undertale))<br>
**Other:**<br>
[Notepad++ Syntax Highlighting](http://thepierealm.coffeecup.com/hackerTyperNeoNeo/notepadPlusPlusLanguage.xml)<br>