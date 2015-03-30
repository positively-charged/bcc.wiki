__Note:__ Some rules might describe a feature that isn't implemented yet.

<pre>
<i>library:</i>
   <i>region-body</i>
   <i>(empty)</i>

<i>region:</i>
   <b>region</b> <i>region-name</i> <b>{</b> <b>}</b>
   <b>region</b> <i>region-name</i> <b>{</b> <i>region-body</i> <b>}</b>

<i>region-name:</i>
   <i>identifier</i>
   <i>region-name</i> <b>::</b> <i>identifier</i>

<i>region-body:</i>
   <i>region-item</i>
   <i>region-body</i> <i>region-item</i>

<i>region-item:</i>
   <i>region</i>
   <i>import-statement</i>
   <i>directive</i>
   <i>declaration</i>
   <i>script</i>
   <b>;</b>

<i>import-statement:</i>
   <b>import</b> <i>import-list</i> <b>;</b>
   <b>import</b> <i>import-list</i> <b>,</b> <i>import-selection</i> <b>;</b>
   <b>import</b> <i>import-selection</i> <b>;</b>

<i>import-list:</i>
   <i>import-item</i>
   <i>import-list</i> <b>,</b> <i>import-item</i>

<i>import-item:</i>
   <i>import-alias</i> <i>path</i>
   <i>import-alias</i> <i>path</i> <b>:: *</b>

<i>import-alias:</i>
   <i>identifier</i> <b>=</b>
   <i>(empty)</i>

<i>import-selection:</i>
   <i>import-alias</i> <i>path</i> <b>:</b> <i>import-selection-list</i>

<i>import-selection-list:</i>
   <i>import-selection-item</i>
   <i>import-selection-list</i> <b>,</b> <i>import-selection-item</i>

<i>import-selection-item:</i>
   <i>import-alias</i> <i>identifier</i>
   <i>import-alias</i> <i>path</i> <b>:: *</b>
   <b>struct</b> <i>import-alias</i> <i>identifier</i>
   <b>enum</b> <i>import-alias</i> <i>identifier</i>
   <i>import-selection-item-deprecated</i>

<i>import-selection-item-deprecated:</i>
   <i>identifier</i> <b>=</b> <b>region</b>
   <b>region</b> <b>=</b> <i>identifier</i>
   <b>region</b> <b>=</b> <b>region</b>

<i>path:</i>
   <b>upmost</b>
   <b>region</b>
   <i>identifier</i>
   <i>path</i> <b>::</b> <i>identifier</i>

<i>directive:</i>
   <b>#</b> <i>directive-body</i>

// The parsing of the directive body depends on the value of the
// directive name. Below, each rule starts with a specific name.
// The name is in bold, but it is not a keyword.
<i>directive-body:</i>
   <b>include</b> <i>string</i>
   <b>import</b> <i>string</i>
   <b>library</b> <i>string</i>
   <b>encryptstrings</b>
   <b>define</b>
   <b>libdefine</b>
   <b>nocompact</b>
   // Not supported in bcc:
   // - <b>wadauthor</b>
   // - <b>nowadauthor</b>

<i>declaration:</i>
   <i>qualifier</i> <i>storage</i> <i>specifier</i> <b>;</b>
   <i>qualifier</i> <i>storage</i> <i>specifier</i> <i>variable-list</i> <b>;</b>
   <i>qualifier</i> <i>storage</i> <i>specifier</i> <i>function</i>
   <b>function</b> <i>qualifier</i> <i>storage</i> <i>specifier</i> <i>function</i>

<i>qualifier:</i>
   <b>static</b>
   <i>(empty)</i>

<i>storage:</i>
   <b>world</b>
   <b>global</b>
   <i>(empty)</i>

<i>storage-index:</i>
   <i>decimal-number</i> <b>:</b>
   <i>(empty)</i>

<i>specifier:</i>
   <b>int</b>
   <b>str</b>
   <b>bool</b>
   <b>void</b>
   <i>enumeration</i>
   <i>structure</i>

<i>enumeration:</i>
   <b>enum</b> <b>{</b> <i>enumerator-list</i> <b>}</b>
   <b>enum</b> <b>{</b> <i>enumerator-list</i> <b>, }</b>

<i>enumerator-list:</i>
   <i>enumerator</i>
   <i>enumerator-list</i> <b>,</b> <i>enumerator</i>

<i>enumerator:</i>
   <i>identifier</i>
   <i>identifier</i> <b>=</b> <i>expression</i>

<i>structure:</i>
   <b>struct</b> <b>{</b> <i>structure-member-list</i> <b>}</b>
   <b>struct</b> <i>identifier</i> <b>{</b> <i>structure-member-list</i> <b>}</b>
   <b>struct</b> <i>path</i>

<i>structure-member-list:</i>
   <i>declaration</i>
   <i>structure-member-list</i> <i>declaration</i>

<i>variable-list:</i>
   <i>variable</i>
   <i>variable-list</i> <b>,</b> <i>variable</i>

<i>variable:</i>
   <i>storage-index</i> <i>identifier</i> <i>dimension</i> <i>initial</i>

<i>dimension:</i>
   <i>dimension-list</i>
   <i>(empty)</i>

<i>dimension-list:</i>
   <b>[ ]</b>
   <b>[</b> <i>expression</i> <b>]</b>
   <i>dimension-list</i> <b>[ ]</b>
   <i>dimension-list</i> <b>[</b> <i>expression</i> <b>]</b>

<i>initial:</i>
   <b>=</b> <i>expression</i>
   <b>=</b> <i>multi-value</i>
   <i>(empty)</i>

<i>multi-value:</i>
   <b>{</b> <i>multi-value-list</i> <b>}</b>
   <b>{</b> <i>multi-value-list</i> <b>, }</b>

<i>multi-value-list:</i>
   <i>expression</i>
   <i>multi-value</i>
   <i>multi-value-list</i> <b>,</b> <i>expression</i>
   <i>multi-value-list</i> <b>,</b> <i>multi-value</i>

<i>function:</i>
   <i>storage-index</i> <i>identifier</i> <b>( )</b> <i>block-statement</i>
   <i>storage-index</i> <i>identifier</i> <b>( void )</b> <i>block-statement</i>
   <i>storage-index</i> <i>identifier</i> <b>(</b> <i>parameter-list</i> <b>)</b> <i>block-statement</i>

<i>parameter-list:</i>
   <i>parameter</i>
   <i>parameter-list</i> <b>,</b> <i>parameter</i>

<i>parameter:</i>
   <i>parameter-specifier</i> <i>parameter-name</i>
   <i>parameter-specifier</i> <i>parameter-name</i> <b>=</b> <i>expression</i>

<i>parameter-specifier:</i>
   <b>int</b>
   <b>str</b>
   <b>bool</b>

<i>parameter-name:</i>
   <i>identifier</i>
   <i>(empty)</i>

<i>manifest-constant:</i>
   <b>enum</b> <i>identifier</i> <b>=</b> <i>expression</i> <b>;</b>

<i>script:</i>
   <b>script</b> <i>script-id</i> <i>script-parameter-list</i> <i>script-type</i>
      <i>script-flag</i> <i>statement</i>

<i>script-id:</i>
   <b>&lt;&lt; 0 &gt;&gt;</b>
   // Parsing of function calls is ignored in the expression because
   // it conflicts with the start of the parameter list.
   <i>expression</i>

<i>script-parameter-list:</i>
   <b>( )</b>
   <b>( void )</b>
   <b>(</b> <i>parameter-list</i> <b>)</b>
   <i>(empty)</i>

<i>script-type:</i>
   <b>open</b>
   <b>respawn</b>
   <b>death</b>
   <b>enter</b>
   <b>pickup</b>
   <b>bluereturn</b>
   <b>redreturn</b>
   <b>whitereturn</b>
   <b>lightning</b>
   <b>unloading</b>
   <b>disconnect</b>
   <b>return</b>
   <b>event</b>
   <i>(empty)</i>

<i>script-flag:</i>
   <i>script-flag-list</i>
   <i>(empty)</i>

<i>script-flag-list:</i>
   <b>net</b>
   <b>clientside</b> 
   <i>script-flag-list</i> <b>net</b>
   <i>script-flag-list</i> <b>clientside</b>

<i>statement:</i>
   <i>block-statement</i>
   <b>if (</b> <i>expression</i> <b>)</b> <i>statement</i>
   <b>if (</b> <i>expression</i> <b>)</b> <i>statement</i> <b>else</b> <i>statement</i>
   <b>switch (</b> <i>expression</i> <b>)</b> <i>statement</i>
   <b>while (</b> <i>expression</i> <b>)</b> <i>statement</i>
   <b>until (</b> <i>expression</i> <b>)</b> <i>statement</i>
   <b>do</b> <i>statement</i> <b>while (</b> <i>expression</i> <b>) ;</b>
   <b>do</b> <i>statement</i> <b>until (</b> <i>expression</i> <b>) ;</b>
   <b>for (</b> <i>for-initialization</i> <i>for-condition</i> <i>for-increment</i> <b>)</b> <i>statement</i>
   <b>break ;</b>
   <b>continue ;</b>
   <b>terminate ;</b>
   <b>suspend ;</b>
   <b>restart ;</b>
   <b>return ;</b>
   <b>return</b> <i>expression</i> <b>;</b>
   <b>return</b> <i>expression</i> <b>:=</b> <i>block-statement</i>
   <b>goto</b> <i>identifier</i> <b>;</b>
   <i>assert-statement</i>
   <i>format-item</i> <b>;</b>
   <i>palette-translation</i> <b>;</b>
   <i>inline-assembly</i>
   <i>expression</i> <b>;</b>
   <i>expression</i> <b>:=</b> <i>block-statement</i>
   <b>;</b>

<i>block-statement:</i>
   <b>{ }</b>
   <b>{</b> <i>block-statement-item-list</i> <b>}</b>

<i>block-statement-item-list:</i>
   <i>block-statement-item</i>
   <i>block-statement-item-list</i> <i>block-statement-item</i>

<i>block-statement-item:</i>
   <i>declaration</i>
   <i>identifier</i> <b>:</b>                   
   <b>case</b> <i>expression</i> <b>:</b>
   <b>default :</b>
   <i>import-statement</i>
   <i>statement</i>

<i>for-initialization:</i>
   <i>declaration</i>
   <i>expression-list</i> <b>;</b>
   <b>;</b>

<i>for-condition:</i>
   <i>expression</i> <b>;</b>
   <b>;</b>

<i>for-increment:</i>
   <i>expression-list</i>
   <i>(empty)</i>

<i>palette-translation:</i>
   <b>createtranslation (</b> <i>expression</i> <b>)</b>
   <b>createtranslation (</b> <i>expression</i> <b>,</b> <i>palette-range-list</i> <b>)</b>

<i>palette-range-list:</i>
   <i>palette-range</i>
   <i>palette-range-list</i> <b>,</b> <i>palette-range</i>

<i>palette-range:</i>
   // Parsing of assignments is ignored in the second expression
   // because it conflicts with the assignment token that follows.
   <i>expression</i> <b>:</b> <i>expression</i> <b>=</b> <i>palette-range-value</i>

<i>palette-range-value:</i>
   <i>expression</i> <b>:</b> <i>expression</i>
   <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>] :</b>
      <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>]</b>

<i>format-item:</i>
   <i>format-cast</i> <b>:=</b> <i>expression</i>
   <i>format-item</i> <b>,</b> <i>format-cast</i> <b>:=</b> <i>expression</i>

<i>assert-statement:</i>
   <b>assert (</b> <i>expression</i> <b>) ;</b>
   <b>assert (</b> <i>expression</i> <b>,</b> <i>string</i> <b>) ;</b>
   <b>static assert (</b> <i>expression</i> <b>) ;</b>
   <b>static assert (</b> <i>expression</i> <b>,</b> <i>string</i> <b>) ;</b>

// The newline character becomes significant for inline-assembly.
// It is the terminating token of a line of inline-assembly code.
<i>inline-assembly:</i>
   <b>&gt;</b> <i>identifier</i> <i>newline</i>
   <b>&gt;</b> <i>identifier</i> <i>inline-assembly-argument-list</i> <i>newline</i>

<i>inline-assembly-argument-list:</i>
   <i>expression</i>
   <i>inline-assembly-argument-list</i> <b>,</b> <i>expression</i>

<i>expression:</i>
   <i>assignment</i>

<i>expression-list:</i>
   <i>expression</i>
   <i>expression-list</i> <b>,</b> <i>expression</i>

<i>assignment:</i>
   <i>conditional</i>
   <i>conditional</i> <b>=</b>   <i>assignment</i>
   <i>conditional</i> <b>+=</b>  <i>assignment</i>
   <i>conditional</i> <b>-=</b>  <i>assignment</i>
   <i>conditional</i> <b>*=</b>  <i>assignment</i>
   <i>conditional</i> <b>/=</b>  <i>assignment</i>
   <i>conditional</i> <b>%=</b>  <i>assignment</i>
   <i>conditional</i> <b>&lt;&lt;=</b> <i>assignment</i>
   <i>conditional</i> <b>&gt;&gt;=</b> <i>assignment</i>
   <i>conditional</i> <b>&=</b>  <i>assignment</i>
   <i>conditional</i> <b>^=</b>  <i>assignment</i>
   <i>conditional</i> <b>|=</b>  <i>assignment</i>

<i>conditional:</i>
   <i>logical-or</i>
   <i>logical-or</i> <b>?</b> <i>expression</i> <b>:</b> <i>conditional</i>
   <i>logical-or</i> <b>? :</b> <i>conditional</i>

<i>logical-or:</i>
   <i>logical-and</i>
   <i>logical-or</i> <b>||</b> <i>logical-and</i>

<i>logical-and:</i>
   <i>bitwise-or</i>
   <i>logical-and</i> <b>&&</b> <i>bitwise-or</i>

<i>bitwise-or:</i>
   <i>bitwise-xor</i>
   <i>bitwise-or</i> <b>|</b> <i>bitwise-xor</i>

<i>bitwise-xor:</i>
   <i>bitwise-and</i>
   <i>bitwise-xor</i> <b>^</b> <i>bitwise-and</i>

<i>bitwise-and:</i>
   <i>equality</i>
   <i>bitwise-and</i> <b>&</b> <i>equality</i>

<i>equality:</i>
   <i>less-than</i>
   <i>equality</i> <b>==</b> <i>less-than</i>
   <i>equality</i> <b>!=</b> <i>less-than</i>

<i>less-than:</i>
   <i>bitwise-shift</i>
   <i>less-than</i> <b>&lt;</b>  <i>bitwise-shift</i>
   <i>less-than</i> <b>&lt;=</b> <i>bitwise-shift</i>
   <i>less-than</i> <b>&gt;</b>  <i>bitwise-shift</i>
   <i>less-than</i> <b>&gt;=</b> <i>bitwise-shift</i>
 
<i>bitwise-shift:</i>
   <i>addition</i>
   <i>bitwise-shift</i> <b>&lt;&lt;</b> <i>addition</i>
   <i>bitwise-shift</i> <b>&gt;&gt;</b> <i>addition</i>

<i>addition:</i>
   <i>multiplication</i>
   <i>addition</i> <b>+</b> <i>multiplication</i>
   <i>addition</i> <b>-</b> <i>multiplication</i>

<i>multiplication:</i>
   <i>prefix</i>
   <i>multiplication</i> <b>*</b> <i>prefix</i>
   <i>multiplication</i> <b>/</b> <i>prefix</i>
   <i>multiplication</i> <b>%</b> <i>prefix</i>

<i>prefix:</i>
   <i>suffix</i>
   <b>++</b> <i>prefix</i>
   <b>--</b> <i>prefix</i>
   <b>-</b>  <i>prefix</i>
   <b>!</b>  <i>prefix</i>
   <b>~</b>  <i>prefix</i>
   <b>*</b>  <i>prefix</i>
   <b>&</b>  <i>prefix</i>

<i>suffix:</i>
   <i>primary</i>
   <i>suffix</i> <b>++</b>
   <i>suffix</i> <b>--</b>
   <i>suffix</i> <b>[</b> <i>expression</i> <b>]</b>
   <i>suffix</i> <b>( )</b>
   <i>suffix</i> <b>(</b> <i>expression-list</i> <b>)</b>
   <i>suffix</i> <b>(</b> <i>format-argument-list</i> <b>)</b>
   <i>suffix</i> <b>(</b> <i>format-argument-list</i> <b>;</b> <i>expression-list</i> <b>)</b>
   <i>suffix</i> <b>( { } )</b>
   <i>suffix</i> <b>( { } ;</b> <i>expression-list</i> <b>)</b>
   <i>suffix</i> <b>.</b>  <i>identifier</i>
   <i>suffix</i> <b>-></b> <i>identifier</i>
   <i>suffix</i> <b>::</b> <i>identifier</i>

<i>primary:</i>
   <i>number</i>
   <i>fractional-number</i>
   <i>string</i>
   <i>character</i>
   <i>identifier</i>
   <i>strcpy</i>
   <b>(</b> <i>expression</i> <b>)</b>
   <b>region</b>
   <b>upmost</b>
   <b>true</b>
   <b>false</b>
   <b>meta</b>

<i>format-argument-list:</i>
   <i>format-cast</i> <b>:</b> <i>expression</i>
   <i>format-argument-list</i> <b>,</b> <i>format-cast</i> <b>:</b> <i>expression</i>

<i>format-cast:</i>
   // Valid value: [abcdfiklnsx]
   <i>identifier</i>

<i>strcpy:</i>
   <b>strcpy ( a:</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>)</b>
   <b>strcpy ( a:</b> <i>expression</i> <b>,</b> <i>expression</i> <b>)</b>

<i>identifier:</i>
   [a-zA-Z_][a-zA-Z0-9_]*

<i>number:</i>
   <i>decimal-number</i>
   <i>octal-number</i>
   <i>hexadecimal-number</i>
   <i>binary-number</i>

<i>decimal-number:</i>
   0|([1-9][0-9_]*)

<i>octal-number:</i>
   0[0-7_]+

<i>hexadecimal-number:</i>
   0[xX][0-9a-fA-F_]*

<i>binary-number:</i>
   0[bB][01_]*

<i>fractional-number:</i>
   <i>decimal-number</i> <b>.</b> <i>decimal-number</i>

<i>string:</i>
   ("<i>string-body</i>")+

<i>string-body:</i>
   (<i>string-escape-sequence</i>|[^<i>string-escape-sequence</i>"])*

<i>string-escape-sequence:</i>
   \n
   \t
   \\
   \"
   \[0-7]([0-7]([0-7])?)?
   \[xX][0-9a-fA-F][0-9a-fA-F]?
   \c(<i>color-code</i>)

<i>color-code:</i>
   [a-v]
   -
   +
   *
   !

<i>character:</i>
   '(<i>character-escape-sequence</i>)'
   '[^<i>character-escape-sequence</i>']'

<i>character-escape-sequence:</i>
   \n
   \t
   \\
   \'
   \[0-7]([0-7]([0-7])?)?
   \[xX][0-9a-fA-F][0-9a-fA-F]?

<i>(empty):</i>
   // The rule is optional.
</pre>

## Keywords

Certain identifiers are reserved by the language and are used in specific ways. They cannot be used as names for your own objects. These identifiers are:

1. `bluereturn`
1. `bool`
1. `break`
1. `case`
1. `clientside`
1. `const`
1. `continue`
1. `createtranslation`
1. `death`
1. `default`
1. `disconnect`
1. `do`
1. `else`
1. `enter`
1. `enum`
1. `false`
1. `for`
1. `function`
1. `global`
1. `goto`
1. `if`
1. `import`
1. `int`
1. `lightning`
1. `net`
1. `open`
1. `pickup`
1. `redreturn`
1. `region`
1. `respawn`
1. `restart`
1. `return`
1. `script`
1. `static`
1. `str`
1. `strcpy`
1. `struct`
1. `suspend`
1. `switch`
1. `terminate`
1. `true`
1. `unloading`
1. `until`
1. `upmost`
1. `void`
1. `while`
1. `whitereturn`
1. `world`

--

The following identifiers are reserved but are not used:

1. `fixed`
1. `special`

--

The following identifiers are no longer reserved and can be used as names for your own objects:

1. `acs_executewait`
1. `define`
1. `encryptstrings`
1. `hudmessage`
1. `hudmessagebold`
1. `include`
1. `libdefine`
1. `library`
1. `log`
1. `nocompact`
1. `nowadauthor`
1. `print`
1. `printbold`
1. `strcpy`
1. `strparam`
1. `wadauthor`

## Other

It is not necessary to `#include "zcommon.acs"` in order to use the boolean literals. The boolean literals `true` and `false` are now keywords. `true` is the value 1, and `false` is the value 0.

--

The following directives are not supported: `#wadauthor` and `#nowadauthor`

--

When multiple strings appear next to each other, they are combined into one. This can be used to break up a long string into smaller parts, making it easier to see the whole string.

```
script 1 open {
   Print( s: "Hello, " "World" "!" ); // Output: Hello, World!
}
```

--

A line of code can be broken up into multiple lines. To break up a line, position your cursor somewhere in the line, type in a backslash character, then press Enter. Make sure no other characters follow the backslash.

```
script 1 open {
   str reallyniceintro = "Hello, World!";
   Print( s: really\
nice\
intro );
}
```