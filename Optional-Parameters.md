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

A script cannot have optional parameters.

---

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

---

You can have required parameters and optional parameters in the same function. The optional parameters must follow the required parameters. So the required parameters appear first, then come the optional parameters.

```
// Correct.
void printf( str format, int arg1 = 0, int arg2 = 0, int arg3 = 0 ) {}

// Incorrect.
void printf( int arg1 = 0, int arg2 = 0, int arg3 = 0, str format ) {}
```

---

Optional parameters having a string as a default argument, now work with builtin functions. This means you can use the `MorphActor()` function with one argument, as allowed by the [wiki page](http://zdoom.org/wiki/MorphActor):

```
script 1 enter {
   // These are the same.
   MorphActor( 0 );
   MorphActor( 0, "", "", 0, 0, "", "" );
}
```