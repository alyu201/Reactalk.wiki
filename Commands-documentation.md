**List of commands is available below:**

➕ [Composition](#Composition) <br/>
✏️ [Editing](#Editing)<br/>
📌 [Navigation](#Navigation)<br/>
💡  [System](#System)<br/>

## Composition
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a760153b-7fff-7b0a-01b1-0ff7ef011f8e"><div dir="ltr" style="margin-left:16.5pt;" align="left">

Description | Voice command | Code
-- | -- | --
Variables (const, let, var) <br/> Defaults naming convention to camel | `Add constant <name>, Add text <value>` <br/> `Add variable <name>, Add text <value>` <br/> `Add let <name>, Add text <value>` | `const <name> = <value>;` <br/> `var <name> = <value>;` <br/> `let <name> = <value>;`
Functions | `Add function <name>, Add text <args>` <br/> `Add constant function <name>, Add text <args>` | `function <name>(<args>) {}` <br/> `const <name> = (<args>) => {}`
Keywords (break, delete, this, etc) | `Add keyword <name>` | `this` \| `delete` \| `break`
Naming conventions (camel, underscore, pascal, one word) | `Add constant camelcase <name>, Add text <value>` <br/> `Add constant underscore <name>, Add text <value>` <br/> `Add constant pascalcase <name>, Add text <value>` <br/> `Add constant one word <name>, Add text <value>` | `const <name> = <value>;` <br/> `var <name> = <value>;` <br/> `let <name> = <value>;` <br/> `const <name> = <value>;`
Comments | `Add comment <sentence>` | `// <sentence>`
For loops | `Add for loop` <br/> `Add text <initial condition> (from <var> equals <value>)` <br/> `Add text <ending condition> (to <value>)` <br/> `Add text <increment condition> (by <value>)` | `for (<initial condition>; <ending condition>; <increment condition>) {}`
For in loops | `Add for in loop` <br/> `Add text <var1_type> <var1>` <br/> `Add text <var2>` | `for (<var1_type> <var1> in <var2>) {}` |  
For of loops | `Add for of loop` <br/> `Add text <var1_type> <var1>` <br/> `Add text <var2>` | `for (<var1_type> <var1> of <var2>) {}` |  
While loops | `Add while <condition>` | `while (<condition>) {}`
If else statements | `Add if <condition>` <br/> `Add else if <condition>` <br/> `Add else` | `if (<condition>) {}` <br/> `else if (<condition>) {}` <br/> `else {}`
Switch statements (defaults to 1 case) | `Add switch <var>` <br/> `Add case <value>` | `switch (<var>) { case <value>: break; }`
Try catch | `Add try catch <error>` | `try {} catch (<error>) {}`
HTML elements (header, footer, nav, p, body, a, ul, ol, li,  img, div, span, headings) | `Add element <name>` <br/> `Add text <attribute_value>` | `<header></header>` <br/> `<footer></footer>` <br/> `<nav></nav>`<br/> `<div></div>` <br/> `<img src=<attribute_value> />`
Import statements | `Add import <library \| component> from <code>` <br/> `Add import <library \| component> as <code>` | `import <library \| component> from <code>` <br/> `import <library \| component> as <code>`
Export statements | `Add export <name>` <br/> `Add export default <name>` | `export <name>` <br/> `export default <name>`
Symbols | `Add symbol <name>` |  
Ternary operator | `Add conditional <condition>` <br/> `Add text <true_code>` <br/> `Add text <false_code>` | `<condition> ? <true_code> : <false_code>`
Indentation / formatting | `Add indent` |  
Newline | `Add newline` |  
Surround with (, {, [, “ <br/> Only after code selection | `Add symbol <round \| square \| curly \| angle \| quotes>` | `(<code>)`<br/> `{<code>}` <br/> `[<code>]` <br/> `<code>` <br/> `“<code>”`
Text | `Add text <sentence>` | `<sentence>`

</div></b><!--EndFragment-->
</body>
</html>

## Editing
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-856c6c8a-7fff-cb43-3ac1-94c26e3a1121"><div dir="ltr" style="margin-left:16.5pt;" align="left">

Description | Voice command | Code
-- | -- | --
Delete characters | `Delete char <number> to <number> from <keyword> <name>` | `something → some`
Delete variables | `Delete const <name>` <br/> `Delete variable <name>` <br/> `Delete let <name>` | `const something = “” → `
Delete lines | `Delete line <number>` | `2 <div></div> → 2 `
Delete functions | `Delete function <name>` <br/> `Delete constant function <name>` | `function <name>() {} → ` <br/> `const <name> = () => {} → `
Delete HTML elements | `Delete element <name>` | `<div></div> → `
Copy/paste variables | `Copy \| paste constant <name>` <br/> `Copy \| paste variable <name>` <br/> `Copy \| paste let <name>` | 
Copy/paste functions | `Copy \| paste function <name>` <br/> `Copy \| paste constant function <name>` |  
Copy/paste elements | `Copy \| paste element <name>` |  
Rename variables | `Rename constant <name>, Add text <name>`<br/> `Rename variable <name>, Add text <name>` <br/> `Rename let <name>, Add text <name>` |  
Refactor functions | `Refactor function/constant function <name>` <br/> `Add text <name>` <br/> `Add text <args>` |  
Refactor HTML elements | `Refactor element <name>` <br/> `Add text <name>` <br/> `Add text <attribute_value>` |  

</div></b><!--EndFragment-->
</body>
</html>

## Navigation
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-31b90472-7fff-7a8b-5d87-2eac8d99a736"><div dir="ltr" style="margin-left:16.5pt;" align="left">

Description | Voice command
-- | --
Move cursor right, left, up and down | `Go up \| down \| left \| right`
Focus on terminal, file | `Focus <name>`
Go to start/end of word | `Go to word <name>` <br/> `Go to start of word <name>` <br/> `Go to end of word <name>`
Go to start/end of line (non-whitespaces) | `Go to line <number>` <br/> `Go to start of line <number>` <br/> `Go to end of line <number>`
Go to start/end of file | `Go to start of file <name>` <br/> `Go to end of file <name>`
Go to start/end of functions | `Go to function <name>` <br/> `Go to start of function <name>`<br/> `Go to end of function <name>`
Go to start/end of HTML elements | `Go to element <name>` <br/> `Go to start of element <name>` <br/> `Go to end of element <name>`
Go to start/end of components | `Go to component <name>` <br/> `Go to start of component <name>` <br/> `Go to end of component <name>`

</div></b><!--EndFragment-->
</body>
</html>

## System
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-869bc0da-7fff-20b6-bdb5-a6507d3dcef1"><div dir="ltr" style="margin-left:16.5pt;" align="left">

Description | Voice command
-- | --
Save files | `Save file`
New / duplicate / delete / rename files <br/> Ignores files with the same name but in different folders | `New file <name> (defaults to current file location)` <br/> `Duplicate file <name>` <br/> `Delete file <name>` <br/> `Rename file <name> to <newName>`
New folder | `New folder <name>`
Open / close files <br/> Ignores files with the same name but in different folders | `Close (defaults to current file)` <br/> `Close file <name>`<br/> `Open file <name>`
Move files | `Move file <name> to <dir name>`
Undo / redo | `Undo \| redo`
Previous / next commands in terminals | `Previous \| next command`
Right / left cursor clicks | `Click (defaults to left click)` <br/> `Right \| left click`
Pause / start the tool | `Start \| stop listening`
Create React App commands <br/> (create project, install dependencies, start application, build for production) | `Run create app <name>` <br/> `Run install ` <br/> `Run start` <br/> `Run build` <br/> `Run stop app`

</div></b><!--EndFragment-->
</body>
</html>