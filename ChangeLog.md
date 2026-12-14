# Change log

## 1.1 (2026-12-14)

The rules of 1.0 are unchanged. This version adds a formal grammar and fills the gaps that 1.0 left open, following the language's philosophy: sentences close to plain English, with mathematical notation where it is clearer.

- Formal grammar in `grammar/astra-1.1.ebnf` (ISO/IEC 14977 EBNF), and the constraints a grammar cannot express (README section 13).
- Lexical rules: UTF-8 files with the `.astra` extension, one statement per line, `#` comments, insignificant indentation, keywords without regard to letter case, case-sensitive names, numbers, units, ISO 8601 dates and strings (section 11).
- An optional version line, `Astra 1.1` (section 11.10).
- Declaring a component with `of`, how references to components are read, and `set … of … to …` for properties (section 2).
- Space attributes `static` and `dynamic`, the space's date, and the form and meaning of each universe action (section 3).
- The form and meaning of each observer setting and action, the `in front of`, `behind`, `above` and `below` positions, and frame axes (section 4).
- Product types, the default product, several output blocks, and the common product settings (section 5).
- `Step` lines: optional numbers as labels, optional durations, and the order in which steps and actions run (section 6).
- Set conditions with owners and `and`, `or`, `not` (section 7); the forms of `System[…]` and named systems (section 8).
- Functions and named values in mathematical notation, and a common set of math, comparison and logic operators. Host-language functions remain allowed as an extension (section 9).
- Default block attributes, when an `End` marker can be left out, how many blocks a script has, and what a script holds outside the blocks (section 1).
- What full, partial and interactive implementations and extensions are (section 14), and how versions change (section 15).
- Spelling corrections throughout.

## 1.0 (2023-01-09)

First version: environment blocks, object types, reserved constants, universe and observer actions, observer settings, sequences, processes, product types, sets, systems and functions.
