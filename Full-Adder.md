### Process
In this experiment, I created a two-bit adder by combining a previously made half-adder and a new full-adder.   
 
Chips added: 7486 (XOR), 7408 (AND), 7432 (OR).   

Input: three switches representing x, y, and carry-in.   

Outputs: No LEDs, one LED for the sum (blue), one LED for carry-out (red), or both.   

***
### Truth Table

| X | Y | Carry-in | Sum | Carry-out |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 - Blue | 0 |
| 0 | 1 | 0 | 1 - Blue | 0 |
| 0 | 1 | 1 | 0 | 1 - Red |
| 1 | 0 | 0 | 1 - Blue | 0 |
| 1 | 0 | 1 | 0 | 1 - Red |
| 1 | 1 | 0 | 0 | 1 - Red |
| 1 | 1 | 1 | 1 - Blue | 1 - Red |