# What Programming language
### Disclaimer
---
The project is still on planning phase as it requires the file system and the executable architecture to be executed
---
This page is going to be dedicated to documenting thoughts and insights for the planning of the What programming language, that is planned to be the backbone of the VanadiumOS.
## Structure and Characters
| Character          | Meaning                                                                                                                                                                                                        |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@<value>`         | The `@`is the function selector, with each `value`representing a basic function.                                                                                                                               |
| `/<value>`         | The `/` is the specific parameter to any function.                                                                                                                                                             |
| `$(address)<value>` | The `$` is the parameter provider for the functions, with the value inside of <br> the parenthesis being the address on the memory, which can be replaced by<br> an `_` for the compiler to set the address itself |
| `x<value>`         | The `x` is the symbol used to determine that the following value is to be read as hexadecimal |

Observation: The syntax is meant to be written in a straight forward way, example:
```
@x01/x01$(_)x0A
```
The compiler will ignore any spaces or new lines, unless they are written with an `x` before them, as in the example.