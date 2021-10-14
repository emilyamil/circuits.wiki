###  Goal: 
Output of the LEDs should stay green for ~3 seconds, yellow for ~1 second, and red for ~ 2 seconds. 
  
### Chips:   
 Right to left: Clock [555], Counter [LS393], Decoder [LS138], XOR [HCT86], Two-input NAND [HCT00], Three-input NAND [LS10].   
    
### Process:   
I began with a breadboard set up with a clock connected to the counter and decoder. To create the six second loop, I inverted an output from the decoder and connected it back to the counter.    
   
I did not having a working inverter chip, and instead used an XOR gate with one input always connected to the positive. Inverted outputs, such as for the yellow, are needed to keep them from being lit constantly.  
    
From the right, the clock input goes to the counter and the two-input NAND gate via a long red wire where it inputs the inverted output from the decoder. This enters the counter as the reset. The counter connects to the decoder via white wires, and the decoder has six outputs of longer red and blue wires.
      
The third/middle IC is the XOR gate used as an inverter, with one output always being positive as a black wire. This inverts the input to the yellow LED, the output of the decoder, and the output of the NAND gate to the reset.    
   
The one to the left of that is the two-input NAND which is used to combine the outputs for the red LED. It is also used in creating the feedback loop.    
      
On the far left is the three-input NAND gate that takes inputs from the decoder outputs and sends one output to the green LED.   
   
The custom inverter using an XOR gate to invert the yellow light was used, and two forms of NAND gates for the red and green lights were used.   
  
