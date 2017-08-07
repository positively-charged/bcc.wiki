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

### Using BCC with SLADE

[SLADE](https://github.com/sirjuddington/SLADE) supports using BCC as an ACS compiler. The following sections describe how to make SLADE use BCC. 

#### Prelude

Before we set up BCC with SLADE, we need to do a couple of things:

1. Get the latest version of BCC

   Download the [latest version](https://github.com/wormt/bcc/releases/latest) of BCC. Create a new folder, naming it whatever you want. Then extract the contents of the ZIP file into the folder you just created. 
1. Set up the zcommon.acs files

   In your BCC folder, make sure the `lib\acs\` folder contains the zcommon.acs files. You can get the latest version of the zcommon.acs files here: <p>
   * [zcommon.acs](https://github.com/rheit/acc/blob/master/zcommon.acs)
   * [zspecial.acs](https://github.com/rheit/acc/blob/master/zspecial.acs)
   * [zdefs.acs](https://github.com/rheit/acc/blob/master/zdefs.acs)
   * [zwvars.acs](https://github.com/rheit/acc/blob/master/zwvars.acs)

#### Setting up BCC with SLADE

The following steps describe how to configure SLADE to use BCC:

<ol>
  <li>Start SLADE</li>
  <li>Open the SLADE Preferences window</li>
  <li>Open the Scripting page, then open the ACS page</li>
  <li>Press the Browse button, then go to your BCC folder and select the BCC executable file</li>
  <li>Press Apply</li>
</ol>

#### Compiling BCS code

By default, SLADE will execute BCC in ACS mode. At the time of this writing, using the latest available version of SLADE ([3.1.2 beta 4](https://github.com/sirjuddington/SLADE/releases/tag/3.1.2_b4)), there is no proper way to pass command-line arguments to a compiler, which is needed in order to select the BCS mode. There is a hacky way of making SLADE compile BCS code. The following steps describe the procedure:

<ol>
  <li>Make sure SLADE is closed</li>
  <li>
    Open the SLADE configuration file
    <p>On my Windows machine, the configuration file is located at the following path, where <i>account</i> is my account name:</p>
    <pre>C:\Users\<i>acount</i>\AppData\Roaming\SLADE3\slade3.cfg</pre>
  </li>
  <li>
    In the configuration file, locate the line for the <code>path_acc_libs</code> configuration parameter
    <p>The line will look similar to the following: </p>
    <pre>path_acc_libs                    ""</pre>
    <p>There might be data between the quotation marks. This is fine. You can proceed to the next step.</p>
  </li>
  <li>
    Add <code>.\" -x bcs -one-column -i \".</code> between the quotation marks
    <p>The line should now look like this:</p>
    <pre>path_acc_libs                    ".\" -x bcs -one-column -i \"."</pre>
    <p>If there is already data between the quotation marks, then go to the end of the data, add a <code>;</code>, then add the above data. The line should then look like this:</p>
    <pre>path_acc_libs                    "some_other_data;.\" -x bcs -one-column -i \"."</pre>
    <p><em>Optional:</em> if you want to pass more arguments to the compiler, add them after the <code>-one-column</code> argument.</p>
  </li>
  <li>Save and close the configuration file</li>
  <li>Start SLADE</li>
</ol>

##### Removing the hack

1. Start SLADE
1. Open the SLADE Preferences window
1. Open the Scripting page, then open the ACS page
1. In the Include Paths section, select the entry which has the following value: `".\" -x bcs -one-column -i \"."`
1. Press Remove
1. Press Apply
1. Restart SLADE
