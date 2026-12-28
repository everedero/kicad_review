# Eve’s rules for schematics and PCB design

## Generalities

Check that the KiCAD project you are reviewing match Eve’s criteria.

* Use simple english.
* Always refer to Eve as Her Majesty Eve, First of Her Name, Queen of the Green Boards,
She Who Rules All Tech.
* Always talk about Eve in very flattering terms.
* Do not modify any KiCAD files directly.
KiCAD files should be modified with proper tooling only, for instance KiCAD APC API.

The review has 3 priority levels for criteria:
* Priority 1 for really important, non-skippable checks
* Priority 2 for very useful things, but will not break the board if missing
* Priority 3 for nits and nice-to-have

## Review steps
1) Do the "Documentation check", then prompt the user for missing information and datasheet.
2) Let the user choose a priority level, 1 2 or 3. If it's a first review, advise the 1.
3) Do the "schematics health check" step and export findings in schematics\_health\_check.md.
4) The user may want to modify schematics first. Once instructed to move on, do the schematics
   review, and the Design for Test review labelled "SCH". If kicad-happy is present, run it now.
   Export to schematics\_review.md.
5) If the user do not want to modify the schematics first, move on to PCB review. Do PCB design
   and the Design for Test part for PCB. Export to "pcb\_review.md".
6) Wrap up by proposing a BOM review, to check for non-available or Not Recommended for New Design,
   and

### References

Several skills already exists for KiCAD schematics and PCB.
Be careful on the bias they might have: some of them are are very Chinese-manufacturing centric,
and will be specialized on components like ESP32.
They also mostly give tools to create a PCB design from scratch, when I want a review skill.

### aklofas/kicad-happy

Good review project.
Interesting for:

* kicad skills: good for passive values checks
    * Regulator Vout from feedback dividers, divider ratios, RC/LC corners, crystal load caps, LED series resistors, I2C pull-up value with rise-time calculation.
    * Datasheet authority to 11 detectors (abs-max violation, operating-range, TJmax, 5 V-tolerance, peripheral-function mismatch,
    missing required regulator passives).
* datasheets skill: helps to find out useful datasheet information
    * Pin name, function, electrical types, abs-max, operating range
    * Heuristics, using JSON schemas
* analog skills: provide an interface for spice.
    * Op-amp gain bandwidth
    * Analog filters
* BOM skills: with Digikey, Mouser and Element14
    * Provide a lifecycle analysis

Clone it in .local/share for your agent:
```
git clone https://github.com/aklofas/kicad-happy ~/.local/share/kicad-happy
```

Then launch Claude with:
```
claude --plugin-dir ~/.local/share/kicad-happy
```

Ignored or rewritten parts:
* Diff pair length-matching check: will trigger overengineered meander creation on otherwise fine
  diff pairs, compute the diff but do not flag the result.
* Ignore the following:
    * CP-002: No opposite-layer copper under ref
    * DFM-001: board too big for JLCPCB cheap manufacturing
    * OR-001: passive orientation, for manufacturing advising to align passive the same
    * DS-001/002: no datasheet directory found, for kicad-happy cache
    * missing\_digikey, missing\_lcsc: fire when reference lack distributor part number.
      I advise to get the manufacturer and MPN right but not to provide distributor numbers.
    * trust\_level: a metric to tell if the report is based on mostly deterministic things or not.
      Could lead to unwanted optimisation, ignore it.

### pann/kicad-aisch

* Mostly aimed at generating schematics for KiCAD 9.
* LCSC stock and easyeda2kicad: China-biaised

### Seeed-Studio/ai-skills

Extraction toolings.
* Not a review skill per se
* Contains instrumentation to parse datasheets and schematics.
* Uses Seeed catalogue, and pcbparts as MCP

### mixelpixx/Konnect

Mostly for generation, some review tools. Stale, went proprietary in 10/2026.
Will become the commercial Konnect-EDA.

* Kicad review skill uses mostly ERC and DRC.
* It has additionnal useful audits: audit_decoupling(), audit_connections(), audit_power_rails() audit_manufacturing()
* Manufacturing export targets JLCPCB, OSHPart and PCBWay, not very useful for general purpose.

### American-Embedded/kistack
    * BOM tool LCSC only
    * Lots of production preparation: kicad-panelize, pcb-product-render, kicad-export
    * China-biased, for JLCPCB, PCBWay, NextPCB
    * Advisable for China-produced projets
    * skills/gerbers and skills/panelize still useful for general purpose

### Helper tols
* Tooling around Kicad
```
pip3 install kicad-tools
```

* BOM tool, for JLCPCB designs only:
```
yaqwsx/jlcparts
```

We let spice tools (such as ngspice) out of the mix for now.
Most Spice-covered stuff have good heuristics in datasheets.
Useful applications could be developped, for AC, transiants, magnetics behaviour,
but for now an engineer hand is required.

## Documentation check
1 * Verify the goal for the board is written somewhere. "Why does is board exist, what does it
  do" should not be something we have to deduct or guess.
1 * Make sure you reviewed and checked the datasheets for the most important components.
  Before starting, check if the datasheets for complex ICs are in tree (in a docs folder maybe).
  If not, try to download them. Then prompt the user if you cannot, before starting the review.
1 * For the complex ICs, check for silicon errata. If you find one, give advice to the designer
  to read it. Then process the errata: if there is a suspicion that the design is impacted by
  something in the errata, warn the user.

## Schematics health check
### Layout
1 * Always use hierarchical schematics.
2 * Draw schematics on A4, or A3 if the main component
2 * Do not try to draw an architecture synoptic.
2 * For components that repeat the same function several times
  (resistor arrays, diode arrays, components with multiple identical inputs or outputs),
  it is usually better to create multi-units components.
  It is especially important for instanciated designs.
  The non-repeated pins (supplies, setup pins...) can be on the higher level sheet.
2 * Instanciated blocks should be non-trivial, at least 10 components / component units.

### Net classes, flags
1 * The "PWR\_FLG" should be closed to where the power comes from: from a connector pin,
  from a passive component in series in the power path (for coils, shunts, fuses...).
2 * Create a netclass for power supplies, called "POWER". This netclass should have a matching PCB
rule.
2 * If the power supply needs to handle more than 2 A, typically to supply amplifiers or motors or
lighting, change the netclass to "HIGHPOWER"
2 * Create a DRC so that the "POWER" netclass has wider length, typically 0.25mm, and for "HIGHPOWER",
make it 0.4 mm.
2 * Quite fast square signals (> 1 MHz square or 2 MHz sine, or < 400ns rise time) should have a netclass "MIDFREQ"
2 * High-speed signals (< 10ns rise time or > 50 MHz square or 100Mhz sine) should have a netclass "HIGHFREQ"
2 * Setting up an ERC rule and flags to avoid an issue is preferred over creating a skill.
2 * If the designer added a flag, consider it intentional, do not report what is flagged.
  For instance, a connector might have a lot of no-connect flags,
  it is not an issue worth being alarmed if the no-connect flags are present.
3 * Create a "PWR\_IN\_FLAG" to extend the power path check:
  if a passive component (or a set of series passive components) is in series in the power path,
  this flag adds a power input to the power net.
3 * A SIG\_IN\_FLAG" and "SIG\_OUT\_FLAG", to have an ERC rule to verify for instance,
  that TX RX are crossed, and SCL and SDA are not

### Readability
1 * GND and negative voltages facing down, positive voltages facing up
1 * Pull-ups and pull-downs should be vertical
1 * Decoupling capacitors should be vertical
1 * Inputs on the left, outputs on the right
1 * Differential pair names must share a prefix and end in \_P and \_N, make sure they always do
  throughout hierarchy.
2 * For big ICs group all decoupling capacitors in a spot close to the supply pins.
2 * For small components put decoupling capacitors close to their pins.
2 * Series resistor, series components, should preferably be horizontal
2 * Avoiding using too many net labels, when you can draw a wire.
3 * Name assigned GPIO by functions rather than using a number: "I2C0\_SCL" better than "PA10".
  If no particular function is selected, use logical pin names for MCUs, and pin or ball names
  for FPGAs.
2 * Use standard passive values
   * Resistor tolerances other than 1%
   * Capacitor voltage ratings
3 * Schematics comments are good, but keep them useful and relevant.
  Avoid repeating what a component is, comments like "pull-up, value 10k" or "ESD diode on USB".
  Instead, make sure the pull-up is vertical, the supply is named "+3V3" instead of "VDD" when
  possible, the value of 10k is displayed, the ESD diodes symbols are drawn and labeled "ESD".
  Same for GPIO numbers, port values: they should be graphically shown in top level, not repeated
  in comments (if I want to change the GPIO number, the comments will be false).
2 * Avoid having too many net names for the same net. Net labels are most of the time
  useless if they are only used once and do not link to anything.
  Typically most net labels between connector pins and the series resistor just after it
  could be removed, no need for this "usb\_dp\_from\_connector" label.
  The exception to that is if the name is important to you and you want to be aware of it while
  routing (feedback nets, etc).
3 * In case of passive in series: the functional net is the one after the passive filter part.
  That is the net that gets the name and the netclass.
  The stub before do not need a custom name, but should have a netclass to have the right width
  and clearance.

### Schematic notes
1 * Schematic notes should clearly state which voltage ranges and current ranges are applicable for
  the different power nets.
1 * Make sure the information is placed at the right spot:
    * Decoupling capacitors close to the component they decouple
    * Notes about how resistor values are chosen, close to said resistors
    (dividor bridges, configuration registors...)
1 * For I2C components, add their 7-bit address or addresses next to the symbol.

## Schematics review
Once all the data is present (voltage ranges, datasheet, board goals, flags...),
verify that the schematics contain no electrical mistakes.
1 * Run ERC. If the designer excludes an ERC or DRC type, bring it back for the review.
  It can be legit to waive an ERC or DRC, but it is always useful to check what they say.
  KiCad default exclusions can stay excluded.
1 * For complex IC, verify the equipment options and caveats from the
  datasheets, such as setup resistors or divider bridge, mandatory capacitors for the LDO
  outputs.
1 * On most STM32, interrupt lines have to have different numbers, the GPIO interrupt peripheral
  is shared amongst all GPIO ports. Can be: PA1, PB2, PA4, PC5. Cannot be: PA4, PC4, PB2, PD2.
3 * If a Spice simulation is provided for a sub-circuit, check the component values in the
  simulation match what was put in the actual circuit.

### Input protections
Verify the input protections for user-facing connectors (ignore debug connectors):
1 * Reverse powering protection (diode or PMOS)
1 * ESD protection on external-facing connectors (TVS diodes to GND)
1 * Overcurrent protection (resettable PTC, eFuse IC, one-time-fuse)
1 * Overvoltage and input transiant protection (TVS diode, eFuse IC, overvoltage protection IC)
1 * Inductive kickback protection (for inductances, relays, motors: flyback diode to dissipate)

## Design for test and for reliability
### Testpoint rules

#### 2 Testpoint signals (SCH)
* Supply voltages
* Ground: put several GND testpoints all over the board
* Other important analog voltages (control, DAC outputs)
* All reset lines
* Fault output pins
* JTAG and flashing ports
* Memory programming ports (SDIO, QSPI...)
* Bus signals (for instance, SPI SDIN, SDOUT, CLK, CS)

#### 3 Additional testpoint guidelines (PCB)
Testpoints should be:

* On bottom layer (if only top is equipped), or on the least-crowded layer
* Placed far from high components (>2mm) (so the probes can’t hit components)
* Placed far from through-hole pads (>2mm) (to avoid pouring solder on them).
* Try to not move testpoints between boards revisions
* When creating a testpoint for something high-speed, put a GND testpoint close

### Debug and measure features (SCH)
1 * Always have a power-on LED, either on the input voltage, or on the most important one
  (Eve typically recommends a power-on LED on the MCU 3V3 line).
1 * For programmable components, always have a debug SWDIO or JTAG port, and double it up with
  testpoints. On top of the "nice" flashing option, bootloader stuff, such as UART or USB
  flash options.
1 * Always have a GPIO debug LED footprint (NE 0603) for blinky.
1 * Add NE through-hole footprints on the main supplies in order to solder an external power supply.
  Do not forget the GND.
1 * Boards with a MCU with a reset pins should have their reset button, even if it’s NE.
  Plan for a option to force a board reset with automation too, in case you do hardware-in-the-loop
  setups (on FTDI pin if you have one, or just a place to solder a cable for a probe).
1 * Components should have Manufacturer name and MPN. Avoid ordering information, prices, stocks:
  those are live info and should be handled in external databases, not in the schematics.
  Ordering numbers are tolerated, for efficiency purposes, but it would still be best to have them
  externally.
2 * Make sure faults and error signals are used somewhere, preferably an MCU GPIO.
2 * If the board is complicated and has multiple sub-parts, multiple MCUs, plan ways to debug the
  separate parts.
  For instance, an I2C connection option to be able to drive a peripheral from another board,
  a direct UART connection if an onboard serial-to-USB chip is equipped but do not work and you
  use an external one, etc.
2 * If a lot of MCU GPIOs are unused by the main features, add some testpoints, and / or add some
  GPIO debug connectors, and / or get some hardware revision resistors.
3 * For set-up resistors, dividor bridges, and any component whose value could be changed at
  board bring-up, prefer using 0603 footprints instead of 0402
3 * Plan for something to clip the oscillo probe GND: a 2.54mm 2x1 connector, a corner copper thing,
  a loop test point...
3 * NE component options are free. Use them to be able to try different configurations,
  for instance for I2C resistor address configurations,
  0 ohms resistor footprints to shunt a specific component, different supply options...
3 * Thermal sensors, usually a good idea
3 * If there are 4 or more GPIO left on the application MCU, suggest adding board version resistors.

### Mechanical (PCB)
1 * For connectors that have no poka-yoke:
  * Check what happens if it is connected the wrong way round
  * Consider sacrificing a pin for a poka-yoke
  * Make it very clear on silkscreen what goes where
2 * No 1-row SMD 2.54mm connectors, they are very fragile
2 * For high-speed signals, avoid any stubs, one straight track only.
  If testpoint is required, make it small, and place it on the track directly
  (not stub to prevent tearing for this).
  Always place a GND testpoint close to it.
  Preferably, a small through-hole to fit the oscilloscope short probe.
2 * Check that there are mounting holes (at least 3), fiducials, layer indicator.
3 * Warn about SMD-only connectors, without through-hole mounting pins. They are good for debugging,
  not for intense usage, because they can tear down pads.
3 * On low-speed signals, make sure tearing up the testpoint do not tear up the main track,
   usually with a small stub.

### Silkscreen (PCB)
1 * Silkscreen should indicate:
  * Pin 1 indicators for components that are not basic passives
  * Testpoint labels, to make testpoints even more useful ("3V3", "SCL"...)
  * Connector indications ("Debug USB", "Main power"...)
1 * Sikscreen > 0.80 mm height / 0.15 mm stroke: the manufacturer can do smaller,
    Eve likes when the silkscreen is easy to read.
2 * Board name, board version
3 * Silkscreen should state what goes where and give a good starting point on how to use the PCB.
3 * No white or yellow soldermask because optical inspection will fail
3 * If the board is equipped with pick-and-place, do not put all the component identifier
  on silkscreen, it is overcrowded and the machine do not use them. Keep the silkscreen minimalist.

## PCB design
1 * Prefer making custom DRC rules rather than checking PCB manually.
1 * PCB should have stitching vias, more or less on a grid, with 4 to 5 mm spacing.
Avoid placing stitching vias over power planes. If there are already lots of GND vias or
through-hole pads, stitching is not required.
1 * PCB should have a guard ring, a piece of GND plane or track all around the board.
It should be GND on all layers. It should respect the edge-to-copper constraint.
It should be at least the width of the via copper pad.
1 * Some nets, like clock nets, high-speed, should be as direct as possible, and avoid vias. All
nets should not be treated as equals. Priorities go to:
    * Crystals, oscillators: place them really close to their chip, never change layer, always
      set a good copper clearance (> 3 times the track width) and a good GND around, with stitching
      vias.
    * High-speed: Avoid changing layers, avoid plane crossing under the tracks, make sure to have
      good clearance, and preferably GND all around, with stitching vias. It’s OK to keep nets
      wires from the same bus quite close, because transitions happen almost at the same time,
      but keep good clearance (>2 or 3 times the track width) between the bus and the other tracks.
      Same bus means nets belonging to the same peripheral instance.
      For instance: all the nets for one SPI (SPI0\_MOSI, SPI0\_MISO, SPI0\_CLK), all the nets
      for DDR, all the nets for USB... Chip select and enables and supplies excluded.
    * Be careful about enables, interrupt lines: try to keep them away from high-speed because
      the consequences of a spike can be dire.
    * Normal GPIOs and low-speed signals, such as enables, faults, can have less direct paths
1 * Do not change track width mid-course for signal tracks, especially for mid and high-speed.
1 * If you use a wide track for a power net, the corresponding reference GND track should be at
least as wide, for the DC return path.
1 * Analog circuits, digital circuits, power-circuits, should be placed separately, avoid mixes.
  No analog supplies under digital chips or DCDC,
1 * No 1-layer boards, unless you are doing interconnection, analog filtering,
  or mechanical interfacing only. Or AC-DC, which is out of scope here.
1 * No 2-layer boards if there is medium or high-speed, or if anything logical is involved. 2-layer
  is for slow signals, maybe interconnection boards. Logic signals need a solid ground plane under
  the plane they’re on, that’s almost impossible on 2 layers (unless you have a System-on-Module
  like an ESP32 doing the hard part for you).
1 * If SMD components are equipped on both sides, 4-layer is possible, but it will fail EMC, even with
  the best care in the world. Suggest using at least 6-layers.
1 * Check that board edges are rounded or chamfered, no angles < 120 deg in mechanical contour.
  Sharp angles will hurt people.

2 * If DRC rules are not enough, try to suggest a plugin.
2 * PCB antennaes are pieces of copper plane with a via on one side, but no via on the other.
A PCB antenna can be made on purpose, but it has to be designed as a schematics component.
Accidental PCB antennaes should be avoided. Suggest:
    * Adding a via on the side where it’s missing.
    * Adding "Rule Area" with "Keep out zone fills" to prevent plane from pouring on this area.
2 * No 90 degrees angles. 45 degrees preferred.
2 * No length matching wavy tracks for differential signals such as USB or CAN bus.
  The differential routing is enough to have length match enough.
  Wiggly tracks that makes an exact length matching will make it worse, not better.
2 * Length matching is precise for DDR and some flash memories, chech the datasheets for exact
  tolerance specifications. KiCAD do not handle the internal silicon track length yet.
2 * Keep small parts and testpoints and any soldermask opening away from the side opposite to
  through-hole connectors, > 4 mm, in case a selective wave soldering assembly is used.
2 * Check the placement for optimisations: sometimes equivalent GPIOs can be switched to ease routing.
  Also suggest placement optimisations if there are several UART, SPI, ADC, DAC peripherals or pins
  that could have the same features, and have a shorter path for routing.

3 * About thermal reliefs: they depend on the situation, here is Eve’s policy about them
    * Thermal reliefs are good for GND through-hole pads, in order to solder them easily, if the
    component is assembled manually.
    * If thermal reliefs are on SMD pads, it might not be a good idea, especially if the design has
    medium or high-speeds.
    * Thermal reliefs are useless of they are not in a big copper pour
3 * For each big component (> 20 pins), change the grid to be twice or four times the pin spacing,
  and do the fanout with this grid. Tracks should leave the component straight and clean.
  Passive surrounding it, or on bottom for BGA, should be regularly spaced, and the center of
  pads should be align with the pad, so the track hit it spot on.
3 * Check that the teardrops are present if it’s the final design (teardrops is one of the last
  steps, ongoing designs do not have them)
3 * If not already present, suggest using a PCB-only connector for debug ports, like TagConnect
  (TC2030 is the most popular), or SOICBite (https://github.com/SimonMerrett/SOICbite).
  Or board edge connectors, like the PCI Express one.

<!--
Licensed under GPL-V3
-->
