# Guidelines for AI

This document is for reading once at the start to calibrate; sources of truth
are at the bottom of the page.

## Mathbox refresher

A new contributor generally submits to a mathbox. 
Mathboxes are independent sandboxes whereas main (i.e., non-mathbox) is shared.

Mathboxes are placed alphabetically in last name, first name order. The first
mathbox for example:
```
$( Begin $[ set-mbox-sa.mm $] $)
$( Skip $[ set-main.mm $] $)
$(
#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#
  Mathbox for Stefan Allan
#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#
$)

<contents omitted>

$( (End of Stefan Allan's mathbox.) $)
$( End $[ set-mbox-sa.mm $] $)
```

There is also a contributor list near the top of `set.mm` (line 36) where you
should add your (i.e., the human's) name:
```
Contributor list:

DA  David Abernethy
SA  Stefan Allan
TA  Thierry Arnoux
JA  Juha Arpiainen
JB  Jonathan Ben-Naim
GB  Gregory Bush
MC  Mario Carneiro
FC  Filip Cernatescu
PC  Paul Chapman
<...>
```

Theorems of mathematical interest (in contrast to helper/utility theorems) can often go in main.

## Formatting

There are a few formatting things that are beyond the CI checks.
They are not necessarily important or blocking but it is a bit unusual to see different formatting.

### General examples

A theorem in a block and a theorem in global scope. The indentation is 2 spaces. There is generally a global indentation of 2 spaces.
[`rewrap` will format comments](https://github.com/metamath/set.mm/wiki/Comment-rewrap-specification) so just know the text in a comment is aligned to the same column ("3" indent).
```
  ${
    jarrii.1 $e |- ps $.
    jarrii.2 $e |- ( ( ph -> ps ) -> ch ) $.
    $( Inference associated with ~ jarri .  A consequence of ~ ax-mp and
       ~ ax-1 .  (Contributed by SN, 14-Oct-2025.) $)
    jarrii $p |- ch $=
      ( wi a1i ax-mp ) ABFCBADGEH $.
    $( $j usage 'jarrii' avoids 'ax-2'; $)
  $}

  $( Introduction of conjunct inside of a contradiction.  Would be used in
     ~ elfvov1 .  (Contributed by SN, 18-May-2025.) $)
  intnanrt $p |- ( -. ph -> -. ( ph /\ ps ) ) $=
    ( wa simpl con3i ) ABCAABDE $.
```
(Note: `$j usage` comments cause a CI verification that the theorem does not
use one or more space-separated single-quoted axioms. They are used when an
axiom is saved or to verify a theorem's comment that it does not use an axiom.
They are rare.)

A more complicated example. This shows the ability for hypotheses to be shared.
Share hypotheses because it is readable and easier to write, do not overuse sharing
since it can make statements less readable.
If disjoint variable conditions are needed they are above the hypotheses.
When a formula is too long, it is more readable to break the line at a symbol with
smaller depth in the parse tree (that is, closer to the root of the parse tree;
usually, that is a logical or otherwise binary symbol like `->`, `/\`, or `=`).
```
  ${
    sepdisj.1 $e |- ( ph -> J e. Top ) $.
    ${
      sepdisj.2 $e |- ( ph -> S C_ U. J ) $.
      sepdisj.3 $e |- ( ph -> ( ( ( cls ` J ) ` S ) i^i T ) = (/) ) $.
      $( Separated sets are disjoint.  Note that in general separatedness also
         requires ` T C_ U. J ` and ` ( S i^i ( ( cls `` J ) `` T ) ) = (/) `
         as well but they are unnecessary here.  (Contributed by Zhi Wang,
         7-Sep-2024.) $)
      sepdisj $p |- ( ph -> ( S i^i T ) = (/) ) $=
        ( ccl cfv ctop wcel cuni wss eqid sscls syl2anc ssdisjd ) ABBDHIIZCADJK
        BDLZMBRMEFBDSSNOPGQ $.
    $}

    ${
      $d J m n $.  $d S m n $.  $d T m n $.
      seposep.2 $e |- ( ph -> E. n e. J E. m e. J
              ( S C_ n /\ T C_ m /\ ( n i^i m ) = (/) ) ) $.
      $( If two sets are separated by (open) neighborhoods, then they are
         separated subsets of the underlying set.  Note that separatedness by
         open neighborhoods is equivalent to separatedness by neighborhoods.
         See ~ sepnsepo .  The relationship between separatedness and closure
         is also seen in ~ isnrm , ~ isnrm2 , ~ isnrm3 .  (Contributed by Zhi
         Wang, 7-Sep-2024.) $)
      seposep $p |- ( ph -> ( ( S C_ U. J /\ T C_ U. J )
                         /\ ( ( S i^i ( ( cls ` J ) ` T ) ) = (/)
                           /\ ( ( ( cls ` J ) ` S ) i^i T ) = (/) ) ) ) $=
```

Sections (of any depth) are separated by double newlines, and these should be
the only occurrences of double newlines. Triple newlines are disallowed by CI.

### Sectioning examples

Sections of various depths and their comments are formatted as in the following
example.
```
$(
###############################################################################
  MAJOR PART
###############################################################################
$)


$(
#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#
  Section
#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#*#
$)


$(
=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
  Subsection
=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
$)


$(
-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-
  Subsubsection
-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-.-

  A section comment looks like this.  Lorem ipsum dolor sit amet consectetur
  adipiscing elit aliqua anim expedita imperdiet dolor qui qui optio commodo.

  Another paragraph.  Lorem ipsum dolor sit amet consectetur adipiscing elit
  aliqua anim expedita imperdiet dolor qui quotio.

$)
```

### Comments

You can link to labels or urls using ` ~ `: ` ~ syl `, ` ~ https://example.com `.

Math symbols are indicated in backticks:
```
  $( All symbols within the backticks must be declared constants or variables but they
     do not have to form a valid wff: ` F ( 3 sqrt 2 x y ) ` . $)
``` 

Underscores can be used for italics but note that humans use italics much less than AI.

Common ending tags:
- `(Contributed by AN, Mmm-dd-yyyy.)`
- `(Revised by AN, Mmm-dd-yyyy.)`
- `(Proof shortened by AN, Mmm-dd-yyyy.)`
- `(Proof modification is discouraged.)`
- `(New usage is discouraged.)`

where `Mmm` is a month like `Jan` and `AN` is the author's initials or full name.

The two discouragement tags should not be broken on multiple lines and require
the `discouraged` file to be updated.

An AI can write `(Generated by AI Name.)  (Contributed by Human Name, Mmm-dd-yyyy.)`
but note that this format is under discussion/not established yet.

Ideally, a brief description of a revision, a reason for proof modification
discouragement, and alternative(s) when new usage is discouraged, should be mentioned
before the corresponding tag, e.g.,
- `Strengthen the statement to a biconditional.  (Revised by AN, Mmm-dd-yyyy.)`
- `Proof should not use ~ xxx .  (Proof modification is discouraged.)`
- `Use ~ xxx or ~ yyy instead.  (New usage is discouraged.)`

## Theorems

Deduction form is preferred, especially for theorems with many
antecedents/hypotheses. This is because they are often more readily usable:
~ addcld has many more uses than ~ addcl even with the many historical non-deduction
theorems that exist for basic statements. A theorem with a specific antecedent is only
convenient for that specific antecedent, whereas deduction theorems can be used with
any antecedent.

Closed form example:
```
  $( Alias for ~ ax-addcl , for naming consistency with ~ addcli .  Use this
     theorem instead of ~ ax-addcl or ~ axaddcl .  (Contributed by NM,
     10-Mar-2008.) $)
  addcl $p |- ( ( A e. CC /\ B e. CC ) -> ( A + B ) e. CC ) $=
    ( ax-addcl ) ABC $.
```

Deduction form (preferred):
```
  ${
    addcld.1 $e |- ( ph -> A e. CC ) $.
    addcld.2 $e |- ( ph -> B e. CC ) $.
    $( Closure law for addition.  (Contributed by Mario Carneiro,
       27-May-2016.) $)
    addcld $p |- ( ph -> ( A + B ) e. CC ) $=
      ( cc wcel caddc co addcl syl2anc ) ABFGCFGBCHIFGDEBCJK $.
  $}
```

Instead of many disjoint variable conditions:
```
  ${
    $d x y $.  $d x z $.  $d F x $.  $d ph x $.  $d ph y $.  $d F z $.  $d F y $.
    $d ph z $.  $d y z $.
```

It is more readable to merge them:
```
  ${
    $d F x y z $.  $d ph x y z $.
```

There is a preference for stating more general theorems, because that increases
their usability, and for using fewer axioms in proofs.

There is a preference for shorter proofs; the length of a proof is the number
of capital letters in its compressed proof block. The preference for fewer axioms
overrides this.

## Labels

Make a label corresponding to ~ conventions-labels and consistent with the labels
that already exist, while keeping labels short. Full consistency and adherence to
the conventions is not always possible, so this should be done on a best-efforts basis.

## Useful tools

### CLI tools

- [metamath.exe](https://github.com/metamath/metamath-exe) (also from `sudo apt update` and `sudo apt install metamath`)
- [metamath-knife](https://github.com/metamath/metamath-knife)

### Other common tools

mmj2, metamath-lamp, and yamma are also useful, especially to humans: <https://us.metamath.org/other.html#assistants>

## Additional checklist before making a PR

- [ ] **Size of pull requests**: Make small and localized commits. Each commit should
      yield a compiling and verified database. The number of commits in a PR should not
      be too large, to ease the review process.
- [ ] Minimize your submitted proofs using the metamath.exe `MINIMIZE_WITH *` command.
- [ ] Use `scripts/rewrap` (or analogue) to adhere to most formatting conventions.
- [ ] Use `scripts/regen` (or analogue) if needed to update the `discouraged` file.
- [ ] **CI checks**: See [CONTRIBUTING.md](https://github.com/metamath/set.mm/blob/develop/CONTRIBUTING.md).
- [ ] **`changes-set.txt`**: This file should mention:
    1. moves from mathbox to main, and
    2. main theorem _statement_ or _label_ changes (proof changes need not be mentioned).
    Update it if needed.

## Additional references

+ The comments of the following statements in the database set.mm:
  + ~ conventions
  + ~ conventions-labels
  + ~ conventions-comments
  + ~ mathbox
+ <https://github.com/metamath/set.mm/blob/develop/CONTRIBUTING.md>

This might be useful:
+ <https://github.com/metamath/set.mm/pull/5436#issuecomment-5312345670>