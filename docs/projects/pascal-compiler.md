# Pascal-like Compiler

A small programming language implementation that takes source text through lexing, parsing, and interpretation. The language supported conditional statements.

<p class="project-meta">Language tooling · Lexing · Parsing · Interpretation</p>

## Implementation

1. **Lexer.** Scans the source text and splits it into tokens, such as keywords, identifiers, and numeric literals.
2. **Parser.** Checks whether the token sequence follows the language’s syntax.
3. **Interpreter.** Executes the program, including evaluating conditions and choosing which branch to run.

The three stages gave each part of the implementation a specific job. A syntax problem could be identified during parsing, before interpretation began.

[Explore the compiler walkthrough on the homepage.](../index.md#compiler-title) The walkthrough uses an illustrative Pascal-like example.
