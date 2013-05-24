The buck converter used in the design requires a minimum PWM frequency of 50 kHz.  With lower frequencies the system may still work but the used coil may saturate, causing a coil burn.  (In the present design, it is relatively hard to burn any other components but the coil.)  As higher frequencies are harder to control with software, we recommend to use the 50 kHz as the initial frequency, and consider using higher frequencies once the software works and there is some understanding of the CPU load and interrupt latencies.

This example code assumes the following ELL-i pin assignments:

* PWM output on [Arduino D5](Expansion headers] ([[STM32F051]] PA7), Timer 14 Channel 1

This pin was selected in order to have an independent Timer/Counter channel, thereby causing the least amount of interference with possible other functions.

```
static const int PWM = 5;

setup() {
   pinMode(OUTPUT, PWM);
   setPWMFrequency(PWM, 50000, 8);  // 50 kHz frequency, 8 bits resolution
}

/*
 * Alter the duty periodically from zero to 10% and back
 */ 
loop() {
   for (int i = 0; i < 26; i++) {
      analogOutput(PWM, i);
      delay(10);
   }
   for (int = 26; i > 0; i--) {
      analogOutput(PWM, i);
      delay(10);
   }
}
```
