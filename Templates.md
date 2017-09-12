# Templates

Scripts use templates as shorthands for sequences of commands. The templates are compiled into commands -- the runtime never sees them.

## Syntax 
Templates are strings which begin and end with curly-braces. 

    "{example}"

Names of commands or objects with spaces must be used be joined in a mixture of upper and lower case words without using spaces. Not "messy bedroom", but rather: "{messyBedroom}" or "{MessyBedroom}".

## Sayable objects
Object names can be printed quickly and easily.

    ex. c.Cmd("say", "You see the {lantern}.")
    prints: "You see the cast iron lantern."

## Go expressions
Starting a template with "go" executes the named command.

    ex. c.Cmd("say", "{go determine printName lantern}")
    prints: "Cast Iron Lantern"

## If-else 
Not supported yet.

## Cycles, etc.
Not supported yet.

## Builtins 
Not supported yet.
These are commands which do not require "go" to activate them.

    ex. c.Cmd("say", "You can only just make out {a whatever}.")

might print: 

    "You can only just make out a lamp-post.", or
    "You can only just make out Trevor."

Depending on the object in question.

## Uppercase vs Lowercase names

A capitalized name in a template always looks first for an object of that name. For example, if there was an object named "Score", c.Cmd("set text", "story", "status right", "{Score}") would attempt to find it. Using a lowercase "{score}" would cause the template to look first for a property inside of story called score.

**Background**

Even without templates, iffy allows simple string shortcuts. For instance, to get the property "prop" from an object "example", a script can specify: c.Cmd("get", "example", "prop"). The string "example" gets turned into core.Object{"example"} automatically. 

With those shortcuts, casing doesn't matter. "Example" and "example" both work. Templates, however, incorporate the scope of the object in which they are being evaluated, which introduces the possibility of naming conflicts.

Capitalization, therefore, is used to change the manner in which names get evaluated.

## Filters 

Not supported yet.

    ex. c.Cmd("say", "{5 | InWords }")
    prints: "five"

# Templates as properties 

Templates can be used anywhere an "eval" ( TextEval, NumberEval, etc. ) is used. That is to say, they can be used to compute the values of most commands, and they can be attached to object properties ( so long as the property was declared as an eval. )

# Why custom templates?

Since there are many good off-the-shelf template systems capable of formatting text or html, why write a custom solution?

Most interactive fiction stories seem to make do with rather limited templates: no loops, no filters, no blocks, no variables. Instead, these stories rely on selection statements such as "cycle", "shuffle", etc. which vary the output of the template over time.

And yet, most off the shelf systems are heavily focused on loops and blocks, and most do not provide built-in commands for things like cycling. Moreover, most systems do not support adding new multi-part tokens in a standard way, so custom processing would be needed above and beyond the initial integration. 

Basically, the needs of interactive fiction and the needs of text/html templates are a mismatch. 

Additionally:

1. A custom solution allows the runtime to use one style of execution: iffy commands. ( Although, arguably, the ast of a compiled template could be "recompiled" to build iffy commands. )

2. Most template solutions require the full set of objects and their values up front. eg. in a map. The set of possible objects and their values for iffy is its whole world. Although the first version of iffy ( aka sashimi ) did store its objects in a map, it would require fundamental changes to this version to do so. ( Recompiling templates to iffy commands could mitigate this. )

3. Templates often are optimized for execution speed over parsing speed. Since iffy has its own execution engine, we mostly care about parsing speed.

# Why curly braces?

Iffys templates use {} for their bounds. Most template systems use multiple characters, and many use some sort of character preceding the brackets. These things make good sense for templates which consist of large blocks of text. 

Iffy's templates tend to be at most a few lines, and most often just one line. Having templates flow with text rather than standout seems to work better.

Some examples:
* inform \[...\]
* ruby, coffeescript: #{...}
* go, mustache, handlebars: {{ }}
* C#, python: $"... {}"
* perl, php, javascript, etc: ${}; and, many seem to allow either $var or ${expression}

Square brackets are reserved for future use with globs ( see below. )

# Glob matcher

In the future, square brackets will indicate phrase matching much like Inform7.

ex. say "\[ 5 in words \]"

From inform:

    (something - number) in words
    (something - time) in words
    if (c - condition)

Phrases as per the above will be split into a "glob list". Each element in the list contains a word, and an optional a list of continuing words or a terminal symbol. Each list is sorted by element word. There is a special element ( the glob ) with the word "*", which matches any series of word. The glob can have type filters which are applied a phrase has been matched.

Matching involves splitting a phrase into tokens ( whitespace separated ), and scanning through the glob list, recursively descending with each matched word. ( To match a glob, eat a token, test the remaining tokens, and continue on until a match has been found. )  The results of matching are the set of gobbled tokens for each glob, and the terminal symbol of the token series.

The results are then adapted to the existing express token structure.