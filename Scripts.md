When a script has no parameters, the `void` keyword is not necessary. The parentheses are not required either.

```
// These are all the same.
script 1 ( void ) {}
script 1 () {}
script 1 {}
```

--

The name of a script parameter is not required. You still need to pass an argument, but you won't be able to use such a parameter. This can be used to indicate a parameter is no longer used.

```
script 1 ( int used1, int, int used2 ) {
   Print( i: used1 + used2 ); // Output: 400
}

script 2 open {
   Acs_Execute( 1, 0, 100, 200, 300 );
}
```

--

A script cannot have optional parameters.