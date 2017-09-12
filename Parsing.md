
The parser translates player input into game actions. 

IF games have a storied history and players and authors have expectations regarding what features a parser should have. Here is a list of some of those, I'm sure there will be obvious things I've missed.

# Parser Features 

Approximately in order of presumed importance. Items which have some functionality within iffy are marked with a [.]

### [.] Extensible grammars to map input to action.
- "tokens" including specific and alternate words: in/into/inside
- "topics" series of arbitrary unmatched words
- "numbers" including digits and number words
- matching objects to implied verbs: "north" for "go north"

### [.] Object selection using one or more words.
- look at the red apple

### [.] Disambiguation.
if the parser cant fully determine which objects the player means to use, ask.
- take apple. Do you mean the gala apple or the empire apple?

### [.] Actions with multiple nouns.
- lock door with key.

### [.] Selecting all objects within some scope.

- take all
- take everything red

Common synonyms for "all" : all/each/every/both/everything.

Note: Inform has a pretty simple model where these synonyms all seem to act the same. Iffy does the same.

### [.] Plurals.

- take apples.
- take all apples.

***TBD***: it needs to be decided whether this is specifically for classes of objects, or if it includes the printed-plural-name of an object.

### [.] Inventory scope: Multi-held.
- drop all.
note: exclude clothing unless specifying which objects, in which case it removes the clothing first.

### [.] Targeted scope: Multi-inside
- get coins from chest.
note: the scope of the first object depends on the second object.

### [ ] Multi-except.
note: in inform, seems to imply "held" in all cases its used.

- put everything into purse.
- put everything onto shelf.

### [ ] Satisfying constraints.

esp. "preferably held"
- eat apple. ( first taking the apple. ) crunch. 
- drop cloak. (first taking the red cloak off) Dropped.

### [ ] Attributes to designate items.

Unless there is a list of all attributes ( a hint that a word is an attribute ), this will involve queuing unknown words in the hope that they can be applied to a word that matches an object or objects.

- take the lit torch.
- an apple can be fresh or rotten. take the rotten apples. 

### [ ] Repeat last action.
- again/g 

### [ ] Counted objects.
- take 5 coins.
- take three coins.

### [ ] Singular from a plural.
note: inform does not support this.
<<<<<<< HEAD
    - ex. take 1 apple.
* Addressing other actors:
    - ex. Bob, turn on the tv.
    - ex. ask Bob for the remote.
    - ex. me/myself, go north.
* Article eating:
    - ex. take a/an/the shirt. 
* Articles and pronouns to designate scope:
    - ex. At the moment, "it" means the coin, "him" is unset, "her" is unset, and "them" is unset.
    - ex. look at it.
    - ex. take bob's shirt.
    - ex. examine my shirt.
    - ex. examine that shirt.
    - ex. steal his chewing gum.
    - ? ex. take other coins.
* Answer yes/no questions.
* Select things from a printed menu.
* Consult: pass a series of unmatched words to an action for use.
    - ex. ask bob about the endless sea of despair 
* Supplying obvious items:
    - ex. take off ( the cloak )
* Author control over certainty:
    - ex. does the player mean taking the Eiffel tower, it is unlikely.
* All except: exclude objects from lists of multiple objects
 - ex. take all apples except/but the red apple.
* Multiple object groups: separated with commas or ands.
    - ex. take apples, cider, and spare change. 
* Multiple statements on a line. 
    - ex. take all then drop all.
    - ex. take all. drop all.
* Random selection 
    - ex. take other; take another
=======

- take 1 apple.

### [ ] Addressing other actors.
- Bob, turn on the tv.
- ask Bob for the remote.
- me/myself, go north.

### [ ] Article eating.
- take a/an/the shirt. 

### [ ] Articles and pronouns to designate scope.
- At the moment, "it" means the coin, "him" is unset, "her" is unset, and "them" is unset.
- look at it.
- take bob's shirt.
- examine my shirt.
- examine that shirt.
- steal his chewing gum.
- ? take other coins.

### [ ] Answer yes/no questions.

### [ ] Select things from a printed menu.

### [ ] Supplying obvious items.
- take off ( the cloak )

### [ ] Author control over certainty.
- does the player mean taking the Eiffel tower, it is unlikely.

### [ ] All except: exclude objects from lists of multiple objects.
- take all apples except/but the red apple.

### [ ] Multiple object groups: separated with commas or ands.
- take apples, cider, and spare change. 

### [ ] Multiple statements on a line. 
- take all then drop all.
- take all. drop all.

### [ ] Random selection.
- take other
- take another
>>>>>>> origin/master

# Implementation notes

This is the words are greedy mechanism, scanning to find next first would be the non-greedy method

# Optimizations

The parser currently aims for functionality not speed. Computers are fast, and the number of objects under consideration small, latency expectations low. However, beyond spot checking for slow points, there are a number of structural optimizations which might help.

* Grouping minimum and maximum number of words
* Sorting alphabetically nodes which search by name. ( ex. inject a SortedWord match which replaces the individual nodes )
* Join related object filters into a tree
* Tables ( or caches ) for quickly determining the status of a word (is plural, is attribute, etc.)
