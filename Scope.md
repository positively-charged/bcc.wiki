In bcc, names of objects follow scoping rules.

A scope is a set of names, each name referring to some object&#8212;a variable say. The same name can be used to refer to some other object&#8212;such as a constant&#8212;as long as it's not in the same scope. Anywhere in your code, some scope is active. When you create a variable, say, the name of the variable is placed in the active scope.

A scope is commonly created by a code block, the statement delimited by braces ({}). At the start of a code block, a new scope is created. This new scope is now the active scope. The previous scope is still there, but is now the parent of the new scope. At the end of the code block, the active scope is destroyed, and the parent scope becomes the active scope again.

When using a name, the compiler will first search the active scope. If the name is not found, the parent scope is then searched. This continues until the top scope is reached. (The __top scope__ is the first scope made and the last scope searched. It is the scope containing objects like scripts and functions.) Through this process, the first instance of the name found is the instance that will be used to retrieve an object.

<h6>Code:</h6>
<pre>
<i>#include</b> "zcommon.acs"</i>

// In scope #0 (top scope)
<b>int</b> a = 0;

<b>script</b> 1 <b>open</b> {
   // In scope #1
   Print( i: a );
   <b>int</b> a = 1;
   {
      // In scope #2
      <b>int</b> a = 2;
      Print( i: a );
   }
   Print( i: a );
}
</pre>

<h6>Output:</h6>
<pre>
0
2
1
</pre>