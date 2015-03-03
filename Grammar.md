<pre>
<i>library:</i>
   <i><a href="">region-body</a></i>
   <i><a href="">(empty)</a></i>

<i>region:</i>
   <b>region</b> <i><a href="">region-name</a></i> <b>{</b> <b>}</b>
   <b>region</b> <i><a href="">region-name</a></i> <b>{</b> <i><a href="">region-body</a></i> <b>}</b>

<i>region-name:</i>
   <i><a href="">identifier</a></i>
   <i><a href="">region-name</a></i> <b>::</b> <i><a href="">identifier</a></i>

<i>region-body:</i>
   <i><a href="">region-item</a></i>
   <i><a href="">region-body</a></i> <i><a href="">region-item</a></i>

<i>region-item:</i>
   <i><a href="">region</a></i>
   <i><a href="">import-statement</a></i>
   <i><a href="">directive</a></i>
   <i><a href="">declaration</a></i>
   <i><a href="">script</a></i>
   <b>;</b>