There are new keywords: `enum`, `false`, `fixed`, `region`, `struct`, `true`, and `upmost`. `fixed` is currently reserved but is not used. In acc, the `goto` keyword is reserved but is not used; in bcc, it is used to represent the goto statement.

The following keywords can be used as names for your objects and are no longer reserved: `define`, `include`, `print`, `printbold`, `log`, `hudmessage`, `hudmessagebold`, `nocompact`, `wadauthor`, `nowadauthor`, `acs_executewait`, `encryptstrings`, `library`, `libdefine`, `strparam`, and `strcpy`.

---

It is not necessary to `#include "zcommon.acs"` in order to use the boolean literals. The boolean literals `true` and `false` are now keywords. `true` is the value 1, and `false` is the value 0.

---

The following directives are not supported: `#wadauthor` and `#nowadauthor`

---

When a script has no parameters, the `void` keyword is not necessary. The parentheses are not required either.

```
// These are all the same.
script 1 ( void ) {}
script 1 () {}
script 1 {}
```

---

When creating a function, the `function` keyword is not necessary. If the function has no parameters, the `void` keyword is not necessary.

```
// These are all the same.
function void f( void ) {}
function void f() {}
void f() {}
```

---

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

---

The name of a function or script parameter is not required. You still need to pass an argument, but you won't be able to use such a parameter. This can be used to indicate a parameter is no longer used.

```
int sum( int used1, int, int used2 ) {
   return used1 + used2;
}

script 1 open {
   Print( i: sum( 100, 0, 200 ) ); // Output: 300
}
```

---

World and global variables can be created inside a script, a function, or any other block statement.

```
void add_kill() {
   global int 1:kills;
   ++kills;
}
```

You can specify the size of a dimension of world and global arrays. World and global arrays can be multidimensional.

```
script 1 open {
   global int 1:array[ 10 ];
   global int 2:multi_array[ 10 ][ 20 ];
   array[ 0 ] = 123;
   multi_array[ 0 ][ 1 ] = 321;
}
```

---

When creating an array, the size of the _first dimension_ can be omitted. The size will be determined based on the number of values found in the initialization part. So if the array is initialized with 5 values, the size of the dimension will be 5.

```
// The size of this array is 5, because it is initialized with 5 strings.
str names[] = {
   "Positron",
   "Hypnotoad",
   "AC3",
   "Frank",
   ""
};
```

---

The location of a region item doesn't matter. In the example below, a variable, a constant, and a function are used before they appear.

```
script 1 open {
   v = c;
   f(); // Output: 123
}

int v = 0;
enum c = 123;
void f() { Print( i: v ); }
```

---

The assignment operation now produces a result. The result is the value being assigned. This way, you can chain together multiple assignments or use an assignment in a condition.

```
script 1 open {
   int a, b, c;
   a = b = c = 123; // a, b, and c now have the value 123.
   // First a random number is generated. Then the random number is assigned to
   // variable `a`. The result of the assignment, which is the random number,
   // is then checked if it's not 3.
   while ( ( a = random( 0, 10 ) ) != 3 ) {
      Print( s: "Bad number: ", i: a );
   }
}
```

---

There are two functions that are associated with the `str` type: `at()` and `length()`. These functions can only be called on a value or a variable of `str` type. `at()` returns the character found at the specified index, and `length()` returns the length of the string.

```
script 1 open {
   Print( c: "Hello, World!".at( 7 ) );  // Output: W
   Print( i: "Hello, World!".length() ); // Output: 13
}
```

---

When multiple strings appear next to each other, they are combined into one. This can be used to break up a long string into smaller parts, making it easier to see the whole string.

```
script 1 open {
   Print( s: "Hello, " "World" "!" ); // Output: Hello, World!
}
```

---

A line of code can be broken up into multiple lines. To break up a line, position your cursor somewhere in the line, type in a backslash character, then press Enter. Make sure no other characters follow the backslash.

```
script 1 open {
   str reallyniceintro = "Hello, World!";
   Print( s: really\
nice\
intro );
}
```