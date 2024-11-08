
| Type                    | Type value | Bits | Range                | Final Data type |
| ----------------------- | ---------- | ---- | -------------------- | --------------- |
| Bit                     | BOOL       | 1    | 0, 1 or FALSE, TRUE                   | F |
| Byte                    | BYTE       | 8    | 16#0 to 16#FF                         | R |
| Word                    | WORD       | 16   | 16#0 to 16#FFFF                       | R |
| Double Word             | DWORD      | 32   | 16#0 to 16#FFFF_FFFF                  | R |
| Integer                 | INT        | 16   | -32_768 to 32_767                     | R |
| Unsigned Integer        | UINT       | 16   | 0 to 65_535                           | R |
| Unsigned double Integer | UDINT      | 32   | -2_147_483_648 to 2_147_483_647       | R |
| Floating-point number   | FREAL      | 32   | +5.42101E-20 to +9.22337E+18 (6 significant digits), -2.71056E-20 .. -9.22337E+18 (-2**31 to 2**31-1) | R FLOAT |
| Floating-point number   | REAL       | 32   | -3.402_823_466E+38 to -1.175_494_351E-38, 0.0, +1.175_494_351E-38 to +3.402_823_466E+38 | R IEEE |
| Floating-point number   | LREAL      | 32   | -1.797_693_134_862_315_7E+308 to -2.225_073_858_507_201_4E-308, 0.0, +2.225_073_858_507_201_4E-308 to +1.797_693_134_862_315_7E+308 | R IEEE |

> [!NOTE]
> The compiler is not introducing new data types.
> Data types for numbers and their corresponding bit width is mostly only relevant while source code is verified to prevent failures.
> On the final platform almost all number types have a width of 32 bits. 