You can write a custom language name to, for example, use features of multiple languages, or remove features from a language. Each language name consists of tokens, which each add one or more instructions. A language name is valid if it:

* Does not add more than one instruction of the same character(s)
* Does not both use 2D mode and add an instruction that is more than one character long
* Does not contain any text other than tokens

# Tokens

For documentation, see each language's original webpage, linked from [[Supported languages]].

| Token | Language  | Instruction(s)                                   | Additional behavior           |
|-------|-----------|--------------------------------------------------|-------------------------------|
| H     | HQ9+      | `h`                                              |                               |
| Q     | HQ9+      | `q`                                              |                               |
| 9     | HQ9+      | `9`                                              |                               |
| +     | HQ9+      | `+`                                              |                               |
| ++    | HQ9++     | `+` `++`                                         |                               |
| +-    | HQ9+-     | `+` `++` `-`                                     |                               |
| C     | CHIQRSX9+ | `c`                                              |                               |
| I     | CHIQRSX9+ | `i`                                              |                               |
| R     | CHIQRSX9+ | `r`                                              |                               |
| S     | CHIQRSX9+ | `s`                                              |                               |
| X     | CHIQRSX9+ | `x`                                              |                               |
| B     | HQ9+B     | `b`                                              |                               |
| 2D    | HQ9+2D    | `>` `<` `^` `v`                                  | Enables 2D mode               |
| FIS   | FISHQ9+   | `i` `d` `s` `o` `k`                              | Enables deadfish behaviors    |
| H9F   | H9F       | `<` `>` `+` `-` `[` `]` `,` `.` `h` `q` `9` `dt` | Doubles bf tape size to 60000 |
| FTC   | HQ9FTC    | `f` `t` `c` `2` `+` `>` `m` `r`                  | Enables 2D mode and entropy   |
| F     | HQ9F+     | `f`                                              |                               |

## Notes

"FIS" is only valid immediately before the letter H (it must spell "FISH")