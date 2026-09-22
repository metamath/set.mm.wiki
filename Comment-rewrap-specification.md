# Comment rewrap specification

This documents how metamath.exe rewraps comments (different from documenting [how to rewrap](https://github.com/metamath/set.mm/blob/develop/CONTRIBUTING.md#formatting-recommendation-prior-to-submitting-a-pull-request)).

It's a little bit faster to not have to rewrap, which requires knowledge of how formatting works:

## Basic

Comments are indented "+3" i.e. aligning with the first character in the first line:
```
$( First line.  (Pretend this fills up 80 characters).
   Second line.
   Third line.

   Fourth line. $)
```

metamath.exe will try to fit as much content into 80 characters as possible:
(note: there is generally 2 global indent plus 2*block nesting indent except for section comments)
```
  $( First line.  (Pretend this fills up 80 characters).  Second line.  Third
     line.

     Fourth line. $)
```

## Only comments before `$a` and `$p` statements get rewrapped

There is a good argument that headers should have a standard format, but this is not currently enforced by the current rewrap check.

## Comments with raw HTML do not get rewrapped

## No trailing whitespace

## Single newline --> space, Double newline stays

## Single tildes (i.e. `~` but not e.g. `~~`) must be surrounded with whitespace

## Block tokens

The following cannot be broken up for rewrapping:
- Math markup `` ` 1 + 1 = 2 ` ``
- Links ` ~ ax-1 , ~ https://example.com `
- Discouraged tags `(Proof modification is discouraged.)` and `(New usage is discouraged.)`

> Note: This is true for links not because it was coded,\
> but because of the single tilde rule, no trailing whitespace rule, and that the URLs do not have spaces

And:
- A space right after opening punctuation will remain a space (not become a newline): `(['"`
- A space right before closing punctuation will remain a space (not become a newline): `.,;)?!:]'"`

## Two spaces after `.?!:`

metamath.exe will change one space to two spaces after `.?!:` when a capital letter or opening punctuation `(['"` follows the space.

- This means `~` (links), `` ` `` (math markup), `_` (italics), `123` (numbers), `abc` (lowercase letters), etc. are exceptions:\
  if the next sentence starts with these, only one space separates it from the previous sentence.

Exception: if the character before a `.` is a capital letter, the code assumes it's someone's initials and it's ignored.

Exception: ` p.` (note the space before `p`) to keep spacing akin to "page 5".

## Don't break right after a lone start punctuation or right before a lone end punctuation

In this case

## A period `.` is added if the comment ends in a lowercase letter.