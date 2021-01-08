# Overview 

While not perfectly describing the language, this ebnf provides a start point for defining blocks.

# Top Level Statements 

**<a name="story_statement">story_statements</a>** = { [story_statement](#user-content-story_statement) };

**<a name="story_statement">story_statement</a>** = 
      [noun_statement](#user-content-noun_statement) | 
      [noun_assignment](#user-content-noun_assignment) | 
      [relative_to_nouns](#user-content-relative_to_nouns) |
      [kinds_of_kind](#user-content-kinds_of_kind) | 
      [kinds_of_quality](#user-content-kinds_of_quality) |
      [class_attributes](#user-content-class_attributes) |
      [quality_attributes](#user-content-quality_attributes) |
      [kinds_possess_properties](#user-content-kinds_possess_properties);

> The Captain is a man in the garage. He is dead. "The body lies on the floor next to his own severed head. The head, which at this time, has no name."

**<a name="noun_statement">noun_statement</a>** = [lede](#user-content-lede) { [tail](#user-content-tail) } [ [summary](#user-content-summary) ];

> The cabin is a room.   
> The box is closed.  
> The player carries the box.  
> The player is carrying the box.   

**<a name="lede">lede</a>** = [nouns](#user-content-nouns) [noun_phrase](#user-content-noun_phrase) [stop](#user-content-stop);

> It is (a vehicle| portable |in the box).  
> A die-cast model of a pickup truck.  
> It is a room.  
> It is closed.  
> They carry (are carrying) the box.  

**<a name="tail">tail</a>** = [pronoun](#user-content-pronoun) [noun_phrase](#user-content-noun_phrase) [stop](#user-content-stop);

> ... is a room, is closed, carries the box, is carrying the box. 

**<a name="noun_phrase">noun_phrase</a>** = [kind_of_noun](#user-content-kind_of_noun) | [noun_traits](#user-content-noun_traits) | [noun_relation](#user-content-noun_relation);

**<a name="noun_relation">noun_relation</a>** = [[arebeing](#user-content-arebeing)] [relation](#user-content-relation) [nouns](#user-content-nouns);

### Summaries 

A brief bit of initial text ( "initial text" is inform’s name for it ) which can follow a noun. That text is used to describe the noun when its location is described.
ex. "The Captain is a man in the Cabin. 'The captain sits ...'"

In the long term, this would be a template w/ variable replacement, etc.

**<a name="summary">summary</a>** = [multiline](#user-content-multiline);

### Lists of nouns  

Ideally, a list of nouns would use oxford comma lists.

> Timothy, the boat, and a dream.

**<a name="nouns">nouns</a>** = [noun](#user-content-noun) [ ([and](#user-content-and) [noun](#user-content-noun)) | [oxford_and_nouns](#user-content-oxford_and_nouns) ];

**<a name="noun">noun</a>** = [proper_name](#user-content-proper_name) | [common_noun](#user-content-common_noun);

**<a name="proper_name">proper_name</a>** = [name](#user-content-name);  

**<a name="common_noun">common_noun</a>** = [determiner](#user-content-determiner) [common_name](#user-content-name);  

determiners can be extended; ex. "some"

**<a name="determiner">determiner</a>** = [an](#user-content-an) | [the](#user-content-the) | [name](#user-content-name); 

pronouns can be extended; ex. "xe"

**<a name="pronoun">pronoun</a>** = "it" | "they" | [name](#user-content-name); 

**<a name="oxford_and_nouns">oxford_and_nouns</a>** = { "," [noun](#user-content-noun) } "," [and](#user-content-and) [noun](#user-content-noun);

### Kind 

The most common kind of noun related statement is simple classification.

> The boat is a vehicle.  
> The chest is a closed, openable container on the beach.  
> Poirot is a man suspicious of Hotchkiss.  

**<a name="kind_of_noun">kind_of_noun</a>** = [arean](#user-content-arean) [[attributes](#user-content-attributes)] [kind](#user-content-kind) [[noun_relation](#user-content-noun_relation)];

**<a name="kind">kind</a>** = [name](#user-content-name);

### Status 
> The box is closed.  

**<a name="noun_traits">noun_traits</a>** = [arebeing](#user-content-arebeing) [attributes](#user-content-attributes); 

### Attributes  
a list of named states applied to a noun. ex. "closed", "openable", "lock", "unlockabled".
 
**<a name="attributes">attributes</a>** = [attribute](#user-content-attribute) {"," [attribute](#user-content-attribute)}; 

**<a name="trait">attribute</a>** = [name](#user-content-name);

### Assignment 
> The description of the nets is ...

**<a name="noun_assignment">noun_assignment</a>** = [The](#user-content-the) [property](#user-content-property) "of" [nouns](#user-content-nouns) [arebeing](#user-content-arebeing) [multiline](#user-content-multiline);

### Subject Relation Statement 

> The player carries/is carrying the wheel.  
> The cabin contains a glass case.  
> The small silver key unlocks the case.  

There likely two pools of names generated for the same relation:

* relation: carries, suspects
* relative: [is] carrying, [is] suspicious of 

**<a name="relation">relation</a>** = [name](#user-content-name);

### relative_to_nouns Statement 

On the bench...
> [is a] pencil.  
> [is the] murder weapon.  
> [are a] bunch of seagulls.  
> [are some] cushions.  
> [is] fondue.  

        
**<a name="relative_to_nouns">relative_to_nouns</a>** = [relation](#user-content-relation) [nouns](#user-content-nouns) [arebeing](#user-content-arebeing) [nouns](#user-content-nouns) [stop](#user-content-stop);

# Kind Statement 

> Beverages are a kind of thing.

Iffy uses plurals to talk about kinds of things.

* inform: "A beverage is a kind of thing."
* iffy: "Beverages are a kind of thing."

future? ( note: this is pretty rare in inform. it describes initial state of a kind. )

> Foods are a kind of thing that are edible. 

**<a name="kinds_of_kind">kinds_of_kind</a>** = plurals arean "kind of" kind stop;

pluralization of a named kind. 

**<a name="plurals">plurals</a>** = name; 

##### Qualitative values. 
   
Story defined enumerations which can be assigned to arbitrary kinds.

> Heats are a kind of value.  

( future: also quantitative )

**<a name="kinds_of_quality">kinds_of_quality</a>** = [qualities](#user-content-qualities) [arean](#user-content-arean) "kind of value" [stop](#user-content-stop);

**<a name="qualities">qualities</a>** = name;

##### Enumerations of a quality.

> Beverages can be open or closed.  
> Dead ends can be secret." 
> Rooms are either indoors or outdoors.  
> Fruits can be unripened, ripe, overripe, or mushy.  
> Heats are either cold, cool, room temperature, or warm."          
 
**<a name="ClassAttibutes">ClassAttibutes</a>** = [plurals](#user-content-plurals) [attribute_phrase](#user-content-attribute_phrase);

**<a name="QualityAttributes">QualityAttributes</a>** = [qualities](#user-content-qualities) [attribute_phrase](#user-content-attribute_phrase);

**<a name="attribute_phrase">attribute_phrase</a>** = ("can be" | "are either") attribution stop;

**<a name="attribution">attribution</a>** = [attribute](#user-content-attribute) [ ([or](#user-content-or) [attribute](#user-content-attribute)) | [oxford_attribution](#user-content-oxford_attribution) ];

**<a name="oxford_attribution">oxford_attribution</a>** = { "," [attribute](#user-content-attribute) } "," or [attribute](#user-content-attribute);


##### Attribute certainty.

> Dead ends are usually dark.  

Future: property certainty. 

> The flavor of foods is usually 'Tolerable'.  

**<a name="Certainties">Certainties</a>** = plurals arebeing certainly attribute stop;

**<a name="certainly">certainly</a>** = "usually" | "always" | "seldom" | "never";

##### Property association 
 
> Beverages have a heat.  
> Foods have some text called flavor.  

**<a name="KindsPossessProperties">KindsPossessProperties</a>** = [plurals](#user-content-plurals) [possess](#user-content-possess) [determiner](#user-content-determiner) ([primitive_phrase](#user-content-primitive_phrase) | [quality_phrase](#user-content-quality_phrase)) [stop](#user-content-stop); 

**<a name="primitive_phrase">primitive_phrase</a>** = [primitive](#user-content-primitive) "called" [property](#user-content-property);

**<a name="quality_phrase">quality_phrase</a>** = [quality](#user-content-quality) ["called" [property](#user-content-property)];

Depluralization of named qualities 

**<a name="quality">quality</a>** = name; 

### Primitive types 

**<a name="primitive">primitive</a>** = [text](#user-content-text) | [number](#user-content-number); 

A property is a member of an object: 

**<a name="property">property</a>** = name; 

# Misc Terminals 

Ideally, 'arean' plurals and vowel matching can auto match ( or auto format ). As you change the name to the right of arean, the arean adapts. The user might also manually select ( or override ) the arean, and the selection would stick. 

**<a name="and">and</a>** = "and";

**<a name="or">or</a>** = "or";

**<a name="arean">arean</a>** = "are" | ([arebeing](#user-content-arebeing) [an](#user-content-an));

**<a name="arebeing">arebeing</a>** = "are" | "is";

**<a name="an">an</a>** = "an" | "a";

**<a name="the">the</a>** = "the";

**<a name="possess">possess</a>** = "have" | "has";

**<a name="stop">stop</a>** = ".";

# Names, words, and strings. 
For the sake of verifying the ebnf via [golang](https://godoc.org/golang.org/x/exp/ebnf) these are defined to be something somewhat reasonable, if overly strict.

**<a name="number">text</a>** = [word](#user-content-word) { [word](#user-content-word) }; 

Unless otherwise specified the various uses of "name" become pooled so that names of the same type (rhs) appear in autocompletes and combo boxes.
 
**<a name="name">name</a>** = [word](#user-content-word) { [word](#user-content-word) }; 

**<a name="word">word</a>** = [letter](#user-content-letter) { [letter](#user-content-letter) };

**<a name="multiline">multiline</a>** = { [char](#user-content-char)|[newline](#user-content-newline) }; 

**<a name="char">char</a>** = [letter](#user-content-letter) | [digit](#user-content-digit);

**<a name="letter">letter</a>** = "A"…"Z" | "a"…"z";

**<a name="number">number</a>** = [digit](#user-content-digit) { [digit](#user-content-digit) }; 

**<a name="digit">digit</a>** = "0" … "9";

**<a name="newline">newline</a>** = "\n";

