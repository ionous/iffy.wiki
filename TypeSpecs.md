we don’t try to normalize our specs into actual an actual type system. we only worry about that for go-lang code generation -- when it comes time for that. while we should show how the specs map to types, hewing to what the editor needs will keep the editor code itself simpler  and more nimble.

```
object {
  string name;
  string desc?;
  string [ “flow”, “swap”, “slot”, # node types 
           “num”, “str”    # leaf types
         ] uses;
  object { 
    array { string; } tokens; # series of plain text, and argument references.
    array { string; } slots?; # optional, whether this flow fits a given slot. 
    object {
      union {
        string;               # label, ex. for str 
        object {
          string label;       # (default) text to display
          string prefix?;     # displayed before the label
          string suffix?;     # displayed after the label
          string type?;       # for flow, swap
          union {
              string;         # for str
              number;         # for num
          } value?;
          boolean repeats?;   # param can occur more than once
          boolean optional?;  # param can be omitted 
        };
      } string paramName;
    } params;
  } with?;
} type;
```

each of the directives has a corresponding function which produces the type using [[format strings|FormatStrings]].

## flow
a series of other types, each expanding as per the other directives. 

**directive:**
`flow( name, msg [, slot_or_slots] [, desc] )`

providing one or more slots designates this flow as a "slat". slats fit into slots, similar to how a class can fulfill an interface. 

## swap
displays a series of runs; selecting one causes the others to vanish. programmatically similar to a choosing a class which implements an interface; or a set of slots and slats presented inline. 

**directive:**
`swap( name, msg [, desc] )`

**withspec:**
the values are the type names of the possible selections.

## slot
an swap where the possible selections are specified separately ( in slats. ) slots display as combo boxes filled with the names of slats.

**directive:**
`slot( name [, desc] )`

**withspec:**
currently, doesn't require a withspec.

## num
displays an inline text box with number-only validation.

**directive:**
`num( name [, desc] )`

**withspec:**
in the future might contain defaults and limits.

## str
displays a set of strings inline, one of which might be editable; selecting any of the strings causes the others to vanish. it's similar to "swap" ( above ) except while swap opens into new selections, this terminates in a single primitive value.

**directive:**
`str( name, msg [, desc] )`

msg is a [[format string|FormatStrings]] where occurrence is limited to "requires one". recapitulating the name of the directive indicates the user can type any custom text in that spot.

for example: 

> str( "determiner", “{A%a}, {an}, or other {determiner}.” ) 

initially the ui for custom text will be a simple text input box. in the future, it should display a search box for picking string entries specified elsewhere in the story. it might eventually change the mode of the editor to show a “research palette” with both a list of the available strings, and the context of their usage.

in the future, replacing the msg with an array of tokens might switch the display to a drop-down.

keying off the specific type str("text") the composer can also provide a separate multi-line editing control.
