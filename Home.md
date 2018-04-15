Welcome to the automata_final_project wiki!

To run

python grammar_lexer.py

Pocedure

The supplied .g grammar files are parsed and production carried out to create a sentence.

The lexer then uses an xml dictionary to create tokenize the words and create a symbol table containing what part of speech they belong to

e.g. `run: verb, Tom: noun`

The individual words are then fed into a language FSM to check for syntactic analysis. Reaching final state means a production-rule generated sentence is grammatically correct.

Though grammatically correct a sentence may still be lexically incorrect. e.g.

1. `I[pronoun] drank[verb] juice[noun.]`
2. `I[pronoun] ate[verb] juice[noun.]`

Although 2. maybe reach final state of FSM it is lexically incorrect.