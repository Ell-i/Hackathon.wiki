![PoE LED driver schematics with low-pass filter highlighted](poe-buck-power-led-driver-annotated.png)

The circuit can be broken into the following networks:
```
PoE:+, R2:1, Q1:S
R2:2, R1:1, Q1:G
R1:2, Q2:D
PWM:1, Q2:G
PoE:-, Q2:S, D2:A, C1:-, Rshunt:2, C2:2
Q1:D, D2:C, L1:1
L1:2, C1:+, D1:A
D1:C, R3:1, Rshunt:1
R3:2, C2:1
```

This is not really helpful, but mainly illustrates that a circuit network can be described textually and fed into analysing programs. No, not helpful at all. Will have to provide a pretty picture.