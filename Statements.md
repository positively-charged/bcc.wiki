## goto

A <code>goto</code> statement is used to move to some location within a script or a function. A location is identified with a label. A label consists of a name, followed by a colon character. There must be no duplicate labels inside the same script or function.

```
script 1 open {
   goto bottom;
   top:
   Print( s: "top" );
   goto end;
   bottom:
   Print( s: "bottom" );
   goto top;
   end:
   // Output:
   // bottom
   // top
}
```

## assert

<h5>Syntax</h5>
<pre>
assert ( <i>expression</i><b>[</b>, <i>message</i><b>]</b> );
static assert ( <i>expression</i><b>[</b>, <i>message</i><b>]</b> );
</pre>

<h5>Description</h5>
The `assert` statement evaluates an expression. If the result is `false`, the current script is terminated and an error message is printed. If a message is not specified, a default message will be used.

```
script "test" open {
   assert ( 1 );
   assert ( 0, "error" ); // Script will terminate here and "error" will be
                          // used as the message.
}
```

`static assert` works like `assert`, but it gets executed at compile-time. If the expression evaluates to `false`, the compiler aborts the current compilation and prints an error message.