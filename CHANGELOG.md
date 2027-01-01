# Change log

These corrections were made by Handmade Electronics. This is not an official Digi-Key release.
Changes are listed with the most serious first:

| Level | Meaning |
|---|---|
| 🔴 **Could ruin a board** | Wrong connections, or the part cannot be fitted |
| 🟠 **May not fit or solder well** | Tight holes, pads or holes out of position, solder paste in the wrong place |
| 🟡 **Minor** | Small corrections; boards made with the old version will most likely work |

**Already used one of these parts?** Finished KiCad designs keep their own copy of the old footprint and symbol.
Compare your board with the entry below. To bring in the correction, use
*Tools → Update Symbols from Library* in the schematic editor, then
*Update PCB from Schematic* and *Tools → Update Footprints from Library* in the board editor.

---

## v2.0.0-HE.1

Compared with Digi-Key's library as it was when this fork was made.

Each part has its own row, in part number order. "Checked against" names the document used. Parts without the maker's own pad drawing are listed under "Pins checked; pads match KiCad's footprint" and "Not checked". If a part number is a link, the pad layout changed. The link opens a picture: red is Digi-Key's original, green is the layout now, and dashed lines are holes.

### 🔴 Could ruin a board

#### Footprints with wrong pin numbers

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| 0015912120 | PinHeader_2x6_P2.54mm_Vertical_SMD | Pin numbers did not match the symbol | Odd and even pins in opposite rows | Molex drawing and the symbol |
| 0548190519 | USB_Mini_B_Female_548190519 (`src` copy only) | Pins numbered in reverse, swapping 5 V and ground. The main copy was corrected in 2020 by Dillon Amburgey | Same as the main copy | Molex SD-54819-026 |
| 0878321420 | PinHeader_2x7_P2mm_SMD | Pin numbers mirrored | Corrected; pin 1 and notch marked | Molex SD-87832-0001 |
| [2N2219A](pad-changes/TO-39-3.png) | TO-39-3 | Mirrored: emitter and collector swapped | Corrected | Central Semiconductor 2N2219A datasheet, R1 (2013) |
| [2N2905A](pad-changes/TO-39-3.png) | TO-39-3 | Mirrored: emitter and collector swapped | Corrected | Central Semiconductor 2N2905A datasheet, R2 (2015) |
| [2N3866](pad-changes/TO-39-3.png) | TO-39-3 | Mirrored: emitter and collector swapped | Corrected | Central Semiconductor 2N3866 datasheet, R2 (2010) |
| [2N5109](pad-changes/TO-39-3.png) | TO-39-3 | Mirrored: emitter and collector swapped | Corrected | Central Semiconductor 2N5109 datasheet, R5 (2016) |
| 302-S101 | PinHeader_2x5_P2.54mm_Drill1.2mm | Pin numbers mirrored | Corrected; pin 1 and key notch marked | On Shore drawing |
| 5-1814400-1 | RF_SMA_RightAngle_5-1814400-1 | Signal and ground swapped compared with the symbol | Signal on the centre pin | The symbol (signal is the centre pin); which drawing was used is not recorded |
| CMA-4544PF-W | Mic_CMA-4544PF-W | Pins 1 and 2 swapped | Swapped back; holes 0.8 mm | CUI drawing |
| DRV8871DDA | PowerSOIC-8_W3.9mm | Two holes in the ground pad were numbered 1 and 5; pin 5 is the motor supply, so supply was shorted to ground | Both are pin 9 (ground pad) | TI DRV8871 datasheet, SLVSCY9B |
| INA219AIDCNR | SOT-23-8 | Pins numbered in reverse direction | Counter-clockwise from above | TI INA219 datasheet, SBOS448G |
| LT3092ETS8 | SOT-23-8 | Pins numbered in reverse direction | Counter-clockwise from above | Linear Technology / Analog Devices LT3092 datasheet, Rev D |
| LTC4365CTS8 | SOT-23-8 | Pins numbered in reverse direction | Counter-clockwise from above | Linear Technology / Analog Devices LTC4365 datasheet, Rev B |
| MAX6369KA+T | SOT-23-8 | Pins numbered in reverse direction | Counter-clockwise from above | Maxim MAX6369–MAX6374 datasheet, 19-1676 Rev 9 |
| RN2483A-I/RM103 | LORA_Module_RM103 | Whole footprint mirrored | Pin 1 side corrected | Microchip RN2483 datasheet |
| S2B-PH-SM4-TB(LF)(SN) | PinHeader_2x1mm_P2mm_SMD_RA | Pins 1 and 2 swapped, reversing the polarity | Swapped back | JST PH drawing |
| TPA2005D1DGNRQ1 | MSOP-8-1EP_W3mm | Pins numbered in reverse direction | Counter-clockwise from above | TI TPA2005D1-Q1 datasheet, SLOS474E |
| VL6180XV0NR/1 | LGA-12_4.8x2.8_VL6180 | Pins 7 to 12 numbered in reverse | Pin 12 opposite 1, pin 7 opposite 6 | ST VL6180X datasheet, DocID026171 Rev 7 |
| [XLH536025.000000I](pad-changes/Oscillator_XLH536025.000000I.png) | Oscillator_XLH536025.000000I | Pins 3 (output) and 4 (power) swapped; four pads | Correct order; six pads, numbered 1 to 6 as on the current part. The symbol matches | Renesas XL datasheet, March 2, 2022 |

#### Symbols with wrong pin numbers

B = base, C = collector, E = emitter. For the 2N5060: K = cathode, G = gate, A = anode. For the BSS84: G = gate, S = source, D = drain.

| Part | What was wrong | Now (pins 1, 2, 3) | Checked against |
|---|---|---|---|
| 2N3904 (Central Semiconductor) | Base and collector swapped | E, B, C | Central Semiconductor small-signal transistor list, TO-92 |
| 2N5060 | Gate and anode swapped | K, G, A | Central 2N5060 datasheet, R5 |
| BC549CTA | Emitter and collector swapped | C, B, E | onsemi BC550/D Rev 6 |
| BC807-40,215 | Emitter and collector swapped | B, E, C | Nexperia BC807 series datasheet, Rev 7 (2018) |
| BC847C,215 | Base and emitter swapped | B, E, C | Nexperia BC847x series datasheet, Rev 13 |
| BSS84 | Drain and source swapped | G, S, D | onsemi BSS84/D Rev 5 |
| LG R971-KN-1 | Anode and cathode swapped, and no cathode mark on the board. Footprint changed from 0805 to the new LED_0805; pads are the same. Update symbol and footprint together | K, A | OSRAM LG R971 datasheet, version 1.3, pages 9 and 10 |
| LM34DZ/NOPB | Power and ground swapped | Power, output, ground | TI LM34 datasheet, SNIS161D |
| LM35DZ/NOPB | Power and ground swapped | Power, output, ground | TI LM35 datasheet, SNIS159H |
| LTR-4206E | Collector and emitter swapped | E, C (flat side) | Lite-On LTR-4206E datasheet, BNS-OD-C131 |
| MCP6002-I/P | Power and ground swapped on both amplifiers (pins 4 and 8) | Pin 4 ground (VSS), pin 8 power (VDD); pins 1 to 3 unchanged | Microchip MCP6001/1R/1U/2/4 datasheet, DS20001733L |
| MCP9700T-E/TT | Power and ground swapped | Power, output, ground | Microchip MCP9700 datasheet, DS20001942G |
| MJ15003G | Emitter and collector (the metal case) swapped | B, E, C (case) | onsemi MJ15003/D Rev 17 |
| MMBT2907A | Emitter and collector swapped | B, E, C | onsemi MMBT2907ALT1/D Rev 17 (the current version of this obsolete part) |
| MMBT2907A-7-F | Emitter and collector swapped | B, E, C | Diodes Inc. MMBT2907A datasheet, DS30040 Rev 21 |
| MMBT2907A-TP | Emitter and collector swapped | B, E, C | MCC MMBT2907A datasheet, Rev 3 |
| MMBT2907ALT1G | Emitter and collector swapped | B, E, C | onsemi MMBT2907ALT1/D Rev 17 |
| MMBT3906 | Emitter and collector swapped | B, E, C | onsemi PZT3906/D Rev 2 |
| MMBT3906-7-F | Emitter and collector swapped | B, E, C | Diodes Inc. MMBT3906 datasheet, DS30059 Rev 23 |
| MMBT3906-TP | Emitter and collector swapped | B, E, C | MCC MMBT3906 datasheet, Rev 4-1 |
| MMBT4403 | Emitter and collector swapped | B, E, C | onsemi MMBT4403LT1/D Rev 15 (the current version of this obsolete part) |
| PMBT3906,215 | Emitter and collector swapped | B, E, C | NXP (now Nexperia) PMBT3906 datasheet, Rev 05 (2007) |
| TIP142 | Pins were E, B, C | B, C, E | ST Doc ID 4132 Rev 8 |

#### Symbols with misleading pin names

The pin numbers were right, but the name could lead to a wrong connection.

| Part | Pin | What was wrong | Now | Checked against |
|---|---|---|---|---|
| CD4011BE | 7 | Named VCC (power) | VSS (ground) | TI CD4011B datasheet, SCHS021D |
| CD4093BE | 7 | Named VCC (power) | VSS (ground) | TI CD4093B datasheet, SCHS115D |
| STMPS2141STR | 4 | Enable shown as on when high | On when low | ST DocID013793 Rev 7 |
| TPS2051BDBVR | 4 | Enable shown as on when low | On when high | TI TPS2051B datasheet, SLVS514Q |

#### Parts linked to the wrong footprint

| Part | Was linked to | Now linked to | Checked against |
|---|---|---|---|
| 2N3906BU | TO-3P-5 | TO-92-3 | onsemi 2N3906/D Rev 4 |
| [2N7000TA](pad-changes/TO-92-3-135AR.png) | TO-92-3 (pins 1.27 mm apart) | TO-92-3-135AR (new; pins 2.6 mm apart) | onsemi 2N7000TA/D Rev 1, case 135AR: 2.4 to 2.8 mm apart. The sheet does not say which case the TA uses; onsemi's 2N5551 sheet gives 135AR for its TA parts |
| [82103C](pad-changes/82103C.png) | 1206 (for parts 1.6 mm wide) | 1210; the part is 2.5 mm wide | Murata 8200 series datasheet, KMP_8200C_C01 |
| ADXL335BCPZ-RL7 | LFQFN-16-1EP_3x3mm | LFQFN-16-1EP_4x4mm | Analog Devices datasheet |
| BC549CTA | SOT-23-3 | TO-92-3_Formed_Leads | onsemi BC550/D Rev 6 |
| [DF04M](pad-changes/DIP-4_W7.62mm_P5.08mm.png) | DIP-4_W7.62mm (pins 2.54 mm apart) | DIP-4_W7.62mm_P5.08mm (new) | onsemi DF04M datasheet: pins 5.00 to 5.20 mm apart |
| FT230XS-R | SOIC-16_W3.90mm (1.27 mm spacing) | SSOP-16_W3.90mm (0.635 mm) | FTDI FT230X datasheet |
| MJE15032G | SOT-23-3 | TO-220-3 | onsemi MJE15032/D Rev 7 |
| MMBT3906-7-F | TO-3P-5 | SOT-23-3 | Diodes Inc. MMBT3906 datasheet, DS30059 Rev 23 |
| SN74LVC1G07DCKR | SOT-753 | SC-70-5 | TI SN74LVC1G07 datasheet, SCES296AG |
| TIP102 | TO-92-3 | TO-220-3 | ST TIP102/TIP107 datasheet |

#### Part could not be fitted

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [10103594-0001LF](pad-changes/USB_Micro_B_Female_10103594-0001LF.png) | USB_Micro_B_Female_10103594-0001LF | Holes for the two front legs were 5.80 mm apart, so the connector did not fit | Holes moved to 4.85 mm apart, with their pads; board-edge line added; body outline moved 0.9 mm forward | Amphenol drawing 10103594 rev A |
| [1508-0-57-15-00-00-03-0](pad-changes/Test-Point-Pin_SMD_D2.79mm.png) | Test-Point-Pin_SMD_D2.79mm | Surface-mount part, but the footprint had a 2.79 mm hole where it is soldered | 2.79 mm pad, no hole | Mill-Max catalog, page 224.2 |
| [1N4148WS-7-F](pad-changes/SOD-323.png) | SOD-323 | Gap between pads (2.70 mm) as long as the whole part | Pads moved in under the leads | Diodes Inc. 1N4148WS datasheet, DS30097 Rev 30 |
| [1N4148WX-TP](pad-changes/SOD-323.png) | SOD-323 | Gap between pads (2.70 mm) as long as the whole part | Pads moved in under the leads | MCC 1N4148WX datasheet, Rev A |
| [5011](pad-changes/Test_Point_D1.6mm.png) | Test_Point_D1.6mm (new) | Hole was 1.02 mm; the larger 5011 needs 1.6 mm. It shared a footprint with the smaller 5000, 5001 and 5002, which stay as they were | 1.6 mm hole, 2.6 mm pad, 3.2 mm outline | Keystone through-hole test points sheet |
| [AS32 2R025](pad-changes/ICL_THT_P17.1mm.png) | ICL_THT_P17.1mm | Both leads drawn in line, round 1.0 mm holes | Leads offset 4.8 mm; 3.2 × 1.4 mm slots | Vishay 24511 |
| [ATTINY85-20SU](pad-changes/SOIC-8_W5.3mm.png) | SOIC-8_W5.3mm | Pad rows 4.93 mm apart, too close for the wide body | 7.30 mm | Microchip (Atmel) ATtiny25/45/85 datasheet |
| [CD74HC4067SM96](pad-changes/SSOP-24_W5.30mm.png) | SSOP-24_W5.30mm | Pin spacing 1.27 mm | 0.65 mm | TI CD74HC4067 datasheet, SCHS209D |
| [L6203](pad-changes/Multiwatt-11.png) | Multiwatt-11 | Every second pin 0.43 mm out of place; holes 0.95 mm | Corrected; holes 1.3 mm | ST L6203 datasheet |
| [LM1875T/NOPB](pad-changes/TO-220-5.png) | TO-220-5 | Pin rows 6.03 mm apart; holes 1.14 mm | 4.0 mm; holes 1.3 mm | TI LM1875 datasheet; row arrangement not fully confirmed |
| [LTST-C230KFKT](pad-changes/LED_1206_ReverseMount_Hole2.0x2.6mm.png) | LED_1206_ReverseMount_Hole2.0x2.6mm (new) | This LED shines down through the board, but the footprint had no hole for its lens | 2.0 × 2.6 mm hole | Lite-On drawing; pads set 0.25 mm back from the hole |
| [MAX4466EXK+T](pad-changes/SOT-353.png) | SOT-353 | Pin spacing 0.95 mm | 0.65 mm | Maxim MAX4465–MAX4469 datasheet, 19-1950 Rev 1 |
| [MCP73871-2CCI/ML](pad-changes/QFN-20-1EP_4x4mm.png) | QFN-20-1EP_4x4mm | Pads did not match the chip | Rebuilt | Microchip C04-2126 |
| [NC7SZ125P5X](pad-changes/SOT-353.png) | SOT-353 | Pin spacing 0.95 mm | 0.65 mm | onsemi NC7SZ125/D Rev 7 |
| [NRF51822-CFAC-R](pad-changes/UFBGA_WLCSP-62.png) (obsolete) | UFBGA_WLCSP-62 | All 62 pads were 0.36 mm too far right of the chip outline, almost one full column. A chip placed by its outline or centre would land on the wrong pads | Pads moved 0.36 mm left; outline unchanged | Nordic nRF51822 Product Specification v3.1, page 69 |
| [P120PK-Y25BR10K](pad-changes/Potentiometer_P120PK-Y25BR10K.png) | Potentiometer_P120PK-Y25BR10K | Mounting slots 8.3 mm from the pins | 10 mm | TT Electronics drawing |
| [SL32 2R025](pad-changes/ICL_THT_P7.8mm.png) | ICL_THT_P7.8mm | Both leads drawn in line, 1.2 mm holes | Leads offset 3.9 mm; 1.3 mm holes | Vishay 24508; 7.8 mm assumed to be the diagonal |
| [SN74LVC1G125DCKR](pad-changes/SOT-353.png) | SOT-353 | Pin spacing 0.95 mm | 0.65 mm | TI SN74LVC1G125 datasheet, SCES223U |
| [UJ2-MBH-1-SMT-TR](pad-changes/USB_Mini_B_Female_UJ2-MBH-1-SMT-TR.png) | USB_Mini_B_Female_UJ2-MBH-1-SMT-TR | The two holes for the locating pegs were 0.6 mm too far forward, so the connector could not sit on its pads | Peg holes and body outline moved 0.6 mm back | Same Sky UJ2-MBH-SMT datasheet, 09/12/2024 |

### 🟠 May not fit or solder well

#### Holes too small

Pin positions did not change.

| Part | Footprint | Old hole | New hole | Checked against |
|---|---|---|---|---|
| 28086 | LED_Breakout_Parallax_WS2812B | 0.84 mm | 1.0 mm | Pin order checked by eye; no maker drawing seen for the hole size |
| [2N3819](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central 2N3819 datasheet, R1 |
| [2N3904](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central TO-92 selection guide, 14-May 2015; pin order checked, lead size not given |
| [2N3904BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Fairchild (now onsemi) 2N3904 datasheet, Rev 1.1.0 |
| [2N3906](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central TO-92 selection guide, 14-May 2015; pin order checked, lead size not given |
| [2N3906BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi 2N3906/D Rev 4 (does not name the BU version) |
| [2N4401BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi MMBT4401/D Rev 2 |
| [2N4403BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi 2N4403/D Rev 3 |
| [2N5060](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central 2N5060 datasheet, R5 |
| [2N5087](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central 2N5086/2N5087 datasheet; pin order checked, lead size not given |
| [2N5088BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Fairchild (now onsemi) 2N5088 datasheet, Rev A; pin order checked, lead size not given |
| [2N5401](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central Semiconductor 2N5401 datasheet, R1 (2014) |
| [2N5457](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central 2N5457 datasheet, R1 |
| [2N7000](pad-changes/TO-92-3-135AN.png) | TO-92-3-135AN (new; was TO-92-3) | 0.55 mm | 0.75 mm | onsemi NDS7002A/D Rev 11, case 135AN |
| [2SA1492](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Sanken 2SA1492 datasheet |
| 2SA1837(F,M) | TO-220-3 | 1.0 mm | 1.4 mm | Toshiba 2SA1837 datasheet, 2006-11-09 |
| [2SA1943-O(Q)](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Toshiba 2SA1943 datasheet, 2000-10-27 |
| [2SB1560](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Sanken 2SB1560 datasheet |
| [2SC3856](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Sanken 2SC3856 datasheet |
| [2SC5200-O(Q)](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Toshiba 2SC5200 datasheet (Japanese), 2010-11-02 |
| [2SD2390](pad-changes/TO-3P-5.png) | TO-3P-5 | 1.4 mm | 1.7 mm | Sanken 2SD2390 datasheet |
| A 06-LC-TT | SOCKET_DIP-6_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 08-LC-TT | SOCKET_DIP-8_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 14-LC-TT | Socket_DIP-14_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 16-LC-TT | Socket_DIP-16_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 18-LC-TT | Socket_DIP-18_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 20-LC-TT | Socket_DIP-20_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 24-LC-TT | Socket_DIP-24_15.24mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 24-LC/7-T | Socket_DIP-24_7.62mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 28-LC-TT | Socket_DIP-28_15.24mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 32-LC-TT | Socket_DIP-32_15.24mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| A 40-LC-TT | Socket_DIP-40_15.24mm_Conn | 0.762 mm | 1.0 mm | Assmann drawing ASS 0810 CO, rev 04 |
| B2P-VH(LF)(SN) | PinHeader_1x2_P3.96mm_Drill1.7mm | 1.6 mm | 1.7 mm; outline moved 0.55 mm | JST VH drawing (1.65 to 1.75 mm) |
| [BS170](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi MMBF170/D Rev 9 |
| BTA16-600BRG | TO-220-3 | 1.0 mm | 1.4 mm | ST DS2114 Rev 11 |
| BTA16-600BWRG | TO-220-3 | 1.0 mm | 1.4 mm | ST DS2114 Rev 11 |
| BTA41-600BRG | TOP-3_Vertical_Insulated | 1.4 mm | 1.6 mm | ST BTA41 datasheet |
| [COM-12999](pad-changes/LED_RGB_WP154A4SUREQBFZGC.png) | LED_RGB_WP154A4SUREQBFZGC | 0.75 mm | 0.9 mm, taller pads | APA-106 datasheet from SparkFun; pin order checked, lead size not given |
| D45H11 | TO-220-3 | 1.0 mm | 1.4 mm | ST Doc ID 4213 Rev 5 |
| [DFP10112](pad-changes/TCO_5.5mm_Radial.png) | TCO_5.5mm_Radial | 0.85 mm | 1.0 mm | DFP10112 specification drawing from the maker |
| [DS18B20+](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Dallas DS18B20 preliminary datasheet, 050400; pin order checked, lead size not given |
| [DS18B20+PAR](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Maxim DS18B20-PAR datasheet, 101207; pin order checked, lead size not given |
| [DS18S20+](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Maxim 19-5474 Rev 8/10; pin order checked, lead size not given |
| ED281DT | Socket_DIP-28_7.62mm_Conn | 0.762 mm | 1.0 mm | On Shore EDXXXDT drawing, Rev D |
| FQP27P06 | TO-220-3 | 1.0 mm | 1.4 mm | onsemi FQP27P06/D Rev 4 |
| FQP30N06L | TO-220-3 | 1.0 mm | 1.4 mm | Fairchild (now onsemi) FQP30N06L datasheet, Rev C1 |
| IRF510PBF | TO-220-3 | 1.0 mm | 1.4 mm | Vishay 91015, S21-0819 Rev D; pin order checked, lead size not given |
| IRF540NPBF | TO-220-3 | 1.0 mm | 1.4 mm | Infineon IRF540NPbF datasheet, Rev 2.1 |
| IRF9540NPBF | TO-220-3 | 1.0 mm | 1.4 mm | Infineon IRF9540NPbF datasheet, Rev 2.1 |
| IRLB3034PBF | TO-220-3 | 1.0 mm | 1.4 mm | International Rectifier (now Infineon) IRLB3034PbF datasheet, 01/14/09 |
| IRLB8721PBF | TO-220-3 | 1.0 mm | 1.4 mm | International Rectifier (now Infineon) IRLB8721PbF datasheet |
| [J113](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi MMBFJ113/D Rev 5 |
| KSA1220AYS | TO-225AA | 1.0 mm | 1.2 mm | onsemi (Fairchild) KSA1220A datasheet |
| [KSP2222ABU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi KS910/D Rev 2 |
| L298N | Multiwatt-15 | 0.95 mm | 1.15 mm | ST L298 datasheet, DS0218 Rev 5 |
| L7805CV | TO-220-3 | 1.0 mm | 1.4 mm | ST L7800 series datasheet, Rev 12 |
| LD1117V33 | TO-220-3 | 1.0 mm | 1.4 mm | ST DocID2572 Rev 37 |
| LM317T (onsemi) | TO-220-3 | 1.0 mm | 1.4 mm | Fairchild (now onsemi) KA317/LM317 datasheet, Rev 1.2.2 |
| LM317T (ST) | TO-220-3 | 1.0 mm | 1.4 mm | ST DS0433 Rev 22 |
| LM317TG | TO-220-3 | 1.0 mm | 1.4 mm | onsemi LM317/D Rev 18 |
| [LM334Z/NOPB](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | TI LM334 datasheet, SNVS746E |
| LM337T | TO-220-3 | 1.0 mm | 1.4 mm | TI SNVS778F; pin order checked, lead size given only for the bent-lead version |
| [LM34DZ/NOPB](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | TI SNIS161D |
| LM35DT/NOPB | TO-220-3 | 1.0 mm | 1.4 mm | TI LM35 datasheet, SNIS159H, NEB0003F layout |
| [LM35DZ/NOPB](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | TI LM35 datasheet, SNIS159H |
| LM7805CT | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MC7800/D Rev 27 |
| LM7812CT | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MC7800/D Rev 27 |
| [LM78L05ACZ/NOPB](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | TI SNVS754O |
| [M20-9990246](pad-changes/PinHeader_1x2_P2.54mm.png) | PinHeader_1x2_P2.54mm | 0.762 mm | 1.0 mm | Datasheet copy not kept |
| [MAX31820MCR+](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Maxim 19-6731 Rev 0; pin order checked, lead size not given |
| MC7805CT-BP | TO-220-3 | 1.0 mm | 1.4 mm | MCC MC7805CT datasheet, Rev 3-2 |
| MC7805CTG | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MC7800/D Rev 29 |
| [MCP1700-3302E/TO](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Microchip DS20001826F |
| [MCP9700A-E/TO](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Microchip DS20001942G |
| [MCP9701A-E/TO](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Microchip DS20001942G |
| MCR218-4G | TO-220-3 | 1.0 mm | 1.4 mm | Littelfuse MCR218 datasheet, revised 08/30/17 |
| MJE15030G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MJE15028/D Rev 8 |
| MJE15031G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MJE15028/D Rev 8 |
| MJE15032G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MJE15032/D Rev 7 |
| MJE15033G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MJE15032/D Rev 7 |
| MJE2955TTU | TO-220-3 | 1.0 mm | 1.4 mm | onsemi MJE2955T/D Rev 13 |
| MJE3055T | TO-220-3 | 1.0 mm | 1.4 mm | ST MJE2955T/MJE3055T datasheet, September 2003 |
| MLX90614ESF-BAA-000-TU | TO-39-4 | 0.45 mm | 0.7 mm | Melexis MLX90614 datasheet, Rev 021 |
| [MPSA06](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi MPSA05/D Rev 3 |
| [MPSA42](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi MPSA42/D Rev 8 |
| [OH090U](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | TT Electronics OH090U datasheet, Rev E |
| [PN2222A](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Central PN2221-2222A datasheet, R2 |
| [PN2222ABU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Fairchild (now onsemi) PN2222A datasheet, Rev 1.1.0 |
| [PN2907ABU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | onsemi PZT2907A/D Rev 2 |
| [PS1240P02BT](pad-changes/Piezo_Transducer_THT_PS1240P02BT.png) | Piezo_Transducer_THT_PS1240P02BT | 0.85 mm | 1.0 mm | Datasheet copy not kept |
| TDA7293V | Multiwatt-15 | 0.95 mm | 1.15 mm | ST TDA7293 datasheet, Doc ID 6744 Rev 8 |
| TDA7294V | Multiwatt-15 | 0.95 mm | 1.15 mm | ST DS0013 Rev 8 |
| TIP102 | TO-220-3 | 1.0 mm | 1.4 mm | ST TIP102/TIP107 datasheet |
| TIP120 (onsemi) | TO-220-3 | 1.0 mm | 1.4 mm | onsemi TIP122/D Rev 2 |
| TIP120 (ST) | TO-220-3 | 1.0 mm | 1.4 mm | ST DS0854 Rev 5 |
| TIP120G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi TIP120/D Rev 10 |
| TIP122G | TO-220-3 | 1.0 mm | 1.4 mm | onsemi TIP120/D Rev 10 |
| [TIP142](pad-changes/TO-247-3.png) | TO-247-3 | 1.4 mm | 1.7 mm | ST TIP142 datasheet, Doc ID 4132 Rev 8 |
| TIP30C | TO-220-3 | 1.0 mm | 1.4 mm | Fairchild (now onsemi) TIP30 datasheet, Rev A |
| [TIP36C](pad-changes/TO-247-3.png) | TO-247-3 | 1.4 mm | 1.7 mm | ST TIP36C datasheet, Rev 5 |
| TIP41C | TO-220-3 | 1.0 mm | 1.4 mm | onsemi TIP41A/D Rev 7 |
| TIP42C | TO-220-3 | 1.0 mm | 1.4 mm | onsemi TIP42C/D Rev 2 |
| [TMP36GT9Z](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Analog Devices TMP35/36/37 datasheet, Rev F |
| [TSAL6100](pad-changes/LED_IR_TSAL6100.png) | LED_IR_TSAL6100 | 0.7 mm | 1.0 mm | Vishay TSAL6100 datasheet, 81009 Rev 1.8 |
| TSL235R-LF | Light_to_Freq_TSL235R-LF | 0.6 mm | 0.85 mm | TAOS (now ams) TSL235R datasheet, TAOS038E |
| TSOP38238 | IR_Receiver_TSOP38238 | 0.7 mm | 0.9 mm | Vishay TSOP382 datasheet, 82491 Rev 2.1 |
| [US5881LUA-AAA-000-BU](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Melexis US5881 datasheet, Rev 013 |
| [WP154A4SUREQBFZGC](pad-changes/LED_RGB_WP154A4SUREQBFZGC.png) | LED_RGB_WP154A4SUREQBFZGC | 0.75 mm | 0.9 mm, taller pads | Kingbright WP154A4SUREQBFZGC datasheet |
| [ZTX450](pad-changes/TO-92-3.png) | TO-92-3 | 0.55 mm | 0.75 mm | Diodes Inc. ZTX450 datasheet, DS33267 Rev 3 |

#### Pads or holes out of position, or the wrong size

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| (no part linked) | [ESP32-WROOM-32D](pad-changes/ESP32-WROOM-32D.png) | Ground pad now matches the 32D module, 3.7 × 3.7 mm | Espressif datasheet v2.8 |
| 1825910-6 | Switch_Tactile_THT_6x6mm | Holes 1.2 → 1.0 mm, so the legs grip the board | TE drawing C-1825910 |
| 1825910-7 | Switch_Tactile_THT_6x6mm | Holes 1.2 → 1.0 mm, so the legs grip the board | TE drawing C-1825910 |
| [1N4148WS](pad-changes/SOD-323F.png) | SOD-323F | Pads 0.4 × 0.3 → 0.7 × 0.5 mm | onsemi 1N4148WS/D lead sizes; onsemi gives no pad layout |
| [1N4148X-TP](pad-changes/SOD-523.png) | SOD-523 | Pads enlarged and moved in to cover the leads | MCC 1N4148X datasheet, Rev 3 |
| [2040210-1](pad-changes/DisplayPort_2040210-1.png) | DisplayPort_2040210-1 | Two rear shell slots 1.6 × 0.6 → 1.8 × 0.7 mm | TE 3D model C-2040210-1, revision A; TE's board layout not seen |
| [2129320-3](pad-changes/DisplayPort_Mini_2129320-3.png) | DisplayPort_Mini_2129320-3 | Shell slots corrected; required board cutout marked | TE drawing 2129320 |
| [2908-05WB-MG](pad-changes/MicroSD_2908-05WB-MG.png) | MicroSD_2908-05WB-MG | One shield pad moved 0.36 mm | 3M drawing |
| [2N3055G](pad-changes/TO-204AA.png) | TO-204AA | Mounting holes 31.15 → 30.15 mm apart | onsemi 2N3055/D Rev 7, case 1-07 |
| [5-1814832-1](pad-changes/RF_SMA_Vertical_5-1814832-1.png) | RF_SMA_Vertical_5-1814832-1 | Centre hole was off centre by 0.1 and 0.075 mm; now centred | TE drawing C-1814832 rev C |
| [5015](pad-changes/Test_Point_2.67x1.02mm.png) | Test_Point_2.67x1.02mm | Pad enlarged to 3.4 × 1.8 mm; missing courtyard added | Keystone sheet K75p61 (June 2025) |
| [690-005-299-043](pad-changes/USB_Mini_B_Female_690-005-299-043.png) | USB_Mini_B_Female_690-005-299-043 | Pads moved 0.2 mm to line up with the peg holes | EDAC drawing 690-005-299-043, issue 12 |
| [A2235-H (obsolete)](pad-changes/GSM_Module_17.8x16.5mm_A2235-H.png) | GSM_Module_17.8x16.5mm_A2235-H | 3 mm hole under the antenna feed was on the wrong side | Lantronix PMD-00029 Rev B |
| [ATSAMD21G18A-AUT](pad-changes/TQFP-48_7x7mm.png) | TQFP-48_7x7mm | Pads extended past the leads | Microchip SAM D21 datasheet |
| BC9VPC | Battery_Holder_9V_BC9VPC-ND | Screw holes 5.57 → 2.4 mm | MPD BC9VPC drawing, Rev H (2-56 screws) |
| [CC1101RGPR](pad-changes/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | Pads extended past the chip; outline 3×3 → 4×4 mm | TI CC1101 datasheet |
| [CONSMA001-SMD-G](pad-changes/RF_SMA_Receptical_Vertical_CONSMA001-SMD-G.png) | RF_SMA_Receptical_Vertical_CONSMA001-SMD-G | Ground pads enlarged and moved out; centre pad centred | Linx drawing |
| [ESD5Z3.3T1G](pad-changes/SOD-523.png) | SOD-523 | Pads enlarged and moved in to cover the leads | onsemi ESD5Z2.5T1/D Rev 16 |
| [ESP32-WROOM-32](pad-changes/ESP32-WROOM-32.png) | ESP32-WROOM-32 (new) | Ground pad was about 0.9 mm out of place and 5 × 5 mm; now 4.1 × 4.1 mm | Espressif datasheet v3.8 |
| [LG L29K-G2J1-24-Z](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | OSRAM LG L29K datasheet, version 1.6, pages 12 and 13 |
| [LTST-C190KRKT](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | Lite-On datasheet DS-22-99-0151 |
| [LTST-C190KSKT](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | Lite-On datasheet DS-22-99-0189 |
| [LTST-C191KFKT](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | Lite-On datasheet DS22-2000-222 |
| [LTST-C191TBKT](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | Lite-On datasheet DS22-2000-230 |
| [LTST-C193TBKT-5A](pad-changes/LTST-C190_C191.png) | 0603 → LED_0603 | Pads 0.6 × 0.8 → 0.8 × 0.8 mm; cathode mark added. **Symbol pin numbers swapped to match: pin 1 is now the cathode.** Update symbol and footprint together | Lite-On LTST-C193TBKT-5A datasheet, pages 1 and 7 |
| [MJ15003G](pad-changes/TO-204AA.png) | TO-204AA | Mounting holes 31.15 → 30.15 mm apart | onsemi MJ15003/D Rev 17, case 1-07 |
| [MJ15024G](pad-changes/TO-204AA.png) | TO-204AA | Mounting holes 31.15 → 30.15 mm apart | onsemi MJ15022/D Rev 13, case 1-07 |
| [MJ21193G](pad-changes/TO-204AA.png) | TO-204AA | Mounting holes 31.15 → 30.15 mm apart | onsemi MJ21193/D Rev 7, case 1-07 |
| [MR25H256CDC](pad-changes/TDFN-8-1EP.png) | TDFN-8-1EP | Added the missing 4 × 4 mm ground pad, joined to pin 4 (VSS); outer pads shortened to make room | Everspin MR25H256 datasheet, figure 18 |
| [NRF24L01P-R7](pad-changes/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | Pads extended past the chip; outline 3×3 → 4×4 mm | Nordic nRF24L01+ product specification v1.0 |
| [NRF24L01P-T](pad-changes/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | Pads extended past the chip; outline 3×3 → 4×4 mm | Nordic nRF24L01+ product specification v1.0 |
| [OSTTC120162](pad-changes/Term_Block_1x12_P5mm.png) | Term_Block_1x12_P5mm | Pins 9 to 12 were up to 0.32 mm out of place | On Shore drawing |
| [PGB1010603MR](pad-changes/PGB1010603MR.png) | 0603 → ESD_0603_PGB1010603MR (new) | Pads 0.6 × 0.8 → 1.27 × 0.76 mm; gap between pads 0.8 → 0.51 mm | Littelfuse PGB1 Series datasheet, revised 04/14/25 |
| [RJLSE4208101T](pad-changes/Ethernet_Jack_RJLSE4208101T.png) | Ethernet_Jack_RJLSE4208101T | Shield pads moved about 0.6 mm | Amphenol RJLSE drawing |
| [RN171-I/RM](pad-changes/Wifi_Module_RN171.png) | Wifi_Module_RN171 | Two shield holes moved 0.76 and 0.25 mm | Microchip RN171 datasheet |
| [RN4020-V/RM](pad-changes/Bluetooth_Module_RN4020.png) | Bluetooth_Module_RN4020 | Ground pads 9 and 16 were missing; added to the footprint and symbol. Other pads moved in 0.25 mm | Microchip RN4020 datasheet, DS50002279E, figure 4-2; size of pads 9 and 16 measured from the drawing |
| [RN4020-V/RM120](pad-changes/Bluetooth_Module_RN4020.png) | Bluetooth_Module_RN4020 | Ground pads 9 and 16 were missing; added to the footprint and symbol. Other pads moved in 0.25 mm | Microchip RN4020 datasheet, DS50002279E, figure 4-2; size of pads 9 and 16 measured from the drawing |
| [RN4020-V/RM123](pad-changes/Bluetooth_Module_RN4020.png) | Bluetooth_Module_RN4020 | Ground pads 9 and 16 were missing; added to the footprint and symbol. Other pads moved in 0.25 mm | Microchip RN4020 datasheet, DS50002279E, figure 4-2; size of pads 9 and 16 measured from the drawing |
| [SJ1-2503A](pad-changes/Headphone_Jack_2.5mm_SJ1-2503A.png) | Headphone_Jack_2.5mm_SJ1-2503A | Peg hole 1.2 → 1.5 mm; pins moved 0.1 to 0.2 mm | CUI drawing |
| [SN49B12B](pad-changes/Headphone_Jack_6.35mm_SN49B12B.png) | Headphone_Jack_6.35mm_SN49B12B | Holes 2.08 → 1.45 mm; pins moved 0.2 mm | Switchcraft drawing |
| [TMP102AIDRLR](pad-changes/SOT-563.png) | SOT-563 | Pads narrowed 0.4 → 0.3 mm; gap between pads 0.1 → 0.2 mm | TI TMP102 datasheet, SBOS397I, DRL0006A layout |
| [TMP112AIDRLT](pad-changes/SOT-563.png) | SOT-563 | Pads narrowed 0.4 → 0.3 mm; gap between pads 0.1 → 0.2 mm | TI TMP112 datasheet, SBOS473L, DRL0006A layout |
| [TPD2E001DRLR](pad-changes/SOT-553.png) | SOT-553 | Pads narrowed 0.4 → 0.3 mm; gap between pads 0.1 → 0.2 mm | TI TPD2E001 datasheet, SLLS684I, DRL0005A layout |
| [W7500](pad-changes/TQFP-64_7x7mm.png) | TQFP-64_7x7mm | Pads stopped at the lead tips; now 1.0 → 1.475 mm long, mostly outward | WIZnet W7500 datasheet v1.0.2 |

#### Solder paste or mask

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| 450-0064 (obsolete) | Bluetooth_Module_450-0064 | Only the four ground pads are open and pasted | Laird TiWi-BLE (450-0064) datasheet |
| DRV8825PWPR | TSSOP-28-1EP_W4.40mm | Paste removed from covered copper | TI DRV8825 datasheet, SLVSA73F |
| SPH0645LM4H-B | SPH0645LM4H-B | Ground ring is now one open ground pad; before, only four small dots were exposed and the ring had no pin number | Knowles Rev C, page 8 |
| TFP401APZP | HTQFP-100_14x14mm | Paste limited to the 5.2 × 5.2 mm opening (was 12 × 12) | TI TFP401A datasheet, SLDS120H |
| TLC5940PWPR | TSSOP-28-1EP_W4.40mm | Paste removed from covered copper | TI TLC5940 datasheet, SLVS515D |
| TLC59711PWPR | TSSOP-20-1EP_W4.4mm | Paste removed from covered copper | TI TLC59711 datasheet, SBVS181A |

### 🟡 Minor

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| 0039281043 | HeaderPin_2x2_P4.2_Drill1.4mm | Outline 1.2 mm longer on the latch side; pads unchanged | Molex 3D model of 39281043 |
| 0473460001 | USB_Micro_B_Female_0473460001 | Outline 0.6 mm longer at the front, plus a 0.55 mm front lip; pads unchanged | Molex 3D model of 473460001 |
| 0475890001 | USB_Micro_AB_Female_0475890001 | 0.6 mm front lip added to the outline; pads unchanged | Molex drawing SD-47589-001 |
| 10118192-0001LF | USB_Micro_B_Female_10118192 | Outline moved 0.35 mm forward; pads unchanged | FCI drawing 10118192 rev B |
| 10118193-0001LF | USB_Micro_B_Female_10118193-0001LF | Board-edge line added | Amphenol drawing 10118193 rev E |
| [10118194-0001LF](pad-changes/USB_Micro_B_Female_10118194-0001LF.png) | USB_Micro_B_Female_10118194-0001LF | Solder pads added under the shell; board-edge line added | Amphenol drawing 10118194 rev D |
| 1935161 | Terminal_Block_D1.3mm_P5mm | Outline 10 × 4 → 10 × 9 mm, with the pins 4 mm from one side; pads unchanged | Phoenix Contact 1935161 sheet, 08/04/2015 |
| 2000-1-2-41-00-BK | HDMI_A_Female_2000-1-2-41-00-BK | Outline moved 0.46 mm forward; pads unchanged | CnC Tech drawing 2000-1-2-41-00-BK |
| 2542 | Cellular_Breakout_2542 | Outline 42 × 42 → 40.6 × 44.45 mm; pads unchanged | Adafruit FONA 808 breakout guide |
| 5045200691_Obsolete | SIM_Nano_5045200691 | Outline 11.8 × 12.8 → 13.4 × 15.1 mm; space for the open tray added; pads unchanged | Molex drawing SD-504520-001 rev D |
| 67996-412HLF | PinHeader_6x2_P2.54mm_Vertical | Pins numbered in pairs, to match the symbol; holes changed from 1.02 to 1.0 mm. The part has no fixed pin numbers | Amphenol drawing 67996 rev DM |
| 68021-412HLF | PinHeader_6x2_P2.54mm_Horizontal | Outline was for an upright header. It now shows the right-angle body and pins, 9.9 mm beyond the holes; pads unchanged | Amphenol drawing 68020 rev BN |
| 73725-0110BLF | USB_A_Female_Vertical_RA_73725-0110BLF | Outline moved 0.93 mm forward; pads unchanged | Amphenol drawing 73725 rev AM |
| 74320-9004 | DVI_Female_74320-9004 | Board-edge line added | Molex SD-74320-009 rev H |
| ACS770ECB-200U-PFF-T | CB-5_Formed_Leads | Outline 10 × 10 → 10 × 13 mm; pads unchanged | Allegro ACS770 datasheet, figure 4 |
| ACS770LCB-050B-PFF-T | CB-5_Formed_Leads | Outline 10 × 10 → 10 × 13 mm; pads unchanged | Allegro ACS770 datasheet, figure 4 |
| ACS770LCB-100U-PFF-T | CB-5_Formed_Leads | Outline 10 × 10 → 10 × 13 mm; pads unchanged | Allegro ACS770 datasheet, figure 4 |
| [ADXL337BCPZ-RL7](pad-changes/LFQFN-16-1EP_3x3mm.png) | LFQFN-16-1EP_3x3mm | Pad spacing 0.533 → 0.50 mm | Analog Devices ADXL337 datasheet, Rev 0 |
| [ADXL377BCPZ-RL7](pad-changes/LFQFN-16-1EP_3x3mm.png) | LFQFN-16-1EP_3x3mm | Pad spacing 0.533 → 0.50 mm | Analog Devices ADXL377 datasheet, Rev 0 |
| ATMEGA328-PU | DIP-28_W7.62mm | Body outline centred on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| ATMEGA328P-PU | DIP-28_W7.62mm | Body outline centred on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| AU-Y1006-3 | USB_A_Female_AU-Y1006-3 | Outline 0.6 mm longer at the back; front lip added; pads unchanged | Assmann drawing AU-Y1006-3 |
| B2B-PH-K-S(LF)(SN) | PinHeader_1x2_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| [B2B-PH-SM4-TB(LF)(SN)](pad-changes/PinHeader_1x2_P2mm.png) | PinHeader_1x2_P2mm | One mounting pad moved 0.2 mm | JST PH drawing |
| B2B-XH-A(LF)(SN) | PinHeader_1x2_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle. Also 0.5 mm shorter at one end; pads unchanged | JST XH datasheet |
| B3B-PH-K-S(LF)(SN) | PinHeader_1x3_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| B3B-XH-A(LF)(SN) | PinHeader_1x3_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| B4B-PH-K-S(LF)(SN) | PinHeader_1x4_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| B4B-XH-A(LF)(SN) | PinHeader_1x4_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| B5B-XH-A(LF)(SN) | PinHeader_1x5_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| CD14538BE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4050BE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4052BE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4053BE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD74HC4051E | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CPC1002NTR | SOP-4_W3.81mm | Outline 4.9 → 4.1 mm long; pads unchanged | IXYS CPC1002N datasheet |
| CPC1017NTR | SOP-4_W3.81mm | Outline 4.9 → 4.1 mm long; pads unchanged | IXYS CPC1002N datasheet |
| GSB443T33HR | USB_Micro_A_3.1_Female_GSB443T33HR | Outline moved 1.07 mm forward; 0.6 mm front lip added; pads unchanged | Amphenol drawing GSB443T33HR rev D |
| ICL7107CPLZ | DIP-40_W15.24mm | Body outline centred on the pins and set to the largest body size, 53.21 × 14.73 mm; holes unchanged | Renesas E40.6 |
| KBP04G | SIP-4_W3.81mm | Outline moved 0.8 mm; the leads are not in the middle; pads unchanged | Diodes KBP005G–KBP10G datasheet, Rev 13-2 |
| L293D | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| L293DNE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| LTR-301 | Phototransistor_4.4x1.5mm_P2.54_Radial | Missing courtyard added | Follows the outline and pads in the footprint |
| [LTST-C150KGKT](pad-changes/LED_1206.png) | 1206 → LED_1206 (new) | This part is an LED, so an LED footprint is more accurate than the general 1206. Pads 1.5 × 1.8 → 1.5 × 1.5 mm, 5.1 → 5.0 mm overall; cathode mark added. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C150KGKT datasheet, pages 1 and 7 |
| [LTST-C150KRKT](pad-changes/LED_1206.png) | 1206 → LED_1206 (new) | This part is an LED, so an LED footprint is more accurate than the general 1206. Pads 1.5 × 1.8 → 1.5 × 1.5 mm, 5.1 → 5.0 mm overall; cathode mark added. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C150KRKT datasheet, pages 1 and 7 |
| [LTST-C150KSKT](pad-changes/LED_1206.png) | 1206 → LED_1206 (new) | This part is an LED, so an LED footprint is more accurate than the general 1206. Pads 1.5 × 1.8 → 1.5 × 1.5 mm, 5.1 → 5.0 mm overall; cathode mark added. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C150KSKT datasheet, pages 1 and 7 |
| [LTST-C150TBKT](pad-changes/LED_1206.png) | 1206 → LED_1206 (new) | This part is an LED, so an LED footprint is more accurate than the general 1206. Pads 1.5 × 1.8 → 1.5 × 1.5 mm, 5.1 → 5.0 mm overall; cathode mark added. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C150TBKT datasheet, pages 1 and 7 |
| LTST-C170KFKT | 0805 → LED_0805 | This part is an LED, so LED_0805 is more accurate than the general 0805. Cathode mark added; pads unchanged. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C170KFKT datasheet, pages 1 and 6 |
| LTST-C170TBKT | 0805 → LED_0805 | This part is an LED, so LED_0805 is more accurate than the general 0805. Cathode mark added; pads unchanged. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C170TBKT datasheet, pages 1 and 7 |
| LTST-C171KGKT | 0805 → LED_0805 | This part is an LED, so LED_0805 is more accurate than the general 0805. Cathode mark added; pads unchanged. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C171KGKT datasheet, pages 1 and 5 |
| LTST-C171KRKT | 0805 → LED_0805 | This part is an LED, so LED_0805 is more accurate than the general 0805. Cathode mark added; pads unchanged. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C171KRKT datasheet, pages 1 and 5 |
| LTST-C171KSKT | 0805 → LED_0805 | This part is an LED, so LED_0805 is more accurate than the general 0805. Cathode mark added; pads unchanged. Symbol pin numbers changed to match: pin 1 is now the cathode. Update symbol and footprint together | Lite-On LTST-C171KSKT datasheet, DS22-2000-110 rev E, pages 1 and 7 |
| LTV-847 | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| MAX232N | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| MAX3232CPE+ | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [MB6S](pad-changes/TO-269AA.png) | TO-269AA | Pads enlarged to 2.1 × 1.55 mm | onsemi MB8S/D Rev 5, case 751EP |
| [MB6S-TP](pad-changes/TO-269AA.png) | TO-269AA | Pads enlarged to 2.1 × 1.55 mm | MCC MB05S–MB10S datasheet; the pads cover its layout |
| MCP23008-E/P | DIP-18_W7.62mm | Body outline centred on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| MCP23017-E/SP | DIP-28_W7.62mm | Body outline centred on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| MCP23018-E/SP | DIP-28_W7.62mm | Body outline centred on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| MCP3008-I/P | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [MPL115A1](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL115A1 datasheet, Rev 8, figure 11 |
| [MPL3115A2](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL3115A2 datasheet, Rev 5.1, figure 12 |
| [MPL3115A2R1](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL3115A2 datasheet, Rev 5.1, figure 12 |
| [MPU-9250](pad-changes/QFN-24-1EP_3x3mm.png) | QFN-24-1EP_3x3mm | Centre pad turned 90°; outer pads 0.25 → 0.20 mm wide | InvenSense PS-MPU-9250A-01 |
| [MS580314BA01-00](pad-changes/Altimeter_MS580314BA.png) | Altimeter_MS580314BA | The longer pad is pin 3, not pin 7 | TE MS5803-14BA datasheet |
| MSP430G2553IN20 | DIP-20_W7.62mm | Body outline centred on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [NL-SW-LTE-GELS3-C](pad-changes/Cellular_Modem_NL-SW-LTE-GELS3-C.png) | Cellular_Modem_NL-SW-LTE-GELS3-C | Pin rows 21.88 → 22.00 mm apart | NimbeLink datasheet |
| OKI-78SR-5/1.5-W36-C | SIP-3_P2.54mm_OKI-78SR-5_1.5-W36-C | Outline 10.9 × 9.3 → 10.4 × 7.6 mm; the pins are not in the middle; pads unchanged | Murata OKI-78SR datasheet MDC_OKI-78SR-W36.C01 |
| OSTTC020162 | Term_Block_1x2_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC022162 | Term_Block_1x2_P5.08MM | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC023162 | Term_Block_1x2_P10.16mm | Body outline corrected to 16.16 × 7.5 mm, with the wire side 3.3 mm from the pins; holes unchanged | No maker drawing exists for this part. Body and hole size from On Shore OSTTCXX0162 rev A, same family; hole spacing confirmed by hand |
| OSTTC030162 | Term_Block_1x3_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC032162 | TERM_BLOCK_1x3_P5.08MM | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC040162 | Term_Block_1x4_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC042162 | Term_Block_1x4_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC050162 | Term_Block_1x5_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC052162 | Term_Block_1x5_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC060162 | Term_Block_1x6_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC062162 | Term_Block_1x6_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC070162 | Term_Block_1x7_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC072162 | Term_Block_1x7_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC080162 | Term_Block_1x8_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC082162 | Term_Block_1x8_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC102162 | Term_Block_1x10_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC120162 | Term_Block_1x12_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC122162 | Term_Block_1x12_P5.08mm | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| PIC16F628A-I/P | DIP-18_W7.62mm | Body outline centred on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| PIC16F690-I/P | DIP-20_W7.62mm | Body outline centred on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| PIC16F877A-I/P | DIP-40_W15.24mm | Body outline centred on the pins and set to the largest body size, 53.21 × 14.73 mm; holes unchanged | Renesas E40.6 |
| PRT-13612 | Thermocouple_Connector_PCC-SMP-K | Outline moved 1.1 mm back; pads unchanged | Omega PCC-SMP drawing |
| [RA49B14B](pad-changes/Headphone_Jack_6.35mm_RA49B14B.png) | Headphone_Jack_6.35mm_RA49B14B | Pins moved 0.2 mm | Switchcraft drawing |
| RB1-125BAG1A | RJ45_Female_RB1-125BAG1A | Outline 1.1 mm shorter at the front; pads unchanged | UDE drawing RB1-125BAG1A rev XA |
| SG3525AN | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SJ-3523-SMT-TR | Switch_Slide_11.6x4mm_SJ-3523-SMT | Outline moved 0.9 mm forward; pads unchanged | Same Sky SJ-352X-SMT datasheet, 04/15/2025 |
| SJ1-3523N | Headphone_Jack_3.5mm_SJ1-3523N | Outline 0.5 mm longer at the front; pads unchanged | Same Sky SJ1-352XN datasheet, 09/12/2024 |
| SN74HC165N | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN74HC595N | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN74LVC245AN | DIP-20_W7.62mm | Body outline centred on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN754410NE | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TL494CN | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TLC5916IN | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TPD1E10B06DPYR | XDFN-2_1x0.60mm | Outline 2.0 → 1.0 mm long; pads unchanged | TI TPD1E10B06 datasheet SLLSEB1G |
| TPIC6B595N | DIP-20_W7.62mm | Body outline centred on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| UE27AC54100 | USB_A_Female_UE27AC54100 | Outline 0.75 mm longer at the back; front lip added; pads unchanged | Amphenol drawing P-UE27-ACX4-X0X rev H |
| ULN2003A | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| ULN2003AN | DIP-16_W7.62mm | Body outline centred on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| ULN2803A | DIP-18_W7.62mm | Body outline centred on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| ULQ2803A | DIP-18_W7.62mm | Body outline centred on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| VAOS-C402S9-BW/50 | LED_7Seg_VAOS-C402S9-BW_50 | Outline 6.6 × 19.3 → 9.8 × 18.7 mm; pads unchanged | VAOS-C402S9-BW/50 datasheet |
| WIZ810MJ | WizNet_Module_WIZ810MJ | Outline 5.5 mm longer at the network jack end; pads unchanged | WIZnet WIZ810MJ datasheet, section 4 |
| [WIZ820IO](pad-changes/Mag_Jack_Module_WIZ820IO.png) | Mag_Jack_Module_WIZ820IO | Pins moved up to 0.09 mm; holes 0.89 → 1.0 mm | WIZnet user manual |
| X000048 | DIP-28_W7.62mm | Body outline centred on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| [XLH736022.579200I](pad-changes/Oscillator_XLH736022.579200I.png) | Oscillator_XLH736022.579200I | Four pads → six, numbered 1 to 6 as on the current part. The symbol matches | Renesas XL datasheet, March 2, 2022 |

#### Pin names corrected

| Part | Pin | Old name | Now | Checked against |
|---|---|---|---|---|
| CC1200RHBT | 4 | GPIO4 | GPIO2 | TI CC1200 datasheet, SWRS123D |
| CP2102-GMR | 18 | Drawn twice: NC and VPP | NC only. VPP is for the CP2109 | Silicon Labs CP2102/9 datasheet, Rev. 1.8, page 11 |
| LSM9DS1TR | 6 | SDO_A/G | SDO_M | ST DocID025715 Rev 3 |
| MAX31865ATP+ | 3 | REFIM- | REFIN- | Maxim MAX31865 datasheet, page 7 |
| SPWF01SA.11 | 10 | RST1_DP | RTS1_DP | ST DocID025635 Rev 9 |
| WF111-E-V1 | 4 | SDIO_DATA[4] | SDIO_DATA[2] | Bluegiga WF111 datasheet, version 1.2.2 |

### ⚪ Pins checked; pads match KiCad's footprint

The pins of these parts now match the maker's datasheet, but we have not seen the maker's own pad drawing.

| Part | Footprint | What we know |
|---|---|---|
| DS2413P+ | LSOJ-6_W3.76mm | This is the TSOC version. Pads are the same as KiCad's TSOC-6 footprint, which KiCad says is based on Maxim land pattern 90-0321. The TDFN version, DS2413Q+T&R, needs a different footprint |
| MAX31865ATP+ | TQFN-20-1EP_5x5mm | Pads agree with KiCad's footprint, which KiCad says is based on Maxim drawing 21-0140 (T2055-5) |

### ⚪ Not checked

| Part | Footprint | What we know |
|---|---|---|
| E8199-001-01 (obsolete) | USB_A_Female_E8199-001-01 | **Not compared with anything.** The part is no longer made and we found no maker drawing. Compare the footprint with the part before you order a board |

Some rows above also name a limit in the "Checked against" column, such as "lead size not given".

### Part status

Apart from the parts under "Renamed", labels such as Active and Obsolete are Digi-Key's from the original library.
They may be out of date, so check that a part is still sold before you use it.

### Added

- KiCad 10 version of the library. The main conversion is by Damien LaRocque (Digi-Key pull request 180); the `src` folder was converted here. The older `.lib` files are kept.
- 3D models for 209 footprints, using the models that come with KiCad.
- New footprints: `DIP-4_W7.62mm_P5.08mm`, `ESD_0603_PGB1010603MR`, `ESP32-WROOM-32`, `LED_0805`, `LED_1206`, `LED_1206_ReverseMount_Hole2.0x2.6mm`, `Test_Point_D1.6mm`, `TO-92-3-135AN` and `TO-92-3-135AR`.

### Renamed

| Old name | New name | Why |
|---|---|---|
| Symbol 0734120114 | 0734120114_Obsolete | Obsolete, notice 516559. Last order 1 October 2025 ([Molex notice](https://www.farnell.com/datasheets/4499253.pdf)) |
| Symbol 1N5817 | 1N5817_Obsolete | Obsolete. The lead-free 1N5817G is still active ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/schottky-diodes-schottky-rectifiers/1n5817)) |
| Symbol 1N5819 | 1N5819_Obsolete | Obsolete. The lead-free 1N5819G is still active ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/schottky-diodes-schottky-rectifiers/1n5819)) |
| Symbol 2040210-1_NonStock | 2040210-1_Obsolete | Obsolete ([copy of TE data page for 2040210-1](https://www.zoro.com/static/cms/enhanced_pdf/Waldom%20Electronics_productxx2040210xx1.datasheetxx4e4e0a.pdf)) |
| Symbol 2542 | 2542_Obsolete | Discontinued (Adafruit product page: "No longer stocked") |
| Symbol 28086 | 28086_Obsolete | 10-pack no longer listed on Parallax's website; this doesn't mean the module itself has ended ([Parallax website, searched 31 December 2026](https://www.parallax.com/)) |
| Symbol 2N3866_NonStock | 2N3866_Obsolete | Discontinued (Central notice PDN01114, 2019) |
| Symbol 2N5109 | 2N5109_Obsolete | Discontinued (Central notice PDN01114, 2019) |
| Symbol 2N7002P_215 | 2N7002P_215_NRND | Not for new designs; Nexperia recommends 2N7002H ([Nexperia USA Inc. product page](https://www.nexperia.com/product/2N7002P)) |
| Symbol 5045200691 | 5045200691_Obsolete | Part discontinued |
| Symbol 54602-908LF | 54602-908LF_LTB | End of life on 19 November 2027, notice 26-215. Still sold until then ([Amphenol ICC notice](https://www.tti.com/content/dam/ttiinc/products/PCN/Amphenol/Amphenol-PCN-26215.pdf)) |
| Symbol A2235-H | A2235-H_Obsolete | Part discontinued |
| Symbol AD595AQ | AD595AQ_NRND | Not recommended for new designs ([Analog Devices Inc. product page](https://www.analog.com/en/products/ad595.html)) |
| Symbol ADXL337BCPZ-RL7 | ADXL337BCPZ-RL7_NRND | Not recommended for new designs ([Analog Devices Inc. product page](https://www.analog.com/en/products/adxl337.html)) |
| Symbol ADXL377BCPZ-RL7 | ADXL377BCPZ-RL7_Obsolete | Obsolete; Analog Devices recommends ADXL335 ([Analog Devices Inc. product page](https://www.analog.com/en/products/adxl377.html)) |
| Symbol APDS-9960 | APDS-9960_Obsolete | Obsolete ([Broadcom Limited product page](https://www.broadcom.com/products/optical-sensors/integrated-ambient-light-and-proximity-sensors/apds-9960)) |
| Symbol BC118_1103394 | BC118_1103394_Obsolete | End of life; listed under the maker's end-of-life modules ([Sierra Wireless product page](https://dev-source.sierrawireless.com/devices/wifi-bluetooth-modules/bc118)) |
| Symbol BC127-1103383 | BC127-1103383_Obsolete | Obsolete (a SparkFun forum post of November 2022 gives final orders by the end of 2022; no maker notice could be opened) |
| Symbol BC560CTA | BC560CTA_Obsolete | Every BC560C order number listed is obsolete; this one is no longer listed ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/general-purpose-and-low-vcesat-transistors/bc560c)) |
| Symbol BL600-SA | BL600-SA_Obsolete | EOL (end of life) ([Ezurio product page](https://ezurio.com/wireless-modules/bluetooth-modules/bluetooth-42-and-40-modules/bl600-series)) |
| Symbol BLE113-A-M256K | BLE113-A-M256K_Obsolete | End of life according to Octopart; not found on Silicon Labs' website ([Octopart, checked 31 December 2026](https://octopart.com/search?q=BLE113-A-M256K)) |
| Symbol BLE113-A-V1 | BLE113-A-V1_Obsolete | Obsolete according to mouser.com (see also [Silicon Labs end-of-life notice 2022-01-18-1171](https://www.mouser.com/PCN/Silicon_Laboratories_2204251171_End_of_Life_Notification_for_BLE113_Modules.pdf)) |
| Symbol BM77SPPS3MC2-0007AA | BM77SPPS3MC2-0007AA_Obsolete | End of life; Microchip recommends BM78 ([Microchip Technology product page](https://www.microchip.com/en-us/product/BM77)) |
| Symbol BMP280 | BMP280_Obsolete | No longer listed in Bosch Sensortec's product guide ([Bosch Sensortec product selector, version 18.0, April 2026](https://www.bosch-sensortec.com/media/boschsensortec/downloads/promotion_material/product-selector-en.pdf)) |
| Symbol BNO055 | BNO055_NRND | Not recommended for new designs ([Bosch Sensortec product page](https://www.bosch-sensortec.com/products/smart-sensor-systems/bno055/)) |
| Symbol CAM-M8C-0-10 | CAM-M8C-0-10_NRND | Not recommended for new designs; u-blox suggests CAM-M8Q-0 |
| Symbol CCS811B-JOPD500 | CCS811B-JOPD500_Obsolete | The CCS811 is discontinued; use ENS160 ([ScioSense product page](https://github.com/sciosense/CCS811_driver)) |
| Symbol CPC1002NTR | CPC1002NTR_Obsolete | End of life, notice EIC-1177. Last order 11 November 2026 ([Littelfuse/IXYS Integrated Circuits Division notice](https://www.farnell.com/datasheets/4807592.pdf)) |
| Symbol CPC1017NTR | CPC1017NTR_Obsolete | End of life, notice EIC-1177. Last order 11 November 2026 ([Littelfuse/IXYS Integrated Circuits Division notice](https://www.farnell.com/datasheets/4807592.pdf)) |
| Symbol CYBLE-022001-00 | CYBLE-022001-00_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/CYBLE-022001-00)) |
| Symbol DF04M | DF04M_Obsolete | Obsolete ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/rectifiers/df04m)) |
| Symbol DRV8871DDA | DRV8871DDA_Obsolete | OBSOLETE, no longer in production. DRV8871DDAR is active ([Texas Instruments product page](https://www.ti.com/product/DRV8871/part-details/DRV8871DDA)) |
| Symbol ESP32-WROOM-32 | ESP32-WROOM-32_NRND | Not recommended for new designs (Espressif datasheet v3.8) |
| Symbol FDG6303N | FDG6303N_Obsolete | Last Shipments ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/mosfets/fdg6303n)) |
| Symbol FQP30N06L | FQP30N06L_Obsolete | Discontinued, notice PD24792XB. Last order 30 December 2022 ([onsemi notice](https://www.farnell.com/datasheets/3759236.pdf)) |
| Symbol FT2232D-REEL | FT2232D-REEL_Obsolete | End of life. Last order 30 June 2023 ([FTDI notice](https://www.farnell.com/datasheets/4198431.pdf)) |
| Symbol FT232RL-REEL | FT232RL-REEL_Obsolete | End of life. Last order 1 June 2024; FTDI's pin-to-pin replacement is FT232RNL-REEL ([FTDI notice, 1 March 2024](https://www.farnell.com/datasheets/4198422.pdf)) |
| Symbol FT232RQ-REEL | FT232RQ-REEL_Obsolete | End of life. Last order 1 June 2024; FTDI's pin-to-pin replacement is FT232RNQ-REEL ([FTDI notice, 1 March 2024](https://www.farnell.com/datasheets/4198422.pdf)) |
| Symbol HIH-4030-001 | HIH-4030-001_Obsolete | Obsolete, notice of 24 February 2025. Last order 31 May 2025 ([Honeywell Sensing and Productivity Solutions notice](https://www.farnell.com/datasheets/4502773.pdf)) |
| Symbol HIH6130-021-001 | HIH6130-021-001_Obsolete | Obsolete, notice of 24 February 2025. Last order 31 May 2025 ([Honeywell Sensing and Productivity Solutions notice](https://www.farnell.com/datasheets/4502773.pdf)) |
| Symbol ICL7107CPLZ | ICL7107CPLZ_Obsolete | Obsolete ([Renesas Electronics Corporation product page](https://www.renesas.com/en/products/icl7107)) |
| Symbol IR2110PBF | IR2110PBF_NRND | Not for new design ([Infineon Technologies product page](https://www.infineon.com/part/IR2110)) |
| Symbol IRLB3034PBF | IRLB3034PBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLB3034)) |
| Symbol IRLB8721PBF | IRLB8721PBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLB8721)) |
| Symbol IRLML2402TRPBF | IRLML2402TRPBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLML2402)) |
| Symbol IRLML2502TRPBF | IRLML2502TRPBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLML2502)) |
| Symbol IRLML6401TRPBF | IRLML6401TRPBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLML6401)) |
| Symbol IRLML6402TRPBF | IRLML6402TRPBF_Obsolete | End of life product ([Infineon Technologies product page](https://www.infineon.com/part/IRLML6402)) |
| Symbol J175-D26Z | J175-D26Z_Obsolete | Last Shipments ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/jfets/j175)) |
| Symbol JSM1-12V-5 | JSM1-12V-5_Obsolete | Discontinued as of 2021 ([Panasonic Industry product page](https://industry.panasonic.com/ap/en/products/control/relay/vehicle/number/ajsm331)) |
| Symbol KSA1220AYS | KSA1220AYS_Obsolete | Obsolete ([onsemi product page](https://www.onsemi.com/products/discrete-power-modules/general-purpose-and-low-vcesat-transistors/ksa1220a)) |
| Symbol L4931CD120-TR | L4931CD120-TR_Obsolete | No longer manufactured ([STMicroelectronics notice AMS/20/11932](https://www.mouser.com/PCN/STMicroelectronics_11932.pdf)) |
| Symbol LG_L29K-G2J1-24-Z | LG_L29K-G2J1-24-Z_Obsolete | Discontinued (ams OSRAM product page) |
| Symbol LH_R974-LP-1 | LH_R974-LP-1_Obsolete | Discontinued (ams OSRAM product page) |
| Symbol LIS3DSHTR | LIS3DSHTR_Obsolete | Obsolete; ST recommends LIS2HH12 ([STMicroelectronics product page](https://www.st.com/content/st_com/en/products/mems-and-sensors/accelerometers/lis3dsh.html)) |
| Symbol LIS3MDLTR | LIS3MDLTR_Obsolete | Obsolete; ST recommends LIS2MDL ([STMicroelectronics product page](https://www.st.com/en/mems-and-sensors/lis3mdl.html)) |
| Symbol LNK304DG-TL | LNK304DG-TL_NRND | Data sheet page 14: the "G" material version is not recommended for new designs ([Power Integrations LinkSwitch-TN data sheet, Rev. P](https://www.power.com/sites/default/files/product-docs/lnk302_304-306.pdf)) |
| Symbol LNK306DG-TL | LNK306DG-TL_NRND | Data sheet page 14: the "G" material version is not recommended for new designs ([Power Integrations LinkSwitch-TN data sheet, Rev. P](https://www.power.com/sites/default/files/product-docs/lnk302_304-306.pdf)) |
| Symbol LSM6DS3TR | LSM6DS3TR_Obsolete | Terminated, notice AMS/21/12570. Last order 29 July 2021 ([STMicroelectronics notice](https://www.farnell.com/datasheets/3187690.pdf)) |
| Symbol LSM9DS1TR | LSM9DS1TR_Obsolete | Terminated, notice AMS/22/13480. Last order 9 December 2022 ([STMicroelectronics notice](https://www.farnell.com/datasheets/3752397.pdf)) |
| Symbol MCP2551-I_SN | MCP2551-I_SN_NRND | Data sheet cover: not recommended for new designs, use MCP2561 ([Microchip Technology data sheet](https://cdn.sparkfun.com/assets/8/d/9/b/8/20001667G.pdf)) |
| Symbol MCP4017T-103E_LT | MCP4017T-103E_LT_Obsolete | Discontinued, last order 30 April 2025. Use the same number ending /LTY ([Microchip Technology notice](https://www.farnell.com/datasheets/4422181.pdf)) |
| Symbol MCP4018T-103E_LT | MCP4018T-103E_LT_Obsolete | Discontinued, last order 30 April 2025. Use the same number ending /LTY ([Microchip Technology notice](https://www.farnell.com/datasheets/4422181.pdf)) |
| Symbol MMA8451QR1 | MMA8451QR1_Obsolete | No longer manufactured; NXP suggests FXLS8971CF or FXLS8974CF ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8451Q)) |
| Symbol MMA8451QT | MMA8451QT_Obsolete | No longer manufactured; NXP suggests FXLS8971CF or FXLS8974CF ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8451Q)) |
| Symbol MMA8452QR1 | MMA8452QR1_Obsolete | No longer manufactured ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8452Q)) |
| Symbol MMA8452QT | MMA8452QT_Obsolete | No longer manufactured ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8452Q)) |
| Symbol MMA8652FCR1 | MMA8652FCR1_Obsolete | End of life; NXP recommends FXLS8974CF ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8652FC)) |
| Symbol MMA8653FCR1 | MMA8653FCR1_Obsolete | No longer manufactured ([NXP USA Inc. product page](https://www.nxp.com/products/MMA8653FC)) |
| Symbol MPL3115A2 | MPL3115A2_Obsolete | Discontinued; now sold as MPL3115A2S ([NXP USA Inc. product page](https://www.nxp.com/products/MPL3115A2)) |
| Symbol MPL3115A2R1 | MPL3115A2R1_Obsolete | Discontinued; now sold as MPL3115A2S ([NXP USA Inc. product page](https://www.nxp.com/products/MPL3115A2)) |
| Symbol MPSA42-AP | MPSA42-AP_Obsolete | Discontinued, notice 012320-1. Last order 23 July 2020 ([MCC notice](https://www.mccsemi.com/pdf/eol/EOL_TO-92_SOT-883_package.pdf)) |
| Symbol MPSA92-AP | MPSA92-AP_Obsolete | Discontinued, notice 012320-1. Last order 23 July 2020 ([MCC notice](https://www.mccsemi.com/pdf/eol/EOL_TO-92_SOT-883_package.pdf)) |
| Symbol MRF24WG0MA-I_RM | MRF24WG0MA-I_RM_Obsolete | End of life; Microchip recommends ATWINC1500 ([Microchip Technology product page](https://www.microchip.com/en-us/product/MRF24WG0MA)) |
| Symbol NRF51422-QFAC-R | NRF51422-QFAC-R_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51422)) |
| Symbol NRF51822-CFAC-R | NRF51822-CFAC-R_Obsolete | Obsolete (listed as obsolete by Mouser; no Nordic notice found) |
| Symbol NRF51822-QFAA-R7 | NRF51822-QFAA-R7_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51822)) |
| Symbol NRF51822-QFAA-T | NRF51822-QFAA-T_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51822)) |
| Symbol NRF51822-QFAB-R7 | NRF51822-QFAB-R7_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51822)) |
| Symbol NRF51822-QFAC-R | NRF51822-QFAC-R_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51822)) |
| Symbol NRF51822-QFAC-R7 | NRF51822-QFAC-R7_NRND | Not recommended for new designs ([Nordic Semiconductor ASA product page](https://www.nordicsemi.com/Products/nRF51822)) |
| Symbol PCA9306D_118 | PCA9306D_118_Obsolete | End of life ([NXP USA Inc. product page](https://www.nxp.com/part/PCA9306D)) |
| Symbol PCA9685PW_112 | PCA9685PW_112_Obsolete | End of life in tube packing (,112) only; NXP still lists PCA9685PW as active ([NXP USA Inc. product page](https://www.nxp.com/part/PCA9685PW)) |
| Symbol PCF8523T_1_118 | PCF8523T_1_118_Obsolete | End of life ([NXP USA Inc. product page](https://www.nxp.com/part/PCF8523T)) |
| Symbol PESD1CAN-UX | PESD1CAN-UX_NRND | Not for design in; Nexperia recommends PESD2CANFD24LU-Q ([Nexperia USA Inc. product page](https://www.nexperia.com/product/PESD1CAN-U)) |
| Symbol PESD1CAN_215 | PESD1CAN_215_NRND | Not for new designs; Nexperia recommends PESD2CANFD24LT-Q, or PESD2IVN24T-Q for lower clamping voltage ([Nexperia USA Inc. product page](https://www.nexperia.com/product/PESD1CAN)) |
| Symbol PESD2CAN_215 | PESD2CAN_215_NRND | Not for design in; Nexperia recommends PESD2CAN24T-Q ([Nexperia USA Inc. product page](https://www.nexperia.com/product/PESD2CAN)) |
| Symbol PHOTONH | PHOTONH_Obsolete | Deprecated; Particle suggests Photon 2 |
| Symbol PKMCS0909E4000-R1 | PKMCS0909E4000-R1_LTB | Being discontinued. Can still be ordered until 31 March 2027 ([Murata Electronics notice](https://www.farnell.com/datasheets/4530480.pdf)) |
| Symbol PN2907A-AP | PN2907A-AP_Obsolete | Discontinued, notice 012320-1. Last order 23 July 2020 ([MCC notice](https://www.mccsemi.com/pdf/eol/EOL_TO-92_SOT-883_package.pdf)) |
| Symbol RN42-I_RM | RN42-I_RM_NRND | Named in Microchip end-of-life notice MFOL-24SJQF382 (April 2022); Microchip's product page says not recommended for new designs ([Microchip Technology notice](https://www.farnell.com/datasheets/3723037.pdf)) |
| Symbol RN42HID-I_RM | RN42HID-I_RM_NRND | Named in Microchip end-of-life notice MFOL-24SJQF382 (April 2022); Microchip's product page says not recommended for new designs ([Microchip Technology notice](https://www.farnell.com/datasheets/3723037.pdf)) |
| Symbol RN4677-V_RM100 | RN4677-V_RM100_Obsolete | End of life; Microchip recommends RNBD350UE ([Microchip Technology product page](https://www.microchip.com/en-us/product/RN4677)) |
| Symbol RN52-I_RM | RN52-I_RM_Obsolete | Named in end-of-life notice MFOL-24SJQF382 (27 April 2022). Product page says End of Life ([Microchip Technology notice](https://www.farnell.com/datasheets/3723037.pdf)) |
| Symbol SFH_203_P | SFH_203_P_LTB | Being discontinued, notice OS-PDN-2026-027. Can still be ordered until 15 March 2027 ([ams OSRAM AG notice](https://www.tti.com/content/dam/ttiinc/products/PCN/Osram/Osram-OBSL-OS-PDN-2026-027.PDF)) |
| Symbol SFH_229 | SFH_229_Obsolete | Discontinued ([ams OSRAM AG product page](https://ams-osram.com/products/photodetectors/photodiodes/osram-radial-t1-sfh-229)) |
| Symbol SFH_2701 | SFH_2701_Obsolete | Discontinued ([ams OSRAM AG product page](https://ams-osram.com/products/photodetectors/photodiodes/osram-chip-led-sfh-2701)) |
| Symbol SN74LVC2G17DBVR_Discontinued | SN74LVC2G17DBVR | Active ([Texas Instruments product page](https://www.ti.com/product/SN74LVC2G17/part-details/SN74LVC2G17DBVR)) |
| Symbol TPS61200DRCR_Discontinued | TPS61200DRCR | Active ([Texas Instruments product page](https://www.ti.com/product/TPS61200/part-details/TPS61200DRCR)) |
| Symbol ULN2803ADWR | ULN2803ADWR_Obsolete | Discontinued, notice 20220914000.3 (14 September 2022). Replacement ULN2803CDWR is not pin-to-pin compatible ([Texas Instruments notice](https://cdn.soselectronic.com/productdata/09/7b/c8b002d7/uln-2803-adw.pdf)) |
| Symbol UX60-MB-5ST | UX60-MB-5ST_Obsolete | Discontinued 30 September 2021; Hirose's replacement is UX60-MB-5ST(70), code CL0240-0001-9-70 ([Hirose Electric Co Ltd product page](https://www.hirose.com/en/product/p/CL0240-0001-9-00)) |
| Symbol V7805-1000 | V7805-1000_Obsolete | Discontinued ([Bel Power Solutions product page](https://www.belfuse.com/products/power-supplies/dc-dc-converters/v7805-1000)) |
| Symbol V7805-500 | V7805-500_Obsolete | Discontinued ([Bel Power Solutions product page](https://www.belfuse.com/products/power-supplies/dc-dc-converters/v7805-500)) |
| Symbol VEML6070 | VEML6070_Obsolete | Discontinued, notice OSI-1093-2019 (26 September 2019) ([Vishay Semiconductor Opto Division notice](https://www.farnell.com/datasheets/2883238.pdf)) |
| Symbol VL6180XV0NR_1 | VL6180XV0NR_1_Obsolete | Obsolete ([STMicroelectronics product page](https://www.st.com/en/imaging-and-photonics-solutions/vl6180x.html)) |
| Symbol WF121-A-V2 | WF121-A-V2_Obsolete | End of life, notice 2022-03-22-1222. Last order 28 September 2022 ([Silicon Labs notice](https://www.farnell.com/datasheets/3704658.pdf)) |
| Symbol WIZ820IO | WIZ820IO_NRND | Not recommended for new design; support has ended ([WIZnet product page](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io)) |
| Symbol WRL-13678 | WRL-13678_Obsolete | SparkFun now sells WRL-17146 instead |
| Symbol XB24CAWIT-001 | XB24CAWIT-001_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-zigbee)) |
| Symbol XB24CZ7PIT-004 | XB24CZ7PIT-004_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-zigbee)) |
| Symbol XB24CZ7UIS-004 | XB24CZ7UIS-004_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-zigbee)) |
| Symbol XB24CZ7WIT-004 | XB24CZ7WIT-004_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-zigbee)) |
| Symbol XB2B-WFST-001 | XB2B-WFST-001_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-wi-fi)) |
| Symbol XB2B-WFWT-001 | XB2B-WFWT-001_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-wi-fi)) |
| Symbol XBP24CZ7SIT-004 | XBP24CZ7SIT-004_NRND | NRND (not recommended for new designs) ([Digi product page](https://www.digi.com/products/embedded-systems/digi-xbee/rf-modules/2-4-ghz-rf-modules/xbee-zigbee)) |
| Footprint PinHeader_1x2_P3.96mm_Drill1.6mm | PinHeader_1x2_P3.96mm_Drill1.7mm | The name includes the hole size |
| Footprint Test-Point-Pin_Drill2.79mm | Test-Point-Pin_SMD_D2.79mm | It is now a pad, not a hole |
