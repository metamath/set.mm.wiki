`set.mm` is written in the Metamath file format, which can be viewed and edited by any ASCII editor which can handle its size (the precise technical specification of the language is given in Section 4.1 (p. 92) of the [Metamath book](http://us.metamath.org/#book)). However, individual proofs in `set.mm` are usually compressed, and it requires a proof assistant to write one. Two main proof assistants are available to design new proofs in Metamath:

## The Metamath program 
The Metamath program is an ASCII-based ANSI C program with a command-line interface. Along with building and verifying Metamath proofs, it can also be used to perform batch operations on proofs, reformat Metamath files, and generate web pages. Its command-line interface mode makes it rather difficult to build long and complex proofs, but it is still interesting to learn how e.g. substitutions work. 

Detailed instructions on how to use the metamath program can be found in its `HELP` built-in command, specifically in `HELP PROOF_ASSISTANT`. 

See [the main metamath page](http://us.metamath.org/#mmprog) for more on the Metamath program.

## MMJ2 
MMJ2 is a java-based GUI Proof Assistant for the Metamath language. It includes thorough file validation and proof verification, syntactic parsing of Metamath formulas and many other features. With its GUI and automatic transformation features, it is the preferred way to edit longer and more complex proofs, however it does not work directly on the Metamath files, but on a specific "MMP" file format for metamath proofs, which then have to be imported in metamath files.

David A. Wheeler produced two introductory videos "[Introduction to Metamath & mmj2](https://www.youtube.com/watch?v=Rst2hZpWUbU)" and "[Creating Functions in Metamath](https://www.youtube.com/watch?v=vE3v175cMKM)".

Detailed instructions on how to use MMJ2 can be found in the documentation folder included in its installation, or on the now archived [AsteroidMeta wiki](https://web.archive.org/web/20121123140347/http://wiki.planetmath.org/cgi-bin/wiki.pl/mmj2).

See [the main metamath page](http://us.metamath.org/#mmj2) for more on MMJ2.
***
