---
title: "Silent Night, Routing Night: The KM271-WiFi v2 Prototypes Are Ordered"
date: '2026-12-26'
description: 'Five years after a board drawn from photos, the KM271-WiFi v2 and its reworked Ethernet extension are on their way to the fab. What changed since November, what the field simulation dug up, and which assembly traps I found just in time.'
image: /images/blog/2026/12/km271-wifi-v2-order-title.jpg
categories:
  - Hardware
  - ESP32
  - Heating
  - Smart Home
tags:
  - KM271
  - KM271-WiFi
  - Buderus
  - Logamatic 2107
  - ESP32-S3
  - W5500
  - Ethernet
  - openEMS
  - EMC
  - JLCPCB
  - KiCad
  - PCB layout
---

On Christmas night, most creatures are full, asleep, or both. This mole was moving copper areas around underneath an Ethernet jack. At about 03:15 on December 26 the final releases were built, and some twenty minutes later the order was out: the prototypes of the **KM271-WiFi v2** and its **Ethernet extension** are going into production together.

Nothing has been powered up yet, so this isn't a victory lap. It's the story of the last month of digging, including the parts where the simulator told me I was wrong.

![JLCPCB preview of both ordered boards: the black main board on the left, the white Ethernet extension on the right. The pink marks belong to the preview.](/images/blog/2026/12/km271-wifi-v2-order-both-boards-jlc.png)

## How a Cold Shower Became a Circuit Board

In 2021, my oil heating stopped about once a week with a flame sensor error, and sometimes I only found out under the shower. The Buderus Logamatic 2107 in my basement had a free slot for a KM271 communication module, but I didn't own one. So I [reverse-engineered it from photos](/blog/2021/reverse-engineering-the-buderus-km217), put an ESP32 on my own version and hoped for the best.

The best took a few attempts. The first board was about a millimetre too long on one side and needed a rasp, the controller only recognised the module once the presence detection resistors were in (0.0.3), and RX and TX were swapped until 0.0.4. The bytes travelling over that serial port also sent me into a side tunnel called [the remote serial debugging nightmare](/blog/2022/the-remote-serial-debugging-nightmare).

Then it stopped being just my problem. Assembled boards went out to other basements, Sven (dewenni) wrote [his MQTT firmware](https://github.com/dewenni/ESP_Buderus_KM271), the [ESPHome component](https://github.com/the78mole/esphome_components) grew with help from Sven, Jens and Bascht, and the [how-to page](/pages/km271-wifi-howto) grew along with it. Versions 0.0.6 and 0.1.0 followed.

Last month I showed [the redesigned v2.0](/blog/2026/km271-wifi-v2-finally): step-down converter instead of LDO, ESP32-S3, flashing over USB and a reworked ground return. That post ended with one unfinished tunnel, the extension board. This is where we pick up the shovel again.

## The Extension Gets a Proper Rebuild

The extension puts a W5500 Ethernet controller on top of the main board, for basements where WiFi gives up at the second concrete ceiling. The old v0.1.0 looked like this, riding on a 0.1.0 main board:

![The old Ethernet extension v0.1.0 plugged onto a KM271-WiFi 0.1.0, with the link LEDs lit](/images/blog/2026/12/km271-wifi-v2-order-old-extension-mounted.jpg)

And this is v0.2.2, as ordered:

![KiCad render of the Ethernet extension v0.2.2 in white, with the shielded RJ45 jack, the transformer and the W5500](/images/blog/2026/12/km271-wifi-v2-order-extension-iso.jpg)

The outline is familiar, but little else stayed put:

| | v0.1.0 | v0.2.2 | Why |
|---|---|---|---|
| 3.3 V supply | own LDO, two jumpers | from the main board | the LDO sat in the way of the isolation |
| Isolation | no rule in the layout | 2.54 mm between line side and all other copper, 1.4 mm at the LED pads of the jack | designed for 1500 V rms |
| RJ45 jack | Würth 634008137521 | Hanbo RJ45-884-810-3, shielded SMD type | shield soldered to the board |
| Transformer | 2.79 USD | H1102NLT, pin-compatible, 0.31 USD | cost |
| Shield to GND | 1 nF | 1 nF/3 kV, 100 Ω and an ESD diode | EMC and ESD |
| W5500 protection | none | TVS array ULC0524P towards the transformer | ESD |
| Line-side capacitors | 4.7 nF, 0603 | 4.7 nF/1 kV, 1206 | voltage rating |
| Crystal | HC49 | 3225 SMD | picked for easy assembly |
| PoE connector | Micro-Match | 1×8 socket, not fitted | prepared only |

Two footnotes. The PoE connector is exactly that, a connector: the PoE supply behind it doesn't exist yet. And "designed for 1500 V" means the layout distances are there, not that the isolation is proven. The jack's data sheet only promises 1000 V AC or 1500 V DC, and my burrow has no high-voltage test equipment, so I won't be testing it either. Take the 1500 V as a design target, nothing more.

It's also tight down there. The metal can of the ESP32-S3 module, which sits on GND, ends only about 0.3 mm below the extension. That area has no parts on the bottom side, KiCad enforces this with a rule area and a height limit, and an acrylic adhesive pad goes in between as insulation.

![Schematic of the Ethernet extension v0.2.2](/images/blog/2026/12/km271-wifi-v2-order-extension-schematic.png)

## Two Boards Make an Antenna

With two boards stacked on top of each other and a cable plugged in, I wanted to see what the whole pile radiates. So I modelled both boards in **openEMS**: extension 3.4 mm above the main board, 3 ns signal edges, with and without a 1 m shielded cable.

A word of caution before the numbers. Copper, shield and cable are lossless in the model, the enclosure is missing, and edge speed and driver impedance are assumptions. Comparing two variants works well. The absolute distance to the reference line (CISPR 32 class B at 10 m) does not, so please read it as a ruler, not as a test result.

The obvious suspect is Ethernet, but it has an alibi. The culprit is the **SPI clock** between the ESP32-S3 and the W5500. The two boards are only connected at one pin header, so extension, shield and main board resonate like an antenna somewhere between 500 and 740 MHz, and the harmonics of the clock happily feed it.

![Simulated RF current in the extension at 740 MHz, top and bottom side: 1 is the pin header, 2 the GND bridge above the transformer, 3 the shield connection, 4 the SPI clock trace](/images/blog/2026/12/km271-wifi-v2-order-heatmap.png)

### Calming It Down

- **100 Ω in the shield connection** (R24, in series with the capacitor C33) damps the resonance. I tried several values, and 100 Ω was the best.
- **An ESD diode across it** (D12) protects that resistor. It must have a very low capacitance, 0.5 pF at most, or it short-circuits the damping it is supposed to protect.
- **A shield copper area below the jack** brings another 6 dB for the clock.
- **100 Ω instead of 22 Ω in the SPI lines** on the main board (R45 to R48) slows the edges down, which is worth 3 to 4 dB.
- **22 pF at the clock line**, the classic reflex, made it worse. Out it went.

Here is the smallest distance between the clock harmonics and the reference line. More is better:

| SPI series resistor | 8 MHz, no cable | 8 MHz, cable | 26.7 MHz, no cable | 26.7 MHz, cable |
|---|---|---|---|---|
| 22 Ω (main board up to v2.0.7) | 16 dB | 7 dB | 6 dB | −3 dB |
| 100 Ω (main board v2.1.3) | 20 dB | 11 dB | 9 dB | 0 dB |

![Simulated field strength of the SPI clock harmonics with and without cable, for 8 MHz and 26.7 MHz](/images/blog/2026/12/km271-wifi-v2-order-emc-sclk.png)

The cheapest measure isn't a part at all. Dewenni's firmware runs the SPI at 8 MHz, while ESPHome defaults to 26.7 MHz. If you use ESPHome with the extension, **set the clock to 8 MHz**.

### The Christmas Night Shift

Version 0.2.1 was released at 23:39 on December 25 and lasted less than four hours. The simulation showed shield copper crossing right below the Ethernet pairs, so I rerouted that corner by hand. In v0.2.2 the pairs are clear, and the shield got its own area below the jack.

![Routing between transformer and jack: v0.2.1 with shield copper under the pairs, v0.2.2 with the pairs clear and a shield area under the jack](/images/blog/2026/12/km271-wifi-v2-order-routing-comparison.png)

| Signal, with cable | v0.2.1 | v0.2.2 |
|---|---|---|
| Transmit pair | 12.5 dB | 36.7 dB |
| Receive pair | 19.5 dB | 16.1 dB |
| SPI clock, 8 MHz | 13.7 dB | 11.0 dB |

This wasn't a free lunch: the transmit pair gained 24 dB, while the receive pair and the clock each lost about 3 dB. The worst value of the three slipped from 12.5 to 11.0 dB, and it's now the clock again, the one signal firmware can still slow down.

### And When Lightning Looks for a Mole Hole

The same three parts also decide what happens when something nasty lands on the cable shield. Capacitor and resistor share the work: below about 1.6 MHz the capacitor takes most of the voltage, above it the resistor does, and that's where the diode steps in.

| Disturbance onto the shield | across the capacitor C33 | across R24 with D12 |
|---|---|---|
| 1500 V, 50 Hz | 1500 V | 0.05 V |
| Surge 1.2/50 µs, 2.1 kV | 2072 V | 10 V |
| Burst 5/50 ns, 1 kV | 252 V | 18 V |
| ESD, 8 kV contact | 1082 V | 36 V |

So the 3 kV rating of C33 isn't decoration. These values are calculated too.

## WiFi or Ethernet? Pick One

The Logamatic's 5 V rail is a thin straw, as [last month's brown-out analysis](/blog/2026/km271-wifi-v2-finally) showed. So how much does Ethernet add? Calculated from data sheet values, with 5.0 V and 1 Ω source resistance, without USB and PoE:

| Mode | Average | Peak | Regulated up to a source resistance of |
|---|---|---|---|
| WiFi only, power save on | 54 mA | 359 mA | 2.6 Ω |
| WiFi only, power save off | 100 mA | 359 mA | 2.6 Ω |
| Ethernet only, 100 Mbit/s | 157 mA | 197 mA | 5.0 Ω |
| Ethernet only, 10 Mbit/s | 112 mA | 151 mA | 6.6 Ω |
| Both, power save on | 164 mA | 510 mA | 1.8 Ω |
| Both, power save off | 214 mA | 510 mA | 1.8 Ω |

![Calculated average and peak current from the Buderus 5 V rail for WiFi, Ethernet and both together](/images/blog/2026/12/km271-wifi-v2-order-power-wifi-ethernet.png)

Ethernet draws more on average, but it has no transmit peaks, and peaks are what kills a weak supply. Ethernet alone is therefore the gentlest option for a tired Logamatic, and running both is the worst. Dewenni's firmware (I checked v6.2.1) currently keeps WiFi on while Ethernet is connected. My recommendation is to switch it off as long as the cable is up, so that's on the firmware wish list.

## Small Changes on the Main Board

The main board went from v2.0.7 to v2.1.3. Besides the SPI resistors, one change matters: **R9**, at the oil meter input, went from 330 Ω to 680 Ω. With a 5 V signal, the old value put 3.76 V on a pin that tolerates 3.6 V. Now it's 2.98 V. The meter has to switch to 5 V for this to work.

The rest is housekeeping. R6, R28 and R69 to R72 changed so that the board needs fewer different values. All in all, the parts list is five lines shorter. The mini USB socket, last month's second most expensive part, went from a Würth type at 1.17 USD to one from Jing Extension at about 0.09 USD, with the same footprint. One of those changes makes my last post outdated: it gives **2.2 Ω** for the USB series resistors R69/R70. They are **22 Ω** now, and they also moved right next to the ESP32-S3.

While openEMS was warm, I ran the USB lines and the WiFi antenna through it as well. The USB pair has about 126 Ω differential impedance instead of the textbook 90 Ω, which isn't critical at the 12 Mbit/s the S3 supports. The antenna reaches 76 to 86 % radiation efficiency on the board.

My first far field results, by the way, were nonsense. I had entered the reference point in millimetres where the tool wanted metres, and the evaluation box sat too close to the copper. Since then every run has to pass a simple check: in a lossless model, the radiated power must match the accepted power. If it doesn't, don't admire the plot.

## Four Ways to Order Scrap

The simulator was the comfortable part. The assembly data had its own traps, and I collected them so you don't have to:

1. **BOM ranges aren't understood.** `C9-C11` looks tidy, but JLCPCB doesn't expand it. 43 parts would have been missing. Spell out every designator.
2. **Duplicate part numbers get deselected.** If the same LCSC number appears on two BOM lines, merge them.
3. **Check every rotation in the preview.** U3, the USB protection array on the main board, was turned by 180°, with GND and supply swapped. I only caught it in the preview.
4. **Don't trust pin 1 on LEDs.** In the part library, pin 1 is the anode for the red and yellow ones and the cathode for the green one. Compare by function, not by pin number.

![LED polarity check in the JLCPCB preview: the plus is on the 3.3 V side for all LEDs of both boards](/images/blog/2026/12/km271-wifi-v2-order-led-polarity.png)

And a tip for the wallet: standard assembly charges a feeder fee for every BOM line, even for Basic parts. That's why the resistor housekeeping above was worth the effort.

To avoid repeating all this by hand, every release now comes with Gerbers, BOM and placement data for JLCPCB, and the version and date are printed on the board. Main board and extension have separate version numbers, and the field simulation runs in GitHub Actions. Future me, digging through a drawer of nearly identical boards, will be grateful.

## What's Next

Now I wait, which moles are famously bad at. Once the boards arrive, reality gets its turn:

- first power-up
- an EMC measurement, mainly between 250 and 900 MHz, to see how well the model did
- the brown-out test in my own Logamatic 2107 M
- firmware that switches WiFi off while Ethernet is connected

Until those are done, I'm not taking pre-orders or reservations. I'd rather report on a board that works than sell one that simulates nicely.

If you want to dig through the details yourself:

- Releases: [main board v2.1.3](https://github.com/the78mole/km271-wifi/releases/tag/v2.1.3) and [extension v0.2.2](https://github.com/the78mole/km271-wifi/releases/tag/w5500%2Fv0.2.2)
- [Project page](https://the78mole.github.io/km271-wifi/) and [hardware description](https://github.com/the78mole/km271-wifi/blob/main/DOC/Hardware%20Description.md)
- Analyses, in German (Google Translate is your friend): [EMC of both boards](https://github.com/the78mole/km271-wifi/blob/main/EXTENSIONS/ETH_W5500/DOC/Simulation/README.md), [USB and antenna](https://github.com/the78mole/km271-wifi/blob/main/DOC/EMV-USB/README.md), [power](https://github.com/the78mole/km271-wifi/blob/main/DOC/Power-Analysis/README.md)

The next post should have photos instead of renders. And, if all goes well, no smoke in them.
