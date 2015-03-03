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
