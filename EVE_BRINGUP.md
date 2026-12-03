# KiCad project bringup helper skills for LLMs

The goal is to use LLM to guide the bring-up test and measurements.

Bring-up happens when a new board prototype is received: the engineer has to verify
that the board design is valid.

Once this is done on one board, the rest of the boards can be checked more quickly,
we just verify that the manufacturing went well.

This repository also contains exemple of human-made bring-up reports, with their
incompleteness and imperfections.

The LLM should:
* Parse schematics to find out the different subcircuits to be tested
* Parse datasheets to find the acceptable limits and ranges
* Create a test plan spreadsheet

The LLM should not:
* Fill in the test plan
* Modify anything on the user measured values

## Test plan structure
### Reception
0) Touch a ground to discharge your ESD
1) Label each board
2) Visual inspection: check for "Manhattan" and solder balls. Use light.
Do not be afraid of using a magnifier.
3) Check all power supply lines with an ohmmeter. The value is not precise and varies, due to capacitors mostly, but it allows to check that no short-circuit happens.

A good practice is to have an array with each board number, and the rough "resistance"
value for the main power lines.

### Power supply
Each DC power supply needs to be measured, preferably with a good precision voltmeter.
In some cases the DC rise times have to be respected (first 5V, then 3V3, then 1V0...),
if it’s the case it is necessary to measure it.

For fancier testing, measure the power supply noise with an oscilloscope (this can also
be part of signal integrity).

Measure currents at different use case scenarii: sleep or idle mode, on but not doing
anything, on with a peripheral activated, on with a stress test running...

## Functional
The functional testing is here to check each subsystem separately and verify they all work.

Zephyr samples are ideal for those tests.
Verify EN GPIOs, ADC, USB, memories, networks...

## Signal integrity
This is the fanciest type of testing, also the first one we skip because it demands good
quality oscilloscopes and lots of time.

The goal here is to check the signal quality.
For digital signals:
* High value voltage, low value voltage
* Rising and falling time
* Presence of overshoots or noises

For power supplies:
* Rising and falling time
* Precise value
* Noises

For analog signals:
* Conformity to whatever spec the analog signal has

## Thermal
Use load resistors and/or stress tests to make sensitive components deliver close to their
recommended max powers.
Use a thermal camera, and cross-check with the onboard thermal sensors.

Verify the temperatures are lower than the recommended max from datasheets.
