### Process
I created a two-bit adder by combining the previously made full adder with a half adder.


### Truth Table   
Inputs A1 and A2 go into the half-adder, therefore their result is shown as the Cin. Then, inputs B1, B2, and Cin go into the full-adder, with sum and carry out as outputs. This created the desired outputs for the two-bit adder.

| A1 | A2 | B1 | B2 | Cin | Sum | Cout|
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |