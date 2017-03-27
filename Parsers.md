## Overview

A parser is, for our purposes, a component which, given a token stream, identifies syntactic relations between the lexemes in that token stream, aggregating the tokens into larger structures. That is, to put it crudely, where a lexer takes a stream of characters and groups them into "words", a parser takes "words" and groups them into expressions and statements and blocks. Thus, a lexer is built to understand lexical structure, and a parser is built to understand grammatical structure (a higher level of organization). The interpreter, then, attaches a semantics to the grammatical structure supplied by the parser.

Just as it is rare to write a lexer by hand, it is even rarer to write a parser by hand, and so we delegate the process of parser generation to special tools built for that purpose. The UNIX tool that has traditionally been used to generate parsers is called yacc, which stands for Yet Another Compiler Compiler. PLY is a popular Python-implementation of the UNIX lex/yacc tools, and this file defines the rules by which PLY will create the parser for our method-definition language (i.e., the domain-specific language in which we will define the methods in a given planning domain).

## Ply

Our parser implemented in Python, using the PLY library PLY is a popular Python-implementation of the UNIX lex/yacc tool, and a PLY parser file is simply a regular python that defines variables and functions that PLY interprets as rules for building the finite state machine. The resulting finite-state machine, which PLY generates in Python, is in our case used to parse our method-definition language (i.e., the domain-specific language in which we will define the methods in a given planning domain).

More information on the PLY module and how it works can be found at the following URL: http://www.dabeaz.com/ply/ply.html#ply_nn1

## Contents

Our code base currently relies on only one parser:
- [Meth Parser](https://github.com/CMSC722/RAE-SeRPE/wiki/Meth-Parser)