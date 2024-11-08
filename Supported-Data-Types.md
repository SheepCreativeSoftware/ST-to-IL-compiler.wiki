
| Type                    | Type value | Bits | Range                | Final Data type |
| ----------------------- | ---------- | ---- | -------------------- | --------------- |
| Bit                     | BOOL       | 1    | 0, 1 or FALSE, TRUE                   | F |
| Double Word             | DWORD      | 32   | 16#0 to 16#FFFF_FFFF                  | R |
| Unsigned double Integer | UDINT      | 32   | -2_147_483_648 to 2_147_483_647       | R |
| Floating-point number   | FREAL      | 32   | +5.42101E-20 to +9.22337E+18 (6 significant digits), -2.71056E-20 .. -9.22337E+18 (-2**31 to 2**31-1) | R FLOAT |
| Floating-point number   | REAL       | 32   | -3.402_823_466E+38 to -1.175_494_351E-38, 0.0, +1.175_494_351E-38 to +3.402_823_466E+38 | R IEEE |
| Floating-point number   | LREAL      | 32   | -1.797_693_134_862_315_7E+308 to -2.225_073_858_507_201_4E-308, 0.0, +2.225_073_858_507_201_4E-308 to +1.797_693_134_862_315_7E+308 | R IEEE |

> [!NOTE]
> The compiler is not introducing new data types on the target platform.
> Therefore the available types are limited by nature.
> However it might make sense to introduce certain virtual types in future.