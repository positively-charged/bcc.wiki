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