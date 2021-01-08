Patterns are functions with guards. They are similar to [Inform activities](http://inform7.com/learn/man/WI_18_1.html), Haskell [pattern matching](http://learnyouahaskell.com/syntax-in-functions), and when used for generating text, css stylesheets.

While iffy supports some aspects of "object oriented programming", patterns are its alternative to object methods.

Patterns are identified by name, and a named pattern can have an arbitrary number of "rules" associated with it. A rule consists of guards ( boolean functions which determine whether the rule applies ), and an expression which can either generate a value or run a block of code. Rules are tried, one at a time, in a "most specific/most recent" order. The expression of the first rule to satisfy its guards decides the result of the pattern.

Patterns evaluate in reverse order: preferring long filters, declared later.

For instance, the following defines a pattern to decide on the factorial of a given number:

```golang
// Factorial computes an integer multiplied by the factorial of the integer below it.
type Factorial struct {
  Num float64
}

if c.Cmds().Begin() {
  if c.Cmd("number rule", "factorial").Begin() {
    c.Param("if").Cmd("compare num", c.Cmd("get", "@", "num"), c.Cmd("equal to"), 0)
    c.Param("decide").Val(1)
    c.End()
  }
  if c.Cmd("number rule", "factorial").Begin() {
    if c.Param("decide").Cmd("mul", c.Cmd("get", "@", "num")).Begin() {
      if c.Cmd("determine").Begin() {
        c.Cmd("set num", "@", "num", c.Cmd("sub", c.Cmd("get", "@", "num"), 1))
        c.End()
      }
      c.End()
    }
    c.End()
  }
  c.End()
}
```

The builtin command "Determine" runs a pattern. The following code would print "6".
```golang
c.Cmd("print num", c.Cmd("determine", c.Cmd("factorial", c.Val(3))))
```

The standard library uses patterns primarily for displaying information about objects.

* [PrintName](https://gowalker.org/github.com/ionous/iffy/dl/std#PrintName)
* [PrintPluralName](https://gowalker.org/github.com/ionous/iffy/dl/std#PrintPluralName)
* [PrintGroup](https://gowalker.org/github.com/ionous/iffy/dl/std/group#PrintGroup)
* [GroupTogether](https://gowalker.org/github.com/ionous/iffy/dl/std/group#GroupTogether)
