Currently, the only way of communicating with postwoman is via command calls. The syntax for a command call is the following:

```
command <positional1> <positional2> <positional3> -flag -flag2 a:1 b:2 pair:value
```

The command is defined by postwoman code, and will always be downcased, with no whitespaces. 

- **Positionals** are arguments that will be given to the command, and take the form of a postwoman data value(see below). For positionals, the order they are written matter. For example, `wb rn a b` renames `a` to `b`; while `wb rn b a` renames `b` to `a`; and `wb b rn a` doesn't even work, because `b` isn't a valid first positional to the wb command. 

- **Flags** are arguments that are not as flexible as positionals, and their order in a command doesn't matter. Available flags are determined by postwoman, and is not tied to a certain command like in shell commands. If a flag looks like it works on a command, it will work. Also, passing flags that are not used in a command is supposed to raise warnings, but doesn't interrupt the call.

- **Pairs** are arguments given in key:value shape, where key is a snake_case value, and value is a postwoman data value(see below). Pairs can also take the key: shape, which is equivalent to writing key:nil.

### Postwoman data values
**Postwoman data values** is the way you can write a valid value in postwoman. Anything you write in such a context will turn into a string, unless it's a reserved word. 

#### Enforce it`s a string
To enforce your value to be string, surround it by single quotes `'` or double quotes `"`. You will be also using this when your value has whitespaces, so that the parser doesn't misinterpret your command call.

#### Reserved words
Reserved words are the following:

| Reserved Word      | Value (written as ruby value) |
| ----------- | ----------- |
| true      | true       |
| false   | false        |
| nil   | nil        |
| null   | nil        |
| (any value with only digits)   | (an integer)        |
  

All terms in a command call is separated by whitespaces.
