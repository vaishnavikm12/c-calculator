# Four-function calculator in C

This command-line calculator reads an operator and two floating-point values. A switch statement selects the operation and the result is printed to two decimal places.

[View the C source](code) · [Open the project report](SIMPLE%20CALCULATOR.docx) · DOCX

## Compile and run

The source file has no extension. Use `-x c` to tell GCC which language to compile.

```sh
gcc -Wall -Wextra -x c code -o calculator
./calculator
```

In Windows PowerShell, run the compiled program with `.\calculator.exe`.

## Example cases

Enter the operator first, then both numbers separated by a space.

| Operator | Numbers | Expected response |
| --- | --- | --- |
| `+` | `2 3` | `Result: 5.00` |
| `-` | `3 8` | `Result: -5.00` |
| `*` | `2.5 4` | `Result: 10.00` |
| `/` | `9 4` | `Result: 2.25` |
| `/` | `9 0` | Division-by-zero error |
| `%` | `7 2` | Invalid operator |

The last two cases return exit status 1. The program expects numeric operands.

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
