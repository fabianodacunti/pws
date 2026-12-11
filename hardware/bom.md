# Bill of materials

Summary bill of materials for the complete station: items, quantities and substitutes. Suppliers and prices are deliberately left out, since they change over time and from country to country. Only off-the-shelf modules are used (CON-03).

## How to read this list

- Items are grouped by where they are installed, as in the [block diagram](block-diagram.svg).
- **ID:** item identifier (`B-xx`), used to refer to the item in the documentation and in the firmware.
- **Priority:** same as in the [requirements](../docs/requirements.md). E = Essential; D = Desirable (UV, particulate matter and lightning). Mounting items take the priority of what they hold.
- **PoC:** "yes" when the item is also used in the proof of concept (`poc/`).
- **Pkg:** the package the item belongs to (see below).
- **To be confirmed:** technical data not yet checked against the datasheet.

## Packages

The list is complete, but nobody has to buy all of it. Each item belongs to the smallest package that needs it, and every package includes the ones before it, except package 4, which is independent.

| Pkg | Name | What it gives you | Items |
|---|---|---|---|
| 1 | Proof of concept | Sensors read on the bench and shown in a terminal. The detailed list is the [PoC bill of materials](bom-poc.md) | `PoC = yes` |
| 2 | Basic station | The complete station with all Essential (E) items | Essential items not in package 1 |
| 3 | Optional modules | Particulate matter, lightning detection and surge protection | Desirable (D) items not in package 1 |
| 4 | Validation | Reference instruments to check the measurements on your own (comparison with official stations does not need them) | B-51 to B-56 |

The UV module (B-43) is in package 1 because the proof of concept uses it, but it is optional there too.

## Electronics enclosure (IP65)

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-01 | Microcontroller board | 1 | ESP32-S3-DevKitC-1 N16R8 (16 MB flash, 8 MB PSRAM) | Another ESP32-S3 board with at least 8 MB of flash (e.g. N8R8) | E | yes | 1 | CON-01. The board's own RGB LED is not used: the status LED is B-20. |
| B-02 | Real-time clock module | 1 | DS3231 | DS3231M | E | no | 2 | Common modules (ZS-042) include a charging circuit for a rechargeable cell; with a CR2032, remove the charging diode or resistor (to be confirmed). |
| B-03 | RTC backup battery | 1 | CR2032 | LIR2032 (if the charging circuit is kept) | E | no | 2 | Keeps the time during power outages (NFR-REL-02). |
| B-04 | Pressure module (barometer) | 1 | BMP390 | BMP280, BME280 | E | yes | 1 | Inside the enclosure, which needs a vent (B-12) so the inside pressure follows the outside. BMP280 and BME280 are not supported by the proof of concept code (see the [PoC bill of materials](bom-poc.md)). |
| B-05 | Lightning detector module | 1 | AS3935 | — | D | no | 3 | Interface: I2C or SPI, to be decided. Keep it away from noise sources (power supply, Wi-Fi antenna); recommended distance to be confirmed. |
| B-06 | microSD card module | 1 | 3.3 V SPI module | Module with regulator and level shifter, if powered from 5 V | E | no | 2 | Prefer a module without a 5 V level shifter, wired directly to 3.3 V. |
| B-07 | microSD card | 1 | 8 to 32 GB, high endurance | Any brand-name class 10 card | E | no | 2 | Estimate: ~1 kB per record (CSV + JSON Lines) × ~105,000 records per year (5 min interval) ≈ 100 MB/year; ~500 MB/year at the 1 min interval (NFR-RES-02). Actual record size to be confirmed. FAT32 limits the card to 32 GB. |
| B-08 | External button | 1 | Momentary push button for panel mounting, normally open, IP67 (sealed with an O-ring) | — | E | no | 2 | FR-CFG-09 (held for more than 5 s: factory reset) and FR-CFG-11 and FR-CFG-12 (short press: configuration access point and immediate publication, selected by the press pattern). Wired between a GPIO and ground, using the chip's internal pull-up; do not use GPIO0, a strapping pin. Debounce in firmware; basic ESD protection to be defined (NFR-ENV-05). Mounted through a sealed hole in the enclosure wall (NFR-ENV-06). The BOOT and RST buttons of the board stay for flashing. |
| B-09 | Power supply | 1 | Encapsulated AC-DC module, 127/220 V to 5 V, at least 2 A (10 W), inside the enclosure | DIN-rail or enclosed 5 V supply | E | no | 2 | NFR-PWR-01. Peak consumption estimated below 1 A at 5 V (Wi-Fi + particulate matter sensor), to be confirmed. Prefer a safety-certified module. The supply warms the enclosure and generates noise: keep it away from the AS3935. |
| B-10 | Mains input protection | 1 set | Fuse holder with fuse, and terminal blocks for the 127/220 V input | — | E | no | 2 | Fuse rating according to the power supply (to be confirmed). All mains wiring is insulated and protected against touch inside the enclosure. |
| B-11 | IP65 enclosure | 1 | Plastic enclosure with lid, size to be defined with the mechanical design | IP65 electrical junction box | E | no | 2 | NFR-ENV-02. Opening on the top for the light and UV sensor window (B-41), and sealed holes for the button (B-08) and the status LED (B-20). |
| B-12 | Membrane vent | 1 | Vent plug with PTFE membrane, M12 thread | — | E | no | 2 | Equalizes pressure and reduces condensation while keeping the enclosure sealed (vent IP rating to be confirmed). |
| B-13 | Cable glands | 5 | PG7 or PG9, according to cable diameter | — | E | no | 2 | NFR-ENV-04. One per cable: power, wind (anemometer + wind vane), rain, radiation shield, particulate matter. |
| B-14 | RJ11 board connectors | 2 | RJ11 to terminal block adapter | Cut the plug and use terminal blocks | E | no | 2 | Commercial wind and rain sensors usually come with RJ11 plugs (to be confirmed for the chosen set). |
| B-15 | Wind and rain interface parts | 1 set | 10 kΩ resistors and 100 nF capacitors | — | E | no | 2 | Wind vane voltage divider, and pull-up + filter for the anemometer and rain gauge contacts (values to be confirmed against the sensor datasheet). |
| B-16 | Mounting plate | 1 | Perfboard or mounting plate, standoffs and screws | — | E | no | 2 | No custom printed circuit board (CON-03). |
| B-17 | Short I2C cables | 6 | Qwiic / STEMMA QT cables | Wires with Dupont connectors or terminal blocks | E | yes | 1 | Connect the I2C modules inside the enclosure. |
| B-18 | Silica gel packs | 2 | Desiccant packs | — | E | no | 2 | Reduce humidity inside the enclosure; replace during maintenance. |
| B-19 | Mains power cable | 1 | Outdoor-rated cable with plug, length to be defined with the installation | — | E | no | 2 | Enters through the power cable gland (B-13). A circuit with a breaker and a residual-current device is recommended (applicable standard to be confirmed). |
| B-20 | Status LED | 1 | 5 mm common-cathode RGB LED in a sealed panel holder, with three series resistors (values to be calculated) | Addressable RGB LED (one GPIO, needs a driver component and attention to the data voltage level) | E | no | 2 | FR-DIA-05 to FR-DIA-07: green heartbeat, blue with the access point open, yellow (red + green) for network problems, red for station problems. Driven by three GPIOs with PWM (LEDC). Mounted through a sealed hole in the enclosure wall (NFR-ENV-06), facing down or shielded from the sun. |

## Radiation shield

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-21 | Temperature and humidity module | 1 | SHT45 | SHT41, SHT40 | E | yes | 1 | A version with a factory-fitted PTFE filter protects against dust and water (availability as a module to be confirmed). |
| B-22 | Radiation shield | 1 | Off-the-shelf (stacked plates) | Homemade (plant pot saucers) or printed by a service (CON-07) | E | no | 2 | Defined with the mechanical design. |
| B-23 | Shield-to-enclosure cable | 1 | Shielded 4-wire cable, length to be defined | Network cable (twisted pair) | E | no | 2 | I2C is not meant for long cables (see B-24). |
| B-24 | I2C bus extender | 2 | Pair of extender modules (e.g. differential) | — | E | no | 2 | Only if the distance between the shield and the enclosure is long (to be decided with the mechanical design). One module at each end. |

## Mast

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-31 | Wind and rain sensors (anemometer, wind vane and rain gauge) | 1 set | Commercial set such as the SparkFun Weather Meter Kit | Misol equivalent | E | no | 2 | Anemometer and rain gauge are contact closures (pulses); the wind vane is a resistor network read by the ADC. Conversion factors and the wind vane table are configurable. |
| B-32 | Mast and brackets | 1 set | Tube, clamps and brackets, to be defined with the mechanical design | — | E | no | 2 | Height and position depend on the installation site. |
| B-33 | Surge protection | 1 set | To be defined | — | D | no | 3 | NFR-ENV-05: mast grounding and input protection (applicable recommendations to be confirmed). |

## Ventilated housing for the particulate matter sensor

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-36 | Particulate matter sensor | 1 | SPS30 or PMS5003 (to be decided) | The other one | D | no | 3 | Both are powered from 5 V (logic levels to be confirmed). SPS30: I2C or UART; PMS5003: UART. |
| B-37 | Ventilated housing | 1 | Box with rain-protected openings, to be defined with the mechanical design | — | D | no | 3 | Air must flow through; water must not get in. |
| B-38 | Particulate sensor cable | 1 | Short 4-wire cable | — | D | no | 3 | Same length concern as B-23 if I2C is used. |

## Enclosure top, under the window

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-41 | Light and UV sensor window | 1 | UV-transmitting material, to be defined | — | E | no | 2 | Common acrylic blocks much of the UV (to be confirmed); candidates: PTFE (diffuser) or quartz glass. |
| B-42 | Light module (lux meter) | 1 | VEML7700 | BH1750 (saturates in direct sunlight) | E | yes | 1 | Maximum lux at the lowest gain to be confirmed. |
| B-43 | UV module | 1 | LTR390 | — | D | yes | 1 | Optional in the proof of concept too. Substitutes still in production to be confirmed. |

## Validation instruments (optional)

Not part of the station. They let you check the measurements yourself; the comparison with official stations (INMET, CEPAGRI, SBKP METAR) does not need them.

| ID | Item | Qty | Choice | Substitutes | Prio. | PoC | Pkg | Notes |
|---|---|---|---|---|---|---|---|---|
| B-51 | Reference thermometer | 1 | Calibrated, if possible | — | D | no | 4 | Compare with the temperature module (B-21). |
| B-52 | Reference hygrometer | 1 | — | — | D | no | 4 | Compare with the humidity reading (B-21). |
| B-53 | Portable lux meter | 1 | — | — | D | no | 4 | Compare with the light module (B-42). |
| B-54 | Graduated cylinder or syringe | 1 | — | — | D | no | 4 | Pour a known volume into the rain gauge and check the conversion to millimetres. |
| B-55 | Portable anemometer | 1 | — | — | D | no | 4 | Optional. Compare with the wind speed. |
| B-56 | Compass and spirit level | 1 set | — | A phone app, with the care noted below | D | no | 4 | Align the wind vane to north (FR-CFG-07) and level the rain gauge and the mast. A phone compass points to magnetic north, so the local declination must be applied (reference to true north to be confirmed in WMO Guide No. 8). |

## Not in this list

- Tools (soldering iron, multimeter, pliers) and bench items such as the USB programming cable.
- Parts for a future battery and solar powered version, which is out of scope.
