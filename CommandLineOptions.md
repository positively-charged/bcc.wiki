<h3>Usage</h3>

<pre>
./bcc [<i>options</i>] <i>source-file</i> [<i>object-file</i>]
</pre>

<h4>Options</h4>

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>-acc-err</td>
    <td>On error, create an error file like one created by the acc compiler.</td>
  </tr>
  <tr>
    <td>-acc-stats</td>
    <td>Show compilation statistics like those shown by the acc compiler.</td>
  </tr>
  <tr>
    <td>-h</td>
    <td>Show help information.</td>
  </tr>
  <tr>
    <td>-i <i>directory</i></td>
    <td rowspan="2">Add a directory to search in for files.</td>
  </tr>
  <tr>
    <td>-I <i>directory</i></td>
  </tr>
  <tr>
    <td>-one-column</td>
    <td>Start column position at 1. Default is 0.</td>
  </tr>
  <tr>
    <td>-tab-size&nbsp;<i>size</i></code></td>
    <td>Specify the width of the tab character.</td>
  </tr>
  <tr>
    <td>-strip-asserts</td>
    <td>Do not include asserts in object file. (Asserts will not be executed at run-time.)</td>
  </tr>
  <tr>
    <td>-E</td>
    <td>Do preprocessing only.</td>
  </tr>
  <tr>
    <td>-D <i>name</i></td>
    <td>Create a macro with the specified name. The macro will be defined as <code>1</code>. The macro will only be available during the preprocessing of the main library.</td>
  </tr>
  <tr>
    <td>-x <i>language</i></td>
    <td>Specify the language of the source file. The language must be one of the following:
      <ul>
        <li><b>acs</b> (ACS as defined by the latest version of <a href="https://github.com/rheit/acc">acc</a>)</li>
        <li><b>acs95</b> (ACS as originally defined for Hexen)</li>
        <li><b>bcs</b> (See <a href="#bcs">BCS</a>)</li>
      </ul>
      If a language is not explicitly specified, the compiler will determine the language based on the file extension of the source file. If the file extension is <code>.bcs</code>, the language will be <b>bcs</b>; otherwise, <b>acs</b>.
    </td>
  </tr>
  <tr>
    <td>-l <i>library</i></td>
    <td>Create a link to the specified library. This is the same as: <code>#linklibrary "<i>library</i>"</code></td>
  </tr>
</table>

<h4>Cache options</h4>

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>-cache</td>
    <td>Enable caching of libraries. Only imported libraries are cached.</td>
  </tr>
  <tr>
    <td>-cache-dir <i>directory</i></td>
    <td>Store cache-related files in the specified directory. If one is not specified, a system-default temporary directory will be used.</td>
  </tr>
  <tr>
    <td>-cache-lifetime<br />&nbsp;&nbsp;&nbsp;<i>duration</i></td>
    <td>Keep a library cached for the specified duration. The duration is measured in hours.</td>
  </tr>
  <tr>
    <td>-cache-print</td>
    <td>Show the contents of the cache.</td>
  </tr>
  <tr>
    <td>-cache-clear</td>
    <td>Delete all cached library files.</td>
  </tr>
</table>
