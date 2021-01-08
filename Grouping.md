Grouping objects for printing is a feature all of its own. 

## Comparison to Inform

Inform uses the following activities to group and print objects:

* Printing the name of something
* Printing the plural name of something
* Printing a number of something 
* Listing contents of something
* Grouping together something

In Inform, "grouping together" is activity which occurs while listing contents in the presence of the phrase "group [description of objects] together (giving articles|as "text")". 

Deciding whether an object is part of a group involves "adjectives". The simplest adjective is a class name ( "group utensils together" ), but by using definitions they can become fairly complex. ( "Definition: a thing is interesting if it is not dull. Group interesting things together." )

Different descriptions can target the same group if they use the same "as text" label. ( ex. Group utensils together as "sundry goods". Group books together as "sundry goods". )

Iffy uses patterns for everything, and it doesn't have a special mechanism for adjectives. So, when "listing contents" iffy runs the **GroupTogether** pattern, once for each object. The result of that pattern is used to partition objects into groups. Group together (aka. assign grouping) has the following settings:

* label, roughly the equivalent of "as text"
* innumerable, when false prints the count of objects in front of the label.
* object grouping, controls whether to list the objects individually

When the group settings for two different objects match, then they are considered to be in the same group. ( Just like inform, groups always consist of at least 2 objects. )

After the groups are created, each group is printed with the pattern **PrintGroup**. In combination, group together and print group provide a way to achieve some of the same fancy printing that can be done with inform:

* "The tiles X, W, F, Y, and Z from a Scrabble set."
* "Five scrabble tiles ( X, W, F, Y, and Z )."
* "Some things."

Unnamed objects that are not explicitly grouped together are processed via the pattern **PrintSeveral**.

* "Mildred and three things ( an empire apple, a pen, and one other thing )"
* "Mildred and four things ( an empire apple, a pen, and two other things )",

These latter two are edge cases which also appear in inform:

> The kitchen is a room. A utensil is a kind of thing. The knife, the fork and the spoon are utensils in the kitchen.  There are four [other] utensils in the kitchen.  Before listing contents: group utensils together as "utensils”.
 
&gt; look
> You can see seven utensils (a knife, a fork, a spoon and four utensils) here.
