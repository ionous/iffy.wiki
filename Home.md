Welcome to the iffy wiki!

See the sidebar for various pages.

# Progress

## Jan 8, 2021 - Addendum 

As part of writing the new commands, I had to migrate a lot of json story files. I looked for existing tools ( ex. [evanphx/jsonpatch](https://github.com/evanphx/json-patch) or [starcounter-jack](https://github.com/Starcounter-Jack/JSON-Patch) ) but they all seem geared towards transforming pre-defined paths, not expression matched hierarchical ones. So i created [my own](https://github.com/ionous/json-patch). 🙂 

Maybe i just need to do more research, but i think that using json **path** with json **patch** might be a new technique.

## Jan 8, 2021

Long been thinking that having a default rendering for the "code" parts of story file -- so that i don't have to worry about coming up with English-like display of code, and falling short on the Composer display and editing side of things. I've likewise been thinking that [Smalltalk](https://en.wikipedia.org/wiki/Smalltalk#Messages) syntax might be good. ( Even at the start of things whether the whole Composer should *be* Smalltalk. )  And, nicely that would allow [[Templates]] and the Composer to look similar. ( It's almost impossible to write templates right now, because it's not clear what any of the available functions and parameters are. )

One thing that's held me back has been the implication of having to rewrite the template engine to support keyword arguments, and all the questions about handle ordinal vs. keyword args that comes with.

Reading up on [Swift](https://swift.org/documentation/api-design-guidelines/#argument-labels) ( which has its roots in Objective-C, which has its roots in Smalltalk ) I realized that their way of defining function signatures *as* the collection of keyword arguments means iffy template engine wouldn't need anything fundamentally new, "just" some support read selectors and build the signature. Not zero, work but hopefully straightforward enough.

This is all very DSL like, and feels true to the roots of iffy as a direct execution syntax tree written directly in code. The first step is unifying the existing commands into a more reasonable set of [fluent interfaces](https://martinfowler.com/bliki/FluentInterface.html), and tweaking the Composer to support that.

[[bin/21-01-08/groups.png]]

I've reworked all of the top-level commands ( those without return values ) into fluent ones. It drops about 20 unique commands to a set of about 12. A big improvement. 

[[bin/21-01-08/printNonDescript.png]]

The script code is a bit more readable. I'll need to work on getting the rest of the commands ( those that return values ) swapped over, improving the color palette, and its been on my mind to change blocks of code at the model boundary ( mainly tests and checks ) to something more blockly like for it to look right.

[[bin/21-01-08/check.png]]

I haven't touched templating yet to bring it up to par. For now, i feel like i can work with the visuals well enough as is. So, it's probably time to move back to getting real functionality working rather than just moving deck chairs around. Even if the deck chairs are now in a more aesthetically pleasing, and functional pattern.


## Dec 26, 2020

After completing support for records and record lists, iffy is able to handle printing groups of objects in a customizable way. I've ported unit tests for various ways of using grouping from earlier efforts. Grouping has roughly the same flexibility as Infom7. For instance, [Grouping together something](http://inform7.com/book/WI_18_14.html).

[[bin/20-12-26/groups.png]]

Printing groups happens while printing nondescript objects. While everything works, the json format leads to large, virtually unreadable files ( for example [printNonDescript.if](https://github.com/ionous/iffy/blob/master/stories/shared/printNondescript.if) ) and I'm underwhelmed by the Composer too.

[[bin/20-12-26/printNonDescript.png]]

The next steps are either to improve the Composer's display so that i don't go mad trying to write story files, or move on to writing/porting containment ( supporters, containers, rooms, wearable objects, etc. )  