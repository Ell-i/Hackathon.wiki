In order to make sure that the forward control works correctly and the parameters are reasonable, it is best to test the forward control circuitry piece by piece.  Otherwise there is a relatively large danger to burn components.  

## List of steps

1. Add a pull down resistor to the driving FET gate; this is missing from the schematics
2. Test that the driving FET works correctly
3. Test that the switching FET works correctly
4. Add a coil and a resistive load, and test the almost-complete circuit

## Pulling down the driving FET gate

This is left as an exercise to the students.  

## Testing the driving FET

![Testing the driving N-FET](LED-driver-forward-control-test1.png)

Figure 1. A circuit used to test the forward control software with the driving FET

## Testing the switching FET

![Testing the switching P-FET](LED-driver-forward-control-test2.png)

Figure 2. A circuit used to test the forward control software with the driving FET

## Testing the coil

![Testing the circuit](LED-driver-forward-control-test3.png)

Figure 3. An almost complete circuit, tested with a resistive load
