## Overview

This lexer, which can be found in the file `dom_lexer.py`, lexes the planning domain-description files that we've designed for our RAE/SeRPE system. This lexer differs from most lexers, however, in that the resulting token stream is merely discarded, and not used. Rather, this lexer builds during the lexing process a symbol table representing the planning domain described in the .dom file -- a table table that contains, for example, the set of valid objects; the set of rigid relationships and their values (these are essentially environmental constants); and the set of state variables, with their ranges.

## Details

[this file is not yet implemented]