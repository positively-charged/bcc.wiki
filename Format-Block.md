When calling functions like `Print()`, a format block gives you more precision in the composition of the message. A format block is like a normal block of code, but it can also contain format items. (Format items are those colon-separated arguments you pass to `Print()` and the like.) Inside a format block, a format item uses `:=` in the middle, not `:`. Everytime a format item is encountered, it is added as a part of the message. By mixing format items with other statements, you can create a different message based on how those other statements execute.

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

---

<h5>Other Details</h5>

Functions like `HudMessage()` take multiple arguments. When calling such a function, the format block is executed first, then the rest of the arguments.

A format block can contain a function call that itself uses a format block.

You cannot move into a format block with a `goto` statement, and you cannot move out of a format block with a `break`, `continue`, or `goto` statement. You must naturally enter and leave the format block.

Inside a format block, calling a waiting function like `Delay()` is not allowed.