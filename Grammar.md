The grammar of the BCS language is shown below. For the common user, this information might not be very useful. This information is targeted more towards compiler and tool writers, or for the curious user.

The <i>`(empty)`</i> terminal indicates that the rule is optional. `//` denotes the start of a one-line comment.

<pre>
<i>module:</i>
   <i>module-body</i>

<i>module-body:</i>
   <i>module-item-list</i>
   <i>(empty)</i>

<i>module-item-list:</i>
   <i>module-item</i>
   <i>module-item-list</i> <i>module-item</i>

<i>module-item:</i>
   <i>pseudo-directive</i>
   <i>namespace-member</i>

// The names of pseudo directives are context-sensitive keywords.
<i>pseudo-directive:</i>
   <b># include</b> <i>string</i>
   <b># import</b> <i>string</i>
   <b># library</b> <i>string</i>
   <b># linklibrary</b> <i>string</i>
   <b># define</b> <i>identifier</i> <i>expression</i>
   // The zcommon.acs file #defines `true` and `false`. In BCS, `true` and
   // `false` are keywords, so a syntax error will be generated when #including
   // the zcommon.acs file. To support the inclusion of the zcommon.acs file,
   // ignore the #defines of `true` and `false`.
   <b># define true 1</b>
   <b># define false 0</b>
   <b># libdefine</b> <i>identifier</i> <i>expression</i>
   <b># encryptstrings</b>
   <b># nocompact</b>
   <b># wadauthor</b>
   <b># nowadauthor</b>
   <b># region</b>
   <b># endregion</b>

<i>namespace:</i>
   <i>namespace-header</i> <b>{</b> <i>namespace-member-list</i> <b>}</b>
   <i>namespace-header</i> <b>{ }</b>

<i>namespace-header:</i>
   <i>namespace-visibility</i> <b>strict namespace</b>
   <i>namespace-visibility</i> <b>strict namespace</b> <i>namespace-name</i>
   <i>namespace-visibility</i> <b>namespace</b> <i>namespace-name</i>
   <b>private namespace</b>

<i>namespace-visibility:</i>
   <b>private</b>
   <i>(empty)</i>

<i>namespace-name:</i>
   <i>identifier</i>
   <i>namespace-name</i> <b>.</b> <i>identifier</i>

<i>namespace-member-list:</i>
   <i>namespace-member</i>
   <i>namespace-member-list</i> <i>namespace-member</i>

<i>namespace-member:</i>
   <i>namespace</i>
   <i>using</i>
   <i>declaration</i>
   <i>script</i>
   <i>special</i>
   <b>;</b>

<i>using:</i>
   <b>using</b> <i>path</i> <b>;</b> // Makes every object in the namespace available.
   <b>using</b> <i>path</i> <b>:</b> <i>import-list</i> <b>;</b>

<i>path:</i>
   <b>upmost</b> // Upmost namespace.
   <b>namespace</b> // Current namespace.
   <i>identifier</i>
   <i>path</i> <b>.</b> <i>identifier</i>

<i>import-list:</i>
   <i>import-item</i>
   <i>import-list</i> <b>,</b> <i>import-item</i>

<i>import-item:</i>
   <b>enum</b> <i>import-name</i>
   <b>enum</b> <i>import-name</i> <b>=</b> <i>import-name</i>
   <b>struct</b> <i>import-name</i>
   <b>struct</b> <i>import-name</i> <b>=</b> <i>import-name</i>
   <i>type-name</i>
   <i>type-name</i> <b>=</b> <i>type-name</i>
   <i>identifier</i>
   <i>identifier</i> <b>=</b> <i>identifier</i>

<i>import-name:</i>
   <i>identifier</i>
   <i>type-name</i>

<i>declaration:</i>
   <i>specifier-declaration</i>
   <i>object-declaration</i>

<i>specifier-declaration:</i>
   <i>specifier-visibility</i> <i>enumeration</i> <b>;</b>
   <i>specifier-visibility</i> <i>structure</i> <b>;</b>
   <i>specifier-visibility</i> <i>type-alias</i> <b>;</b>

<i>specifier-visibility:</i>
   <b>private</b>
   <i>(empty)</i>

<i>enumeration:</i>
   <b>enum</b> <i>enumeration-name</i> <i>enumeration-base</i> <i>enumeration-body</i>

<i>enumeration-name:</i>
   <i>identifier</i>
   <i>type-name</i>
   <i>(empty)</i>

<i>enumeration-base:</i>
   <b>:</b> <i>enumeration-base-type</i>
   <i>(empty)</i>

<i>enumeration-base-type:</i>
   <b>int</b>
   <b>fixed</b>
   <b>bool</b>
   <b>str</b>

<i>enumeration-body:</i>
   <b>{</b> <i>enumerator-list</i> <b>}</b>
   <b>{</b> <i>enumerator-list</i> <b>, }</b>

<i>enumerator-list:</i>
   <i>enumerator</i>
   <i>enumerator-list</i> <b>,</b> <i>enumerator</i>

<i>enumerator:</i>
   <i>identifier</i>
   <i>identifier</i> <b>=</b> <i>expression</i>

<i>structure:</i>
   <b>struct</b> <i>structure-name</i> <b>{</b> <i>structure-member-list</i> <b>}</b>

<i>structure-name:</i>
   <i>identifier</i>
   <i>(empty)</i>

<i>structure-member-list:</i>
   <i>structure-member</i>
   <i>structure-member-list</i> <i>structure-member</i>

<i>structure-member:</i>
   <i>extended-specifier</i> <i>reference</i> <i>structure-member-instance-list</i> <b>;</b>

<i>structure-member-instance-list:</i>
   <i>structure-member-instance</i>
   <i>structure-member-instance-list</i> <b>,</b> <i>structure-member-instance</i>

<i>structure-member-instance:</i>
   <i>identifier</i>
   <i>identifier</i> <i>dimension-list</i>

<i>object-declaration:</i>
   <i>visibility</i> <i>variable</i>
   <i>visibility</i> <i>function</i>

<i>visibility:</i>
   <b>private</b>
   <b>extern</b>
   <b>static</b>
   <i>(empty)</i>

<i>variable:</i>
   <i>storage</i> <i>extended-specifier</i> <i>reference</i> <i>instance-list</i> <b>;</b>
   <i>auto</i> <i>auto-instance-list</i> <b>;</b>

<i>storage:</i>
   <b>world</b>
   <b>global</b>
   <i>(empty)</i>

<i>storage-index:</i>
   <i>decimal-number</i> <b>:</b>
   <i>(empty)</i>

<i>auto:</i>
   <b>auto</b>
   <b>auto enum</b>

<i>extended-specifier:</i>
   <i>enumeration</i>
   <i>structure</i>
   <i>specifier</i>

<i>specifier:</i>
   <b>raw</b>
   <b>int</b>
   <b>fixed</b>
   <b>bool</b>
   <b>str</b>
   <b>void</b>
   <b>enum</b> <i>path</i>
   <b>struct</b> <i>path</i>
   <i>type-name</i>

<i>reference:</i>
   <i>reference-structure</i>
   <i>reference-structure</i> <i>reference-list</i>
   <i>reference-list</i>
   <i>(empty)</i>

<i>reference-structure:</i>
   <i>reference-storage</i> <i>reference-marker</i>

<i>reference-storage:</i>
   <i>reference-storage-name</i>
   <i>reference-storage-name</i> <b>:</b> <i>decimal-number</i>
   <i>(empty)</i>

<i>reference-storage-name:</i>
   <b>world</b>
   <b>global</b>

<i>reference-marker:</i>
   <b>&</b>
   <b>?</b>

<i>reference-list:</i>
   <i>reference-item</i>
   <i>reference-item</i> <i>reference-list</i>

<i>reference-item:</i>
   <i>reference-storage</i> <i>dimension-list</i> <i>reference-marker</i>
   <b>(</b> <i>parameter-list-declaration</i> <b>)</b> <i>reference-marker</i>

<i>instance-list:</i>
   <i>instance</i>
   <i>instance-list</i> <b>,</b> <i>instance</i>

<i>instance:</i>
   <i>instance-name</i>
   <i>instance-name</i> <b>=</b> <i>initializer</i>
   <i>instance-name</i> <i>dimension-list</i>
   <i>instance-name</i> <i>dimension-list</i> <b>=</b> <i>initializer</i>

<i>instance-name:</i>
   <i>storage-index</i> <i>identifier</i>

<i>auto-instance-list:</i>
   <i>auto-instance</i>
   <i>auto-instance-list</i> <i>auto-instance</i>

<i>auto-instance:</i>
   <i>identifier</i> <b>=</b> <i>initializer</i>

<i>dimension-list:</i>
   <b>[</b> <i>expression</i> <b>]</b>
   <b>[ ]</b>
   <i>dimension-list</i> <b>[</b> <i>expression</i> <b>]</b>
   <i>dimension-list</i> <b>[ ]</b>

<i>initializer:</i>
   <i>expression</i>
   <i>braced-initializer</i>

<i>braced-initializer:</i>
   <b>{</b> <i>initializer-list</i> <b>}</b>
   <b>{</b> <i>initializer-list</i> <b>, }</b>

<i>initializer-list:</i>
   <i>initializer</i>
   <i>initializer-list</i> <b>,</b> <i>initializer</i>

<i>function:</i>
   <i>function-keyword</i> <i>function-return</i> <i>identifier</i> <b>(</b>
      <i>parameter-list-declaration</i> <b>)</b> <i>function-body</i>

<i>function-keyword:</i>
   <b>function</b>
   <i>(empty)</i>

<i>function-return:</i>
   <i>extended-specifier</i> <i>reference</i>
   <i>auto</i>

<i>parameter-list-declaration:</i>
   <i>parameter-list</i>
   <b>void</b>
   <i>(empty)</i>

<i>parameter-list:</i>
   <i>parameter</i>
   <i>parameter-list</i> <b>,</b> <i>parameter</i>

<i>parameter:</i>
   <i>specifier</i> <i>parameter-name</i> <i>parameter-initializer</i>

<i>parameter-name:</i>
   <i>identifier</i>
   <i>(empty)</i>

<i>function-body:</i>
   <i>block-statement</i>
   <b>;</b>

<i>type-alias:</i>
   <b>typedef</b> <i>extended-specifier</i> <i>reference</i> <i>type-alias-instance-list</i>
   <b>typedef</b> <i>function-keyword</i> <i>function-return</i> <i>type-name</i> <b>(</b>
      <i>parameter-list-declaration</i> <b>)</b>

<i>type-alias-instance-list:</i>
   <i>type-alias-instance</i>
   <i>type-alias-instance-list</i> <b>,</b> <i>type-alias-instance</i>

<i>type-alias-instance:</i>
   <i>type-name</i> <i>dimension-list</i>
   <i>type-name</i>

<i>script:</i>
   <b>script</b> <i>script-tag</i> <i>script-parameter-parentheses</i> <i>script-type</i>
      <i>script-flag</i> <i>statement</i>

<i>script-tag:</i>
   <b><< 0 >></b>
   // When reading the script number, function calls are not parsed because
   // they conflict with the start of the parameter list.
   <i>expression</i>

<i>script-parameter-parentheses:</i>
   <b>(</b> <i>script-parameter-list</i> <b>)</b>
   <b>( void )</b>
   <b>( )</b>
   <i>(empty)</i>

<i>script-parameter-list:</i>
   <i>script-parameter</i>
   <i>script-parameter-list</i> <b>,</b> <i>script-parameter</i>

<i>script-parameter:</i>
   <i>script-parameter-type</i> <i>identifier</i>
   <i>script-parameter-type</i>

<i>script-parameter-type:</i>
   <b>raw</b>
   <b>int</b>

// The script types are context-sensitive keywords. 
<i>script-type:</i>
   <b>bluereturn</b>
   <b>death</b>
   <b>disconnect</b>
   <b>enter</b>
   <b>event</b>
   <b>kill</b>
   <b>lightning</b>
   <b>open</b>
   <b>pickup</b>
   <b>redreturn</b>
   <b>reopen</b>
   <b>respawn</b>
   <b>return</b>
   <b>unloading</b>
   <b>whitereturn</b>
   <i>(empty)</i>

// The script flags are context-sensitive keywords. 
<i>script-flag:</i>
   <i>script-flag</i> <b>net</b>
   <i>script-flag</i> <b>clientside</b>
   <i>(empty)</i>

<i>special:</i>
   <b>special</b> <i>special-list</i> <b>;</b>

<i>special-list:</i>
   <i>special-item</i>
   <i>special-list</i> <b>,</b> <i>special-item</i>

<i>special-item:</i>
   <i>special-sign</i> <i>decimal-number</i> <b>:</b> <i>identifier</i> <b>(</b> <i>special-parameter-list</i> <b>)</b>
      <i>special-return</i>

<i>special-sign:</i>
   <b>-</b> // If '-' is specified, the item is an extension function. Otherwise, the
     // item is an action-special.
   <i>(empty)</i>

<i>special-parameter-list:</i>
   <i>special-parameter-list-minmax</i>
   <i>special-parameter-list-type</i>
   <i>(empty)</i>

<i>special-parameter-list-minmax:</i>
   <i>decimal-number</i> // Maximum parameters.
   <i>decimal-number</i> <b>,</b> <i>decimal-number</i> // Minimum parameters, ',',
                                   // maximum parameters.

<i>special-parameter-list-type:</i>
   // Required parameters, ';', optional parameters. 
   <i>special-parameter-list</i> <b>;</b> <i>special-parameter-list</i>
   <b>;</b> <i>special-parameter-list</i>

<i>special-parameter-list:</i>
   <i>special-parameter-type</i>
   <i>special-parameter-list</i> <b>,</b> <i>special-parameter-type</i>

<i>special-parameter-type:</i>
   <b>raw</b>
   <b>int</b>
   <b>fixed</b>
   <b>bool</b>
   <b>str</b>

<i>special-return:</i>
   <b>:</b> <i>special-return-type</i>
   <i>(empty)</i>

<i>special-return-type:</i>
   <b>raw</b>
   <b>int</b>
   <b>fixed</b>
   <b>bool</b>
   <b>str</b>
   <b>void</b>

<i>statement:</i>
   <i>local-declaration</i>
   <i>local-using</i>
   <i>block-statement</i>
   <i>if-statement</i>
   <i>switch-statement</i>
   <i>case-label</i>
   <i>while-statement</i>
   <i>do-statement</i>
   <i>for-statement</i>
   <i>foreach-statement</i>
   <i>jump-statement</i>
   <i>script-jump-statement</i>
   <i>return-statement</i>
   <i>goto-statement</i>
   <i>label</i>
   <i>palette-translation</i>
   <i>assert</i>
   <i>buildmsg</i>
   <i>inline-assembly</i>
   <i>empty-statement</i>
   <i>expression-statement</i>

<i>statement-list:</i>
   <i>statement</i>
   <i>statement-list</i> <i>statement</i>

<i>local-declaration:</i>
   <i>let</i> <i>declaration</i>

<i>local-using:</i>
   <i>let</i> <i>using</i>

<i>let:</i>
   <b>let</b>
   <i>(empty)</i>

<i>block-statement:</i>
   <b>{</b> <i>statement-list</i> <b>}</b>
   <b>{ }</b>

<i>if-statement:</i>
   <b>if (</b> <i>expression</i> <b>)</b> <i>statement</i>
   <b>if (</b> <i>expression</i> <b>)</b> <i>statement</i> <b>else</b> <i>statement</i>

<i>condition:</i>
   <i>condition-variable</i>
   <i>expression</i>

<i>condition-variable:</i>
   <i>let</i> <i>specifier</i> <i>identifier</i> <b>=</b> <i>initializer</i>
   <i>let</i> <b>auto</b> <i>identifier</i> <b>=</b> <i>initializer</i>

<i>heavy-condition:</i>
   <i>condition-variable</i>
   <i>condition-variable</i> <b>;</b> <i>expression</i>
   <i>expression</i>

<i>switch-statement:</i>
   <b>switch (</b> <i>heavy-condition</i> <b>)</b> <i>statement</i>

<i>case-label:</i>
   <b>case</b> <i>expression</i> <b>:</b>
   <b>default :</b>

<i>while-statement:</i>
   <b>while (</b> <i>condition</i> <b>)</b> <i>statement</i>
   <b>until (</b> <i>condition</i> <b>)</b> <i>statement</i>

<i>do-statement:</i>
   <b>do</b> <i>statement</i> <b>while (</b> <i>expression</i> <b>) ;</b>
   <b>do</b> <i>statement</i> <b>until (</b> <i>expression</i> <b>) ;</b>

<i>for-statement:</i>
   <b>for (</b> <i>for-initialization</i> <i>for-condition</i> <i>for-post</i> <b>)</b> <i>statement</i>

<i>for-initialization:</i>
   <i>let</i> <i>variable</i>
   <i>expression-list</i> <b>;</b>
   <b>;</b>

<i>for-condition:</i>
   <i>condition</i> <b>;</b>
   <b>;</b>

<i>for-post:</i>
   <i>expression-list</i>
   <i>(empty)</i>

<i>foreach-statement:</i>
   <b>foreach (</b> <i>foreach-item</i> <i>expression</i> <b>)</b> <i>statement</i>

<i>foreach-item:</i>
   <i>foreach-variable</i> <b>;</b>
   <i>foreach-variable</i> <b>;</b> <i>foreach-variable</i> <b>;</b>
   <i>foreach-variable</i> <b>,</b> <i>identifier</i> <b>;</b>

<i>foreach-variable:</i>
   <i>let</i> <i>specifier</i> <i>identifier</i>
   <i>let</i> <b>auto</b> <i>identifier</i>

<i>jump-statement:</i>
   <b>break ;</b>
   <b>continue ;</b>

<i>script-jump-statement:</i>
   <b>terminate ;</b>
   <b>suspend ;</b>
   <b>restart ;</b>

<i>return-statement:</i>
   <b>return ;</b>
   <b>return</b> <i>expression</i> <b>;</b>
   <b>return</b> <i>buildmsg</i>

<i>goto-statement:</i>
   <b>goto</b> <i>identifier</i> <b>;</b>

<i>label:</i>
   <i>identifier</i> <b>:</b>

<i>palette-translation:</i>
   <b>createtranslation (</b> <i>expression</i> <b>)</b>
   <b>createtranslation (</b> <i>expression</i> <b>,</b> <i>palette-range-list</i> <b>)</b>

<i>palette-range-list:</i>
   <i>palette-range</i>
   <i>palette-range-list</i> <b>,</b> <i>palette-range</i>

<i>palette-range:</i>
   // NOTE: Assignment is not parsed in the second expression because it will
   // conflict with the following assignment token.
   <i>expression</i> <b>:</b> <i>expression</i> <b>=</b> <i>palette-range-value</i>

<i>palette-range-value:</i>
   <i>expression</i> <b>:</b> <i>expression</i>
   <i>palette-range-rgb</i>
   <b>%</b> <i>palette-range-rgb</i>
   <b>#</b> <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>]</b>
   <b>@</b> <i>expression</i> <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>]</b>
   
<i>palette-range-rgb:</i>
   <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>] :</b>
      <b>[</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>]</b>

<i>assert:</i>
   <b>assert (</b> <i>expression</i> <b>) ;</b>
   <b>assert (</b> <i>expression</i> <b>,</b> <i>string</i> <b>) ;</b>
   <b>static assert (</b> <i>expression</i> <b>) ;</b>
   <b>static assert (</b> <i>expression</i> <b>,</b> <i>string</i> <b>) ;</b>

<i>buildmsg:</i>
   <b>buildmsg (</b> <i>expression</i> <b>)</b> <i>block-statement</i>

// The newline character becomes significant for inline-assembly.
// It is the terminating token of a line of inline-assembly code.
<i>inline-assembly:</i>
   <b>&gt;</b> <i>inline-assembly-opcode</i> <i>newline</i>
   <b>&gt;</b> <i>inline-assembly-opcode</i> <i>inline-assembly-argument-list</i> <i>newline</i>

<i>inline-assembly-opcode:</i>
   <i>identifier</i>
   <b>terminate</b>
   <b>restart</b>
   <b>suspend</b>
   <b>goto</b>

<i>inline-assembly-argument-list:</i>
   <i>expression</i>
   <i>inline-assembly-argument-list</i> <b>,</b> <i>expression</i>

<i>inline-assembly-argument:</i>
   <i>number</i>
   <i>identifier</i>
   <i>string</i>
   <b>(</b> <i>expression</i> <b>)</b>

<i>empty-statement:</i>
   <b>;</b>

<i>expression-statement:</i>
   <i>expression-list</i> <b>;</b>

<i>expression-list:</i>
   <i>expression</i>
   <i>expression-list</i> <b>,</b> <i>expression</i>

<i>expression:</i>
   <i>assignment</i>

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

<i>equal:</i>
   <i>less-than</i>
   <i>equal</i> <b>==</b> <i>less-than</i>
   <i>equal</i> <b>!=</b> <i>less-than</i>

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
   <b>+</b>  <i>prefix</i>
   <b>!</b>  <i>prefix</i>
   <b>~</b>  <i>prefix</i>

<i>suffix:</i>
   <i>primary</i>
   <i>suffix</i> <b>++</b>
   <i>suffix</i> <b>--</b>
   <i>suffix</i> <b>[</b> <i>expression</i> <b>]</b>
   <i>suffix</i> <i>call</i>
   <i>suffix</i> <b>.</b> <i>identifier</i>
   <i>suffix</i> <b>! !</b>

<i>call:</i>
   <b>( )</b>
   <b>(</b> <i>expression-list</i> <b>)</b>
   <b>(</b> <i>format-item-list</i> <b>)</b>
   <b>(</b> <i>format-item-list</i> <b>;</b> <i>expression-list</i> <b>)</b>

<i>format-item-list:</i>
   <i>format-item</i>
   <i>format-item-list</i> <b>,</b> <i>format-item</i>

<i>format-item:</i>
   <i>format-cast</i> <b>:</b> <i>expression</i>
   <i>format-item-array</i>

<i>format-cast:</i>
   // Valid value: [abcdfiklnsx]
   <i>identifier</i>

<i>format-item-array:</i>
   <b>a :</b> <i>expression</i>
   <b>a : (</b> <i>expression</i> <b>)</b>
   <b>a : (</b> <i>expression</i> <b>,</b> <i>expression</i> <b>)</b>
   <b>a : (</b> <i>expression</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>)</b>

<i>primary:</i>
   <i>strcpy</i>
   <i>memcpy</i>
   <i>conversion</i>
   <i>parentheses</i>
   <i>identifier</i>
   <i>number</i>
   <i>string</i>
   <i>character</i>
   <b>upmost</b>
   <b>namespace</b>
   <b>true</b>
   <b>false</b>
   <b>null</b>

<i>strcpy:</i>
   <b>strcpy</b> <i>strcpy-call</i>

<i>strcpy-call:</i>
   <b>(</b> <i>strcpy-source-argument</i> <b>,</b> <i>expression</i> <b>)</b>
   <b>(</b> <i>strcpy-source-argument</i> <b>,</b> <i>expression</i> <b>,</b> <i>expression</i> <b>)</b>

<i>strcpy-source-argument:</i>
   <i>format-item-array</i>
   <i>expression</i>

<i>memcpy:</i>
   <b>memcpy</b> <i>strcpy-call</i>

<i>conversion:</i>
   <b>int (</b> <i>expression</i> <b>)</b>
   <b>fixed (</b> <i>expression</i> <b>)</b>
   <b>bool (</b> <i>expression</i> <b>)</b>
   <b>str (</b> <i>expression</i> <b>)</b>

<i>parentheses:</i>
   <i>cast</i>
   <i>compound-literal</i>
   <i>function-literal</i>
   <b>(</b> <i>expression</i> <b>)</b>

<i>cast:</i>
   <b>( raw )</b> <i>prefix</i>
   <b>( int )</b> <i>prefix</i>
   <b>( fixed )</b> <i>prefix</i>
   <b>( bool )</b> <i>prefix</i>
   <b>( str )</b> <i>prefix</i>

<i>compound-literal:</i>
   <b>(</b> <i>compound-literal-static</i> <i>specifier</i> <b>)</b> <i>braced-initializer</i>
   <b>(</b> <i>compound-literal-static</i> <i>specifier</i> <i>dimension-list</i> <b>)</b>
      <i>braced-initializer</i>
   <b>(</b> <i>compound-literal-static</i> <i>specifier</i> <i>dimension-list</i> <b>)</b> <i>string</i>

<i>compound-literal-static:</i>
   <b>static</b>
   <i>(empty)</i>

<i>function-literal:</i>
   <b>(</b> <i>function-literal-header</i> <b>)</b> <i>block-statement</i>

<i>function-literal-header:</i>
   <i>function-literal-static</i> <i>function-keyword</i> <i>function-literal-return</i> <b>(</b>
      <i>parameter-list-declaration</i> <b>)</b>

<i>function-literal-static:</i>
   <b>static</b>
   <i>(empty)</i>

<i>function-literal-return:</i>
   <i>specifier</i>
   <i>auto</i>

<i>identifier:</i>
   [a-zA-Z_][a-zA-Z0-9_]*

<i>type-name:</i>
   (([a-zA-Z_][a-zA-Z0-9_]*)?[a-z_])?T

<i>number:</i>
   <i>binary-number</i>
   <i>octal-number</i>
   <i>decimal-number</i>
   <i>hexadecimal-number</i>
   <i>fixed-point-number</i>
   <i>radix-number</i>

<i>binary-number:</i>
   0[bB][0-1]+([']?[0-1]+)*

<i>octal-number:</i>
   0[oO][0-7]+([']?[0-7]+)*

<i>decimal-number:</i>
   [0-9]+([']?[0-9]+)*

<i>hexadecimal-number:</i>
   0[xX]([']?[0-9a-fA-F])*

<i>fractional-number:</i>
   [0-9]+([']?[0-9]+)*[.]([0-9]+([']?[0-9]+)*)?

<i>radix-number:</i>
   [0-9]+([']?[0-9]+)*[_rR]([']?[0-9a-zA-Z]+)*

<i>string:</i>
   "([^\\"]|\\.)*"

<i>character:</i>
   '.'
   ' <i>character-escape-sequence</i> '

<i>character-escape-sequence:</i>
   \\a
   \\b
   \\n
   \\t
   \\v
   \\f
   \\r
   \\'
   \\\\
   \\[oO][0-7]+
   \\[xX][0-9a-fA-F]+

<i>newline:</i>
   // Newline character

comment:
   [/][/][^\n]+ // Single-line comment.
   [/][*]([^*]*[*]+)+[/] // Multi-line comment.

<i>(empty):</i>
   // The rule is optional.
</pre>

##### Keywords

Certain identifiers are reserved by the language and are used in specific ways. They cannot be used as names for your own objects. These identifiers are:

1. `assert`
1. `auto`
1. `bool`
1. `break`
1. `buildmsg`
1. `case`
1. `const`
1. `continue`
1. `createtranslation`
1. `default`
1. `do`
1. `else`
1. `enum`
1. `extern`
1. `false`
1. `fixed`
1. `for`
1. `foreach`
1. `function`
1. `global`
1. `goto`
1. `if`
1. `int`
1. `let`
1. `memcpy`
1. `namespace`
1. `null`
1. `private`
1. `raw`
1. `restart`
1. `return`
1. `script`
1. `special`
1. `static`
1. `str`
1. `strcpy`
1. `strict`
1. `struct`
1. `suspend`
1. `switch`
1. `terminate`
1. `true`
1. `typedef`
1. `until`
1. `upmost`
1. `using`
1. `void`
1. `while`
1. `world`

##### Context-sensitive keywords

The following identifiers are keywords only in specific places:

1. `bluereturn`
1. `clientside`
1. `death`
1. `define`
1. `disconnect`
1. `encryptstrings`
1. `endregion`
1. `enter`
1. `event`
1. `import`
1. `include`
1. `kill`
1. `libdefine`
1. `library`
1. `lightning`
1. `linklibrary`
1. `net`
1. `nocompact`
1. `nowadauthor`
1. `open`
1. `pickup`
1. `redreturn`
1. `region`
1. `reopen`
1. `respawn`
1. `unloading`
1. `wadauthor`
1. `whitereturn`

##### Special identifiers that are usable as normal identifiers in BCS

Some identifiers that are known to have a special meaning in ACS and BCS can also be used as normal identifiers. You can use these identifiers as names for your objects. These identifiers are:

1. `acs_executewait`
1. `acs_namedexecutewait`
1. `bluereturn`
1. `clientside`
1. `death`
1. `define`
1. `disconnect`
1. `encryptstrings`
1. `endregion`
1. `enter`
1. `event`
1. `hudmessage`
1. `hudmessagebold`
1. `import`
1. `include`
1. `kill`
1. `libdefine`
1. `library`
1. `lightning`
1. `linklibrary`
1. `log`
1. `net`
1. `nocompact`
1. `nowadauthor`
1. `open`
1. `pickup`
1. `print`
1. `printbold`
1. `redreturn`
1. `region`
1. `reopen`
1. `respawn`
1. `strparam`
1. `unloading`
1. `wadauthor`
1. `whitereturn`
