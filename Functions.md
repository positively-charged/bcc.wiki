When creating a function, the `function` keyword is not necessary. If the function has no parameters, the `void` keyword is not necessary.

```
// These are all the same.
function void f( void ) {}
function void f() {}
void f() {}
```
--

When a function returns a value, it is not necessary to have a return statement at the end of the function. (In fact, as of this time, it is possible to skip the return statement entirely. It's possible, but __don't__ do this.)

```
// Get absolute value of number.
int abs( int number ) {
   if ( number < 0 ) {
      return number * -1;
   }
   else {
      return number;
   }
}
```

--

The name of a parameter is not required. You still need to pass an argument, but you won't be able to use such a parameter. This can be used to indicate a parameter is no longer used.

```
int sum( int used1, int, int used2 ) {
   return used1 + used2;
}
```

## Optional Parameters

```
void print_string( str string = "Hello, World!" ) {
   Print( s: string );
}

script 1 open {
   print_string( "Hello, Fine Fella!" ); // Output: Hello, Fine Fella!
   print_string();                       // Output: Hello, World!
}
```

If you call `print_string()` with an argument, your argument will be used. If you don't provide an argument, a default argument will be used. In the above example, the default argument is the `"Hello, World!"` string.

--

You can have multiple optional parameters.

```
void print_numbers( int a = 111, int b = 999 ) {
   Print( s: "a ", i: a, s: ", b ", i: b );
}

script 1 open {
   print_numbers( 5, 35 ); // Output: a 5, b 35
   print_numbers( 5 );     // Output: a 5, b 999
   print_numbers();        // Output: a 111, b 999
}
```

--

You can have required parameters and optional parameters in the same function. The optional parameters must follow the required parameters. So the required parameters appear first, then come the optional parameters.

```
// Correct.
void printf( str format, int arg1 = 0, int arg2 = 0, int arg3 = 0 ) {}

// Incorrect.
void printf( int arg1 = 0, int arg2 = 0, int arg3 = 0, str format ) {}
```

--

Optional parameters having a string as a default argument, now work with builtin functions. This means you can use the `MorphActor()` function with one argument, as allowed by the [wiki page](http://zdoom.org/wiki/MorphActor):

```
script 1 enter {
   // These are the same.
   MorphActor( 0 );
   MorphActor( 0, "", "", 0, 0, "", "" );
}
```

## Message Formatting

When calling functions like `Print()`, a format block gives you more precision in the composition of the message. A format block is like a normal block of code, but it can also contain format items. (Format items are those colon-separated arguments you pass to `Print()` and the like.) Inside a format block, a format item uses `:=` in the middle, not `:`. Every time a format item is encountered, it is added as a part of the message. By mixing format items with other statements, you can create a different message based on how those other statements execute.

```
script 1 open {
   bool alive = false;
   Print( {} ) := {
      s:= "The monster is: ";
      if ( alive ) {
         s:= "Alive and doing well";
      }
      else {
         s:= "Dead";
      }
   }
   // Output: The monster is: Dead
}
```

In the example above, we call the `Print()` function. In the argument list, we use `{}`. This indicates we want to use a format block. Following the function call, we add `:=`. This is just a syntactic requirement. Then we have a block of code. In the block, we have a basic `if` statement and a few format items. The first format item is added to the message. If the `if` statement is true, the second format item is added to the message; otherwise, the third.

```
script 1 open {
   HudMessage( {}; HUDMSG_PLAIN, 0, 0, 1.5, 0.5, 5.0 ) := {
      for ( int i = 0; i < 10; ++i ) {
         c:= '*';
      }
   }
   // Output: **********
}
```

In this example, we print a border consisting of 10 `*` characters. Change the 10 to some other number to print a border of a different length.

--

<h5>Other Details</h5>

Functions like `HudMessage()` take multiple arguments. When calling such a function, the format block is executed first, then the rest of the arguments.

A format block can contain a function call that itself uses a format block.

You cannot move into a format block with a `goto` statement, and you cannot move out of a format block with a `break`, `continue`, or `goto` statement. You must naturally enter and leave the format block.

Inside a format block, calling a waiting function like `Delay()` is not allowed.

## Printing Section of an Array

<h5>Syntax</h5>
<pre>
Print( a:( array<b>[</b>, start<b>[</b>, length<b>]]</b> ) );
</pre>

If `start` is specified, printing will begin from this index. If `length` is also specified, then `length` amount of characters will be printed.

It is important to provide correct arguments. `start` must not be negative and must not be greater than or equal to the array size. `length` must be between zero and the array size, inclusive. If these requirements are not met, bad things will happen!

<h5>Example</h5>
```
#include "zcommon.acs"

int array[] = { 'a', 'b', 'c', 'd' };

script 1 open {
   Print( a:( array ) );       // Output: abcd
   Print( a:( array, 1 ) );    // Output: bcd
   Print( a:( array, 1, 1 ) ); // Output: c
}
```

<h5>Technical</h5>

This feature uses a special instruction. At this time, Zandronum does not support this instruction so existing instructions need to be used to emulate this feature. This means your object file will be bigger and the number of instructions executed will be larger.

## Nested Functions

A function can be declared inside a script or inside another function. Such a function is called a <em>nested function</em>. A nested function is accessible from where it's first declared, to the end of the block statement containing the nested function.

```
script 1 open {
   function void greet() {
      Print( s: "Hello, World!" );
   }
   greet();
}
```

--

There is no limit on how deep functions can be nested.

```
script 1 open {
   function void f1() {
      Print( s: "f1()" );
      function void f2() {
         Print( s: "f2()" );
         function void f3() {
            Print( s: "f3()" );
         }
         f3();
      }
      f2();
   }
   f1();
}
```

--

A nested function can access the local variables located outside of it, but only those that appear before the function, not the ones after the function.

```
script 1 open {
   str msg = "";
   function void show_msg() {
      Print( s: msg );
   }
   msg = "Hello, World";
   show_msg();
   msg = "Goodbye, World!";
   show_msg();
}
```

--

Rules that apply to non-nested functions also apply to nested functions:

* Returning a value is possible.
* Optional parameters are supported.
* Calling latent functions like `Delay()` inside the function is not allowed.
* Recursive calls can be made. Be careful not to have too many recursive calls. If the game runs out of space to store the call information, the game will not show an error message, and will crash!

```
script 1 open {
   // Nested function with a recursive call.
   function void eat( int apples ) {
      if ( apples > 0 ) {
         --apples;
         Print( s: "Apples left to eat: ", i: apples );
         eat( apples );
      }
   }
   // Nested function with an optional parameter, and that returns a value.
   function int buy_apples( int amount = 10 ) {
      return amount;
   }
   eat( buy_apples() );
   eat( buy_apples( 20 ) );
}
```