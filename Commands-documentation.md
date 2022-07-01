**List of commands is available below:**

➕ [Composition](#Composition) <br/>
✏️ Editing <br/>
📌 Navigation <br/>
💡 System <br/>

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