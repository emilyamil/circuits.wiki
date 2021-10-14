### Process
I created a two-bit adder by combining the previously made full adder with a half adder. I had to use substitute chips as my kit did not have a working OR gate chip.   
        
White wires: ground and voltage.   
Blue and green wires: connect chips to create gates.   
Red wires: Connect to LEDs.    
   
Inputs: yellow wires using positive or negative for input.   
Outputs: No LEDs, one LED for the sum (blue), one LED for carry-out (red), or both.

### Truth Table   
Inputs A1 and A2 go into the half-adder, therefore their result is shown as the C-in. Then, inputs B1, B2, and C-in go into the full-adder, with sum and C-out as outputs.

| A1 | A2 | B1 | B2 | C-in | Sum | C-out|
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |