+++
title = "\"Hello World\" in Esoteric Programming Languages"
description = "A simple introduction to the weird world of programming languages" 
date = 2026-12-20
lastmod = 2026-12-20
writers = ["Henry Jochaniewicz"]
tags = ["programming languages", "interpreters", "Turing completeness"]
draft = true
+++

# What is an Esoteric Programming Language?

An esoteric programming language, or esolang, is a programming language whose
purpose is not to be practically used, but instead to explore new ideas for
programming, be difficult to program in, or make someone laugh. Essentially,
these are fun time-wasters. Sometimes a language has a fascinating design
principle, but they tend to be just for fun more than anything.

In this writeup, we'll cover some popular esolangs and what a characteristic
"Hello, world" program looks like for each of them. We'll cover them in
increasing order of separation from a commonly used, well-understood programming
language.

You'll notice that, for most of these languages, there is not a provided
compiler or interpreter (unlike C, with gcc, or Python, with the C Python
interpreter). Most of these are just
[_language specifications_](https://en.wikipedia.org/wiki/Programming_language_specification),
which means they describe the structure and semantics of a programming language.
They do _not_ describe how an interpreter or compiler has to actually implement
those structures or semantics. We will be relying on some existing, public
implementations of these esolangs (except for one which is easy to write
ourselves).

> If you have ever seen the C or C++ standard say something is "implementation
> defined" or has "undefined behavior", this is when the compiler determines
> behavior (often to most efficiently implement the rest of the language).

You will also see the term Turing-complete thrown around here. Something is
_Turing complete_ if it can simulate a Turing machine, which means that it can
simulate the currently known strongest form of computation for decidable
problems. Useful programming languages are Turing complete, but so is
[Minecraft redstone](https://gaming.stackexchange.com/questions/20219/is-minecraft-turing-complete),
[Conway's Game of Life](https://web.archive.org/web/20090906014935/http://www.igblan.free-online.co.uk/igblan/ca/),
and [Intel's MMU page faults](https://github.com/jbangert/trapcc). A good
esolang does not _need_ to be Turing complete, but it's most useful when it is.

There is an
[associated Github repository with this writeup.](https://github.com/henryJ099123/esolangs)
Please follow along there to see examples of each of the following languages,
and how to execute them on your computer.

## Languages Covered

- C
- Javascript
- LOLCODE
- Shakespeare Programming Language
- Piet
- Brainfuck

## C

While many people struggle with understand C, this is _not_ an esoteric
programming language. C is a traditional, high-level programming language that
acts as the "lingua franca" between programming languages.

> The words "high-level" and "low-level" get thrown around a lot when it comes
> to programming languages. The only official "low-level" languages are assembly
> languages. Any language that abstracts over the computer's hardware
> instructions can be considered high level; though the terminology has become a
> lot more muddled lately, and it can be considered acceptable to call certain
> _systems languages_ "low-level" if their code can be somewhat translated
> directly to hardware (this is not always the case). There's a
> [nice blurb on Wikipedia](https://en.wikipedia.org/wiki/Low-level_programming_language#C_programming_language)
> discussing this.

Here's a traditional `Hello, world` for C:

```c
#include <stdio.h>

int main() {
    printf("Hello, world!\n");
    return 0;
}
```

The structure and semantics of this should appear similar even if you have never
programmed in C before. It should be clear that a function called `print` takes
in the phrase `"Hello, world!\n"`, which probably prints the string to standard
output (it does).

We would actually create the output `"Hello, world!"` by compiling the source
code into something understandable by the CPU, called an executable, via a
standard C compiler; gcc or Clang are the most popular.

```bash
# files present in the associated repo
gcc c/hello_world.c -o c/hello
./c/hello  # Hello, world!
```

A a reminder, this is not an esolang. However, it's nice to have a point of
comparison moving forward.

## Javascript

Wait, Javascript's not an esolang either, right? The internet hinges on it, and
it's used all the time. Right?

Right?

Well, it turns out that Javascript has some\.\.\._interesting_ language design
choices that permit writing it in an esoteric manner, colloquially known as
[JSFuck](https://jsfuck.com/). In this standard of Javascript, every single
program is written only with the following six characters:

```txt
()[]!+
```

Any Javascript program can be converted into one like this. Let's walk through
it.

We will first consider how to turn an arbitrary string into a string of these
characters, letter by letter. Consider the letter `a`. The string `'a'` can be
produced in the following way:

```js
"a"; // Just the letter a.
"false"[1](false + [])[1](![] + [])[1](![] + []) // Which is the second letter of 'false'. // ...which we can get as a string by adding an empty list. // Negating most things in JS is false.
  [+true] // Prefixing the true operator treats it as a number, which is 1.
  (![] + [])
  [+!false] // But we can treat this in terms of what's false...
  (![] + [])[+!![]]; // Which we already know how to write only with ()[]!+.
```

Take that last line and paste it into node, or just use node to run
[steps.js](https://github.com/henryJ099123/esolangs/blob/main/javascript/steps.js)
from the associated repository. It does indeed return the string `'a'`.

Getting other characters is a bit harder. You can see a mapping from ASCII
characters to `()[]!+` at
[JSFuck's converter source code](https://github.com/aemkei/jsfuck/blob/main/jsfuck.js).
However, if you accept that we can get any individual ASCII character as a
string, then getting a string of multiple characters is easy: you just
concatenate with the `+` operator, which we are allowed to use.

Of course, a string by itself is not a valid program. There's a bit more work to
be done.

Suppose we have the following Javascript program:

```js
Console.log("Hello, world!");
```

This is one way to print out "Hello, world" in JS. Not particularly esoteric.
What we can do, though, is treat _the source code of any JS program_ as a string
and pass it to an `eval`-esque function that executes the program:

```js
Function("Console.log('Hello, world!')")();
```

Now the question is the following: how do we convert `Function(...)()` into
these characters? `Function()` is a constructor for a function, so we need to
access the constructor of any function. In JS, the properties of an object are
accessible in brackets notation like a dictionary (since objects are basically
dictionaries). Since each object has an "at" property (also expressible in dot
notation). So, we can do the following conversion:

```js
// What we had before
Function("Console.log('Hello, world!')")()
// We access the constructor of the '.' notation on an empty list
[]["at"]["constructor"]("Console.log('Hello, world!')")()
```

This is horrendous, but we can translate each of those individual strings into
series of `[]()!+`. This means _any JS program can be written in this way_. I
think that's sufficiently esoteric.

## LOLCODE

Some esolangs are structured like a normal programming language but are just a
bit silly in terms of their keywords. [LOLCODE](https://lolcode.org/) is a
perfect example of this.

> See its
> [specification here](https://github.com/justinmeza/lolcode-spec/blob/master/v1.3/lolcode-spec-v1.3.md).

LOLCODE is similar to many other high-level programming languages, but the catch
is that every keyword is based off of cringe 2000s humor. Below is the example
"Hello, World" program:

```txt
HAI 1.3
  CAN HAS STDIO?
  VISIBLE "HAI WORLD!!!1!"
KTHXBYE
```

Here is a more complex version that shows off some more language features:

```txt
HAI 1.3
I HAS A i ITZ 1
I HAS A comparator
comparator R BOTH SAEM 1 AN i
comparator, O RLY?
    YA RLY
        VISIBLE "Hello World"
    NO WAI
        VISIBLE "Goodbye Universe"
    OIC
KTHXBYE
```

As you can see, it looks structurally like real programming languages. It just
has silly keywords for everything. Here is an equivalent Python program, so you
can see the similarities:

```python
# version 1.3
i = 1
comparator = i == 1     # had to combine this into one line
if comparator:
	print("Hello World")
else:
	print("Goodbye Universe")
exit(0)
```

> `VISIBLE` is the keyword for printing. `GIMMEH` is the keyword for reading.

To even better illustrate the extent of cringe that is LOLCODE, here are its
data types (relatively common, but bare-bones, for a language):

- YARN (strings)
  - The escape character is the colon `:` rather than the backslash. Maybe you
    can see where this is going:
    - `:)` = newline
    - `:>` = tab
    - `:o` = bell
    - `:"` = double quote
    - `::` = literal colon
  - YARNs can be concatenated with the `SMOOSH` keyword. Because, of course.
- NUMBR (integers)
- NUMBAR (floats)
- TROOF, of values `WIN` and `FAIL` (boolean)
- NOOB (untyped, like `None` in Python)
- BUKKIT (arrays, essentially Lua tables)

Despite how it looks, don't underestimate this language. It has proper control
flow, functions (FUNKSHUN), arrays, scoping, and even inheritance/prototyping.
Feel free to take a look at its
[specification](https://github.com/justinmeza/lolcode-spec/blob/master/v1.3/lolcode-spec-v1.3.md)
and the [lci interpreter](https://github.com/justinmeza/lci) written for it.

> In the associated repo, you can use `lci` to try interpreting a LOLCODE
> program yourself.

## Shakespeare Programming Language

Have you ever thought that programming should be more like writing? Where's the
creative expression in a FizzBuzz problem? In my opinion, there isn't enough
discussion on tone and word choice when we code.

Then, I discovered Shakespeare Programming Language (SPL), and everything
changed. Now "Hello, World" can be as interesting to read as Othello or Hamlet.

SPL tries to make programs as beautifully written as a Shakespeare play. It
enforces a structure with a title, declared characters, acts, and scenes. Actual
programming occurs by having characters enter a scene and speak to one another,
like a shakespearean play.

> See
> [the specification for Shakespeare Programming Language (SPL)](https://esolangs.org/wiki/Shakespeare).

The characters of an SPL program act as variables/registers to which you can
assign values. Assignment is not done via an equals sign, though; this is a
play. A character is assigned a value by having another character speak to them
on stage. For example:

```txt
Scene I: An example.

[ Enter Romeo and Juliet ]
Romeo: Thou art as noble as a healthy Lord!
```

In the above snippet, Juliet is assigned a value by Romeo. That value is
determined by the noun and preceding adjectives in the `Thou art...` statement.
Since `Lord` is a noun with a positive connotation, it is given the value 1.
Each positive adjective before that doubles the literal's value, so Juliet is
assigned the value 2.

It's possible to assign negative values, too, with negative nouns like "Hell" or
"Microsoft". These must be preceded by negative adjectives.

It's possible to do arithmetic:

```txt
Romeo: Thou art as noble as the sum of a healthy Lord and an infected wolf.
```

For I/O, characters can output the other character's value interpreted as ASCII
with `Speak your mind!` and input an ASCII character with `Open your mind!`

> You can do the same with numeric values with `Open your heart` and
> `Listen to your heart`.

Of course, SPL has control flow. This is where the scenes come into play, which
act as `goto` markers or jump labels:

```txt
Scene II: The grand if greater than condition.

[Enter Romeo and Juliet]

Juliet:
Am I better than you?
Romeo:
If so, let us proceed to scene I.
```

Unfortunately, SPL enforces that the characters' names are actual Shakespearean
characters, like Hamlet, Ophelia, or Romeo. To make things a bit more
interesting and tailor to a Notre Dame audience, we took the liberty of adding a
few names to the
[unofficial interpreter](https://github.com/zmbc/shakespearelang) in the
associated repo. See Thain and Bui duke it out in
[`hello_world.spl`](https://github.com/henryJ099123/esolangs/blob/main/shakespeare/hello_world.spl).
For a little preview:

```txt
Bui:    Thou art as wrong as the sum of Hamlet and the sum of a stupid vile evil
        smelly wolf and the sum of a bad cowardly snotty pig and the sum of
        a stuffed codpiece and Microsoft! Speak your mind!
```

Clearly, my creativity knows no bounds. Marvel, hire me now (it's better than
[Avenger's Doomsday](https://www.indiewire.com/criticism/movies/avengers-doomsday-movie-review-1235236613/),
at least).

## Piet

While SPL tries to make programming a writing exercise, who said a computer
program had to made of text at all?

[Piet](https://www.dangermouse.net/esoteric/piet.html) is a programming language
in which input programs are abstract art pieces like a
[Piet Modrian](https://en.wikipedia.org/wiki/Piet_Mondrian) painting. For
example,
[check out "Hello, world" in Piet](https://retas.de/thomas/computer/programs/useless/piet/explain.html),
which is pictured below.

![Hello, World in Piet](hello-world-piet.webp)

Now, I am no master at Piet, but I can provide a brief overview on how it works.
Piet is an excellent example of the many fascinating ways that
Turing-completeness can be manifested.

Piet is a stack-based programming language (of integers), which it uses to
perform computation. The "code" of a Piet program is the colored units of the
picture. There are 20 total colors, composed of white, black, and six hues (red,
yellow, green, cyan, blue, magenta) each with three lightness options (light,
normal, dark). A "pixel" of color is called a "codel", and many codels make up a
color block.

While traditional programming has an _instruction pointer_ for the next computer
instruction to be performed (whether a true pointer to machine instructions on
the CPU, or a logical pointer to a line of code in a high-level language), Piet
uses a _direction pointer_ instead. I think it is best imagined as a little
Asteroids ship in the top-left corner of the Piet program. The pointer can go
up, down, left, or right. The direction pointer travels between color blocks
based on the direction it is pointing. It changes directions if it runs into a
black color block or a wall.

> Furthermore, the direction pointer is equipped with a _codel chooser_, which
> basically says if the pointer is _looking_ left or right (e.g., if the
> direction pointer is facing left and the codel chooser is also left, the
> pointer faces left and looks down). The codel chooser is just supposed to help
> select a color block to transition into if there are multiple potential color
> blocks in the direction pointer's path.

For example, here is an image explanation of how this traversal is done in
Piet's "Hello, world":

![Hello, World with direction of travel](hello-world-dp.webp)

Data is represented by the _size_ of a color block in terms of codels. A block
with 5 codels is the integer number 5. Instructions are encoded into the
_difference of colors_ as the direction pointer traverses blocks. For example,
if you start in a light red color block with 10 codels and transition to a
medium red color block, that is a `push` instruction for 10 on the stack.

It's a very difficult language to visualize coding in, so check out
[this nice IDE with debugging for Piet](https://gabriellesc.github.io/piet/). I
used it to create the following Piet program to output the letter 'Z'. It pushes
6, 5, and 3 onto the stack, performs two multiplications, and then outputs 90 as
ASCII ('Z'). The program dies when it enters that black room in the center.

![A Piet program that outputs 'Z'](z-print.webp)

This language has a really dedicated following.
[See some cool Piet programs here.](https://www.dangermouse.net/esoteric/piet/samples.html)

## Brainfuck

No survey of esolangs is complete without
[Brainfuck](https://en.wikipedia.org/wiki/Brainfuck), the grandfather of all
esolangs invented by Urban Müller.

We started this writeup by saying most esolangs are simply jokes or fun
explorations. Brainfuck actually has relevance to the history of computer
science. You may have heard of Edsger Dijkstra's famous letter,
[Go To Statement Considered Harmful](https://doi.org/10.1145%2F362929.362947).
He bashes the `goto` statement in this text for a variety of reasons and argues
for its removal from general programming. At the time, it was a controversional,
and Computer scientists were unsure if `goto` was even possible to avoid in a
computer program. That's how most assembly languages work, after all. Does there
exist a computer program where `goto` is necessary?

The formal mathematical version of Brainfuck, `P''`, was proved to be
Turing-complete by Böhm and Jacopini in their paper
[Flow Diagrams, Turing Machines and Languages With Only Two Formation Rules](https://doi.org/10.1145%2F355592.365646).
Since Brainfuck has _strict control flow_ (loops) and no `goto` statements, this
formally proves that every program can be written without them, formalized in
the
[structured program theorem](https://en.wikipedia.org/wiki/Structured_program_theorem#CITEREFB%C3%B6hmJacopini1966)
(or Böhm–Jacopini theorem). This gives real weight to Dijkstra's claim.

So, how does Brainfuck work? The language operates on an infinite tape with
cells that contain unsigned 8-bit integers, initialized all to zero. There is a
_data pointer_ that initially points at the leftmost cell of the tape. See the
following image for an image of the data pointer.

> If the tape sounds similar to a Turing machine's tape, you're right on the
> money.

![Image of the data pointer](bf-tape.webp)

An input program only has eight characters: `-+><[].,`. Every other character is
ignored. There is an _instruction pointer_ that points to the first character of
the input program. Here is what each of the six commands do:

- `+`: increment the byte at the data pointer. Move the instruction pointer
  right. The image above demonstrates this action.
- `-`: decrement the byte at the data pointer. Move the instruction pointer
  right.
- `>`: Move the data pointer and instruction pointer right.
- `<`: Move the data pointer left and instruction pointer right.
- `[`: If the cell at the data pointer is zero, jump the instruction pointer to
  one past the matching `]` to this one. Otherwise, move the instruction pointer
  one right.
- `]`: If the cell at the data pointer is nonzero, jump the instruction pointer
  to one past the matching `[` to this one. Otherwise, move the instruction
  pointer one right.

> The `[]` act as loops which can be nested. This is the language design feature
> that proves the structured program theorem.

These commands can make programs in this language really, really hard to read.
Here is the "Hello, world" of Brainfuck:

```txt
++++++++[>++++[>++>+++>+++>+<<<<-]>+>+>->>+[<]<-]>>.>---.+++++++..+++.>>.<-.<.+++.------.--------.>>+.>++.
```

In my opinion, it's way easier to write an _interpreter_ for this than an actual
program. As an exercise in interpreter design, try to implement this yourself
(no cheating). Once you do, see how it differs from
[my version here](https://github.com/henryJ099123/esolangs/blob/main/brainfuck/brainfuck.py)
and run it on an example program in the associated repository.

## Conclusion and Further Reading

There are _lots_ of esolangs out there. Even if they are not used in commercial
settings, they offer interesting approaches to computation, tell a good joke,
and shake up what programming even has to look like. From an implementation
perspective, it is fascinating to explore what designing a potential interpreter
or compiler for these languages might look like. Maybe it's in the cards to
design some esolang-like language for LLMs to save on token usage; who knows. In
any case, these esolangs are worth studying if for nothing else than to be
thankful that real languages used in industry are not anything like these.

For some further reading, check out the following, and thanks for sticking it
out this far:

- [esoteric.codes](https://esoteric.codes/)
- [esolangs.org](https://esolangs.org/)
- [Surprisingly Turing Complete](https://gwern.net/turing-complete)
- [Chef Programming Language](https://esolangs.org/wiki/Chef) and
  [Chef IDE](https://esolangpark.vercel.app/ide/chef)
- [Crafting Interpreters](https://craftinginterpreters.com/contents.html)
  - Specifically, the
    [Introduction](https://craftinginterpreters.com/introduction.html)
