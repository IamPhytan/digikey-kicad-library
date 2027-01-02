# Change log

These corrections were made by Handmade Electronics. This is not an official DigiKey release.

The sections are named after the versions of the Handmade Electronics fork, such as v2.3.0-HE.1. The newest is first.

Not sure what a word means, such as "via" or "courtyard"? See the [definitions](DEFINITIONS.md).

Each section shows only what changed since the version before it. If you're moving from DigiKey's original library, read all the sections.

**Contents**

- [v2.3.0-HE.1](#v230-he1)
  - [🟠 May not fit or solder well](#-may-not-fit-or-solder-well)
  - [🟡 Minor](#-minor)
  - [Added](#added)
- [v2.2.1-HE.1](#v221-he1)
- [v2.2.0-HE.1](#v220-he1)
- [v2.1.0-HE.1](#v210-he1)
- [v2.0.0-HE.1](#v200-he1)

Looking for one part? Press Ctrl+F (Command+F on a Mac) and type its part number. To see every heading, use GitHub's **Outline** button at the top right of this file.

Changes are listed with the most serious first:

| Level | Meaning |
|---|---|
| 🔴 **Could ruin a board** | Wrong connections, or the part cannot be fitted |
| 🟠 **May not fit or solder well** | Tight holes, pads or holes out of position, solder paste in the wrong place |
| 🟡 **Minor** | Small corrections; boards made with the old version will most likely work |
| ⚪ **Not checked** | We had no usable drawing from the manufacturer, or could only check the pins |

**Already used one of these parts?** Finished KiCad designs keep their own copy of the old footprint and symbol.
Compare your board with the entry below. To bring in the correction, use
*Tools → Update Symbols from Library* in the schematic editor, then
*Update PCB from Schematic* and *Tools → Update Footprints from Library* in the board editor.

---

## v2.3.0-HE.1

Compared with v2.2.1-HE.1.

This version keeps solder paste out of the via holes under chips, shows where the board must end for parts that hang below it, and names a newer part for 28 older ones. It has the same 1,073 parts as before.

In the "Checked against" column, **General rule** means the manufacturer's datasheet gives no paste pattern for that part. We then split the paste into smaller openings. We aim for about 65% of the pad, which is our choice. TI's soldering guide for chips without leads (SLUA271C, page 11) says 50–70%. Where via holes leave little room, the share is lower.

If a part number is a link, the pads or vias changed. The link opens a picture: red is v2.2.1-HE.1, green is the layout now, and dashed lines are holes.

Check your board if you used one of these:

- **OPT3001DNPT:** the vias in its center pad are gone. Connect the pad to ground with a trace.
- **PE42423MLBA-Z:** it now has 5 vias in its center pad instead of 9.
- **142-0701-801, SJ1-3523N, UP2-AH-1-TH, and the XBee PRO modules with an antenna connector:** check that your board stops before the part that hangs down. See "Board edge line missing".

**Before you order a board:**

- **Ask for tented vias.** Tented means covered with solder mask. At JLCPCB, choose "Tented" under "Via Covering". The footprints work on 2-layer and 4-layer boards, and you do not need filled vias.
- **Vias inside a pad stay open on the chip side.** JLCPCB can only close these by filling them, which costs extra on 4-layer boards. We keep solder paste off these holes, but a little solder may still run into them.
- **If a part will run hot,** ask your board manufacturer about filled vias. This matters most for the A6211GLJTR-T, A4988SETTR-T, ADL5380ACPZ-R7, IXDN609SI and TMC2208-LA-T, which have less paste than most.

### 🟠 May not fit or solder well

#### Too much solder paste under the chip

One large paste opening covered the whole center pad, or all of its bare area. Too much paste can make a chip float or tilt, and paste on an open via hole can run down it. The paste now has smaller openings that stay off the via holes. Pads are unchanged, except for the two parts in the next table.

| Part | Footprint | Paste now | Checked against |
|---|---|---|---|
| A4988SETTR-T | VFQFN-28-1EP_5x5mm_EP3.15x3.15mm | 4 openings, 48% of the pad | General rule |
| A6211GLJTR-T | SOIC-8-1EP_W3.9mm | 8 openings, 39% of the pad | General rule |
| ADL5380ACPZ-R7 | WQFN-24-1EP_4x4mm | 8 openings, 45% of the pad | General rule |
| ADXL326BCPZ-RL7 | LFQFN-16-1EP_4x4mm | 4 openings, 64% of the pad | General rule |
| ADXL335BCPZ-RL7 | LFQFN-16-1EP_4x4mm | 4 openings, 64% of the pad | General rule |
| ADXL337BCPZ-RL7 | LFQFN-16-1EP_3x3mm | 1 opening, 64% of the pad | General rule |
| ADXL377BCPZ-RL7 | LFQFN-16-1EP_3x3mm | 1 opening, 64% of the pad | General rule |
| ATWINC1500-MR210PB | WIFI_Module_ATWINC1500-MR210PB | 8 openings, 56% of the pad | General rule |
| CAP1188-1-CP-TR | TFQFN-24-1EP_4x4mm | 4 openings, 28% of the pad | SMSC CAP1188 datasheet, revision 1.32, page 87, option 1 |
| CC1101RGPR | QFN-20-1EP_4x4mm_RevA | 4 openings, 59% of the pad | TI drawing RGP0020H, 4226714/A. Moved outward 0.05 mm |
| CC1200RHBT | QFN-32-1EP_5x5mm | 4 openings, 71% of the pad | TI drawing 4223442/B. It shows 1.49 mm openings; ours are 1.45 mm |
| CC2541F256RHAR | VFQFN-40-1EP_6x6mm | 9 openings, 61% of the pad | TI drawing 4219055/B. Openings 0.09 mm smaller, to clear the vias |
| CC2650F128RGZT | QFN-48-1EP_7x7mm | 16 openings, 56% of the pad | TI drawing 4219044/D. Openings 0.10 mm smaller, to clear the vias |
| CC3200R1M2RGCR | VFQFN-64-1EP_9x9mm | 28 openings, 62% of the pad | General rule |
| CCS811B-JOPD500 | VOC_Sensor_LGA-10-1EP-2.7x4mm_CCS811B | 2 openings, 65% of the pad | General rule |
| CP2102-GMR | VFQFN-28-1EP_5x5mm | 9 openings, 63% of the pad | Silicon Labs CP2102 datasheet, revision 1.8, page 14 |
| CP2104-F03-GM | WQFN-24-1EP_4x4mm | 8 openings, 45% of the pad | Silicon Labs CP2104 datasheet, revision 1.2, page 11. It shows paste over the vias, so we split it |
| CSR1010A05-IQQM-R | UFQFN-32-1EP_5x5mm | 4 openings, 64% of the pad | General rule |
| DRV8825PWPR | TSSOP-28-1EP_W4.40mm | 6 openings, 70% of the pad | TI drawing 4223582/A. It shows paste over the vias, so we split it |
| DRV8833PWPR | TSSOP-16-1EP_W4.40mm | 3 openings, 63% of the pad | TI drawing 4224559/B. It shows paste over the vias, so we split it |
| DRV8837DSGR | WSON-8_2x2mm | 1 joined shape, 74% of the pad | TI drawing 4218900/E. It shows paste over the vias, so we split it |
| DRV8871DDA | PowerSOIC-8_W3.9mm | 2 openings, 57% of the pad | TI drawing 4214849/B. It shows paste over the vias, so we split it |
| DW1000-I-TR13 | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| FT230XQ-R | WQFN-16-1EP_4x4mm | 4 openings, 64% of the pad | General rule |
| FT232RQ-REEL | QFN-32-1EP_5x5mm | 4 openings, 71% of the pad | General rule. Uses the pattern of the TRF7970ARHBR, which shares this footprint |
| FT234XD-R | DFN-12-1EP_3x3mm | 2 openings, 65% of the pad | General rule |
| HPP845E031R4 | DFN-6_3x3mm_EP1 | 2 openings, 65% of the pad | General rule |
| HPP845E131R5 | 6-DFN_3x3mm | 2 openings, 65% of the pad | General rule |
| IXDN609SI | SOIC-8-1EP_W3.9mm | 8 openings, 39% of the pad | General rule |
| LP55231SQE/NOPB | WQFN-24-1EP_4x4mm | 8 openings, 45% of the pad | TI drawing 4222815/A. Our vias are in other places, so we split the paste to clear them |
| LT3652EMSE#PBF | MSOP-12-1EP_W3mm | 4 openings, 59% of the pad | General rule |
| LT3757EMSE#PBF | MSOP-10-1EP_W3mm | 1 joined shape, 64% of the pad | General rule |
| LTC2943IDD#PBF | WFDFN-8-1EP_3x3mm | 2 openings, 65% of the pad | General rule |
| LTC3588EMSE-1#PBF | MSOP-10-1EP_W3mm | 1 joined shape, 64% of the pad | General rule |
| LTC4020EUHF#PBF | WFQFN-38-1EP_5x7mm | 12 openings, 59% of the pad | General rule |
| MAX31865ATP+ | TQFN-20-1EP_5x5mm | 4 openings, 64% of the pad | General rule |
| MAX44009EDT+T | UDFN-6-1EP_2x2mm | 1 opening, 65% of the pad | General rule |
| MAX9744ETH+T | TQFN-44-1EP_7x7mm | 15 openings, 60% of the pad | General rule |
| MAX9814ETD+T | WFDFN-14-1EP_3x3mm | 2 openings, 65% of the pad | General rule |
| MAX98306ETD+T | WFDFN-14-1EP_3x3mm | 2 openings, 65% of the pad | General rule |
| MCP73871-2CCI/ML | QFN-20-1EP_4x4mm | 8 openings, 52% of the pad | General rule |
| MP4410GQ-Z | QFN-10-1EP_3x3mm | 2 openings, 65% of the pad | General rule |
| NRF24L01P-R7 | QFN-20-1EP_4x4mm_RevA | 4 openings, 59% of the pad | General rule. Uses the pattern of the CC1101RGPR, which shares this footprint |
| NRF24L01P-T | QFN-20-1EP_4x4mm_RevA | 4 openings, 59% of the pad | General rule. Uses the pattern of the CC1101RGPR, which shares this footprint |
| NRF51422-QFAC-R | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF51822-QFAA-R7 | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF51822-QFAA-T | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF51822-QFAB-R7 | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF51822-QFAC-R | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF51822-QFAC-R7 | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF52832-QFAA-R | QFN-48-1EP_6x6mm | 9 openings, 53% of the pad | General rule |
| NRF8001-R2Q32-T | QFN-32-1EP_5x5mm | 4 openings, 71% of the pad | General rule. Uses the pattern of the TRF7970ARHBR, which shares this footprint |
| OPT3001DNPT | UDFN-6-1EP_2x2mm_USON | 1 opening, 88% of the pad | TI drawing 4221434/C |
| PE42423MLBA-Z | VFQFN-16-1EP_3x3mm | 4 openings, 57% of the pad | General rule |
| SI4703-C19-GM | QFN-20-1EP_3x3mm | 1 opening, 73% of the pad | Silicon Labs Si4702/03-C19 datasheet, revision 1.1, page 42 |
| SX1272IMLTRT | VQFN-28-1EP_6x6mm | 15 openings, 61% of the pad | General rule |
| SX1276IMLTRT | VQFN-28-1EP_6x6mm | 15 openings, 61% of the pad | General rule |
| SX1509BIULTRT | UFQFN-28-1EP_4x4mm | 4 openings, 64% of the pad | General rule |
| TFP401APZP | HTQFP-100_14x14mm | 8 openings, 68% of the pad | TI drawing 4209826-5/C. It shows paste over the vias, so we split it |
| TLC5940PWPR | TSSOP-28-1EP_W4.40mm | 6 openings, 70% of the pad | General rule |
| TLC59711PWPR | TSSOP-20-1EP_W4.4mm | 4 openings, 58% of the pad | TI drawing 4207609-10/W. It shows paste over the vias, so we split it |
| TMC2208-LA-T | VFQFN-28-1EP_5x5mm_EP3.1x3.1mm | 12 openings, 42% of the pad | General rule |
| TPA2005D1DGNRQ1 | MSOP-8-1EP_W3mm | 2 openings, 71% of the pad | TI drawing 4218837/B. It shows paste over the vias, so we split it |
| TPA2016D2RTJR | WQFN-20-1EP_4x4mm | 4 openings, 73% of the pad | TI drawing 4219125/A. Openings 0.04 mm smaller and moved outward, to clear the vias |
| TPS40210DGQR | MSOP-10-1EP_W3mm_EP3.1x2.2mm_Mask2.22x1.83mm | 2 openings, 73% of the pad | TI drawing 4226759/A. It shows paste over the vias, so we split it |
| TPS51200DRCR | VSON-10-1EP_3x3mm | 4 openings, 61% of the pad | TI drawing 4218878/B. It shows paste over the vias, so we split it |
| TPS61200DRCR | VSON-10-1EP_3x3mm | 4 openings, 61% of the pad | TI drawing 4218878/B. It shows paste over the vias, so we split it |
| TRF7970ARHBR | QFN-32-1EP_5x5mm | 4 openings, 71% of the pad | TI drawing 4207808-2/V |
| WF111-E-V1 | WIFI_Module_WF111-E-V1 | 12 openings, 66% of the pad | Bluegiga WF111 datasheet, page 32. It asks for openings as large as the pad; we split them to clear the vias |
| WF121-A-V2 | WIFI_Module_WF121-A-V2 | 9 openings, 64% of the pad | Bluegiga WF121 datasheet, page 34. It asks for openings as large as the pad; we split them to clear the vias |

#### Vias removed from the center pad

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [OPT3001DNPT](pad-changes/v2.3.0/UDFN-6-1EP_2x2mm_USON.png) | UDFN-6-1EP_2x2mm_USON | 2 vias, with no room to keep paste off them | No vias | TI OPT3001 datasheet, page 33. It warns that vias can draw solder away |
| [PE42423MLBA-Z](pad-changes/v2.3.0/VFQFN-16-1EP_3x3mm.png) | VFQFN-16-1EP_3x3mm | 9 vias so close together that only 21% of the pad could have paste | 5 vias | Our choice. pSemi's test board has 9 vias |

#### Board edge line missing

The front of these parts hangs below the top of your board. If your board runs under it, the part does not fit flat. A "PCB Edge" line now shows where to end the board. It is a guide on screen and is not printed. Silkscreen marks past the line were removed. Pads and holes are unchanged.

Digi designed the XBee PRO modules to plug into sockets. A socket lifts the connector, so it may clear the board. Check the height of your socket.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| 142-0701-801 | RF_SMA_BoardEdge_142-0701-801 | No line to show where the board must end | Line at the front of the pads | Johnson SMA end launch catalog pages. Position: our choice, from the shape of the part |
| SJ1-3523N | Headphone_Jack_3.5mm_SJ1-3523N | No line to show where the board must end | Line at the front of the housing | Same Sky SJ1-352XN datasheet, 09/12/2024, page 2. Position: our choice |
| UP2-AH-1-TH | USB_Male_A_UP2-AH-1-TH | No line to show where the board must end. The outline was 0.3 mm too far forward | Line 0.5 mm behind the point where the shell drops. Outline moved back 0.3 mm | Same Sky UP2-AH-TH datasheet, 04/24/2025, page 2. Position of the line: our choice |
| XB2B-WFST-001 | XBEE_PRO-20_THT | No line to show where the board must end | Line 11.7 mm from the center of the footprint | Digi XBee/XBee-PRO S2C 802.15.4 user guide, page 34, and XBee 3 manual 90001543, revision S, page 22. Position: our choice |
| XBP24-DMSIT-250 | XBEE_PRO-20_THT | No line to show where the board must end | Line 11.7 mm from the center of the footprint | Digi XBee/XBee-PRO S2C 802.15.4 user guide, page 34, and XBee 3 manual 90001543, revision S, page 22. Position: our choice |
| XBP24CZ7SIT-004 | XBEE_PRO-20_THT | No line to show where the board must end | Line 11.7 mm from the center of the footprint | Digi XBee/XBee-PRO S2C 802.15.4 user guide, page 34, and XBee 3 manual 90001543, revision S, page 22. Position: our choice |
| XBP9B-DMST-002 | XBEE_PRO-20_THT | No line to show where the board must end | Line 11.7 mm from the center of the footprint | Digi XBee/XBee-PRO S2C 802.15.4 user guide, page 34, and XBee 3 manual 90001543, revision S, page 22. Position: our choice |
| XBP9B-DMSTB002 | XBEE_PRO-20_THT | No line to show where the board must end | Line 11.7 mm from the center of the footprint | Digi XBee/XBee-PRO S2C 802.15.4 user guide, page 34, and XBee 3 manual 90001543, revision S, page 22. Position: our choice |

### 🟡 Minor

#### Pads that did not match the manufacturer's drawing

The old pads work. The new ones are longer, so they cover the whole foot of every lead.

| Part | Footprint | Before | Now | Checked against |
|---|---|---|---|---|
| [IR2110STRPBF](pad-changes/v2.3.0/SOIC-16_W7.5mm.png) | SOIC-16_W7.5mm | 0.70 × 1.70 mm pads | 0.53 × 1.98 mm pads | Maxim land pattern 90-0107, revision D. The IR2110 datasheet gives no pads; its leads are the same size |

#### Silkscreen lines on or too close to pads

Pads are unchanged. Lines now stay about 0.1 mm or more from the pads and follow the edge of the part. Pin 1 and cathode marks are still there; some moved.

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| 0734120114 | Molex_734120114_UMC_RF_CONN_Vertical | Lines cut back from the pads | 3D model and part outline |
| 10103594-0001LF | USB_Micro_B_Female_10103594-0001LF | Pin 1 mark moved from the pad to above it | 3D model and part outline |
| 151033RS03000 | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| 1825910-6 | Switch_Tactile_THT_6x6mm | Body outline was 6.5 mm in one direction; now 6 mm | TE drawing C-1825910, revision D |
| 1825910-7 | Switch_Tactile_THT_6x6mm | Body outline was 6.5 mm in one direction; now 6 mm | TE drawing C-1825910, revision D |
| 1N4148W-7-F | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| 1N4148W-TP | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| 1N5819HW-7-F | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| 2001-1-2-21-00-BK | HDMI_Mini_Female_2001-1-2-21-00-BK | Lines cut back from the pads | 3D model and part outline |
| 82103C | 1210 | Lines cut back from the pads | 3D model and part outline |
| 82473C | 1210 | Lines cut back from the pads | 3D model and part outline |
| BS-7 | Battery_Holder_Coin_2032_BS-7 | Lines cut back from the pads | 3D model and part outline |
| CC2541F256RHAR | VFQFN-40-1EP_6x6mm | Lines cut back from the pads. Pin 1 mark moved above pad 1 | 3D model and part outline |
| CC2650F128RGZT | QFN-48-1EP_7x7mm | Outline moved off the pads. Pin 1 mark moved off pad 1 | 3D model and part outline |
| E8124-015-01 | USB-C_Female_E8124-015-01 | Lines cut back from the pads | 3D model and part outline |
| FT230XS-R | SSOP-16_W3.90mm | Lines moved clear of the pads. A longer line marks pin 1 | 3D model and part outline |
| FT230XS-U | SSOP-16_W3.90mm | Lines moved clear of the pads. A longer line marks pin 1 | 3D model and part outline |
| HIH6130-021-001 | Humidity_HIH61xx | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |
| LTL1CHKFKNN | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| LTL1CHKYKNN | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| LTR-4206E | LED_3mm_Radial_Black | Curved lines cut back from the pads | 3D model and part outline |
| MAG3110FCR1 | DFN-10_2x2mm | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |
| MBR0520LT1G | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| MBR0540T1G | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| MMA8652FCR1 | DFN-10_2x2mm | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |
| MMA8653FCR1 | DFN-10_2x2mm | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |
| MMSZ5231B-7-F | SOD-123 | Cathode bar moved from the pad to just outside it, so you can see it after soldering | 3D model and part outline |
| MP4410GQ-Z | QFN-10-1EP_3x3mm | Outline moved in to the real edge of the part. A cut corner marks pin 1 | 3D model and part outline |
| MT7403A-UR-A | LED_3mm_Radial_Red | Curved lines cut back from the pads | 3D model and part outline |
| QRE1113 | Reflective_Sensor_QRE1113 | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |
| RN4677-V/RM100 | Bluetooth_Module_RN4677-VRM100 | Lines cut back from the pads | 3D model and part outline |
| RN52-I/RM | Bluetooth_Module_RN52-IRM | Lines cut back from the pads | 3D model and part outline |
| TSL235R-LF | Light_to_Freq_TSL235R-LF | Lines cut back from the pads | 3D model and part outline |
| WP710A10CGCK | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| WP710A10QBC/D | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| WP710A10SRC/E | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| WP710A10SYCK | LED_3mm_Radial | Curved lines cut back from the pads | 3D model and part outline |
| XLH736022.579200I | Oscillator_XLH736022.579200I | Lines cut back from the pads. Pin 1 mark moved beside pad 1 | 3D model and part outline |

#### Vias not clearly marked as covered

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| TFP401APZP | HTQFP-100_14x14mm | The 81 vias had a solder mask opening set to zero. Now they have none, so they are covered outside the bare pad | Our choice |

#### 3D models corrected

Pads and holes are unchanged.

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| AU-Y1006-3 | USB_A_Female_AU-Y1006-3 | The back of the shell no longer cuts into the board | Assmann ASS 5775 CO, rev 04 |
| CX70M-24P1 | USB-C_Female_CX70M-24P1 | Side tabs narrower, and now resting on the board | Hirose CX Series catalog, page 5. Tab width estimated |
| E8124-015-01 | USB-C_Female_E8124-015-01 | One plastic peg was too thick | Pulse CE8124-015-01, rev D |
| RB1-125BAG1A | RJ45_Female_RB1-125BAG1A | Shield tabs moved 1.2 mm, to the middle of their holes | UDE drawing RB1-125BAG1A, rev XA, page 2 |
| SJ1-3523N | Headphone_Jack_3.5mm_SJ1-3523N | Housing changed from gray to black | Same Sky SJ1-352XN datasheet, 09/12/2024, page 2 |
| UP2-AH-1-TH | USB_Male_A_UP2-AH-1-TH | Shell moved back 0.3 mm | Same Sky UP2-AH-TH datasheet, 04/24/2025, page 2 |
| XLH536025.000000I | Oscillator_XLH536025.000000I | The model is now 1.2 mm tall instead of 1.0 mm | Renesas XL datasheet, March 2, 2022, page 1 |

#### Pin names misspelled

Only the names changed. The connections were right.

| Part | Pin | Before | Now | Checked against |
|---|---|---|---|---|
| MPL3115A2 | 7 | SDL | SDA | ST DS15212, revision 1. Its pin table also prints SDL; the rest of the sheet says SDA |
| MPL3115A2R1 | 7 | SDL | SDA | ST DS15212, revision 1. Its pin table also prints SDL; the rest of the sheet says SDA |
| RN4677-V/RM100 | 11 | PO4 (letter O) | P04 (zero) | Microchip DS50002519G, for the RN4678, which has the same pins |

#### Search words missing

107 older symbols had no search words in their KiCad 10 files, so KiCad could not find them by DigiKey part number. The words were lost when the files were converted. They are back.

#### Second copies of the symbols

71 symbol files in `src/Source_Symbols` were out of date. They now match the main symbols. KiCad does not use these files.

### Added

#### Replacements for older parts

28 parts that are no longer made, or not recommended for new designs, now name a newer part. In KiCad you see it in two places:

- **On the old part:** the description and a new "Replacement" field name the newer part.
- **On the new part:** a new "Replaces" field names the old part. If you search for the old part number, both parts show up.

**Compare the ratings in both datasheets before you swap a part.** A replacement with the same footprint and pins can still have different limits.

| Old part | Replacement | Fit | What to know | Why we name it |
|---|---|---|---|---|
| AD595AQ | AD8495ARMZ | Different design | Gives 5 mV per degree C instead of 10 mV, so the circuit or software must change | The manufacturer names it |
| ADXL337BCPZ-RL7 | ADXL335BCPZ-RL7 | Different pins | Same 3 g range, but a 4 x 4 mm package instead of 3 x 3 mm | The manufacturer names it |
| IRLML2402TRPBF | IRLML6344TRPBF | Same footprint and pins | Higher ratings: 30 V, 5 A | Our choice. We compared the main ratings |
| IRLML2502TRPBF | IRLML6344TRPBF | Same footprint and pins | Higher ratings: 30 V, 5 A | Our choice. We compared the main ratings |
| IRLML6401TRPBF | AO3401A | Same footprint and pins | Needs 2.5 V at the gate; the old part also works at 1.8 V | Our choice. We compared the main ratings |
| IRLML6402TRPBF | AO3401A | Same footprint and pins | Higher ratings: 30 V, 4 A | Our choice. We compared the main ratings |
| LIS3DSHTR | LIS2HH12TR | Different design | 8 g at most instead of 16 g. Smaller package, other pins and software | The manufacturer names it |
| LM317T (onsemi) | LM317TG | Same footprint and pins |  | The manufacturer's current version of the same part |
| LM324N (onsemi) | LM324AN | Same footprint and pins | From TI. Use it at up to 30 V instead of 32 V | Our choice. We compared the main ratings |
| LM339N (onsemi) | LM339AN | Same footprint and pins | From TI. Use it at up to 30 V instead of 36 V | Our choice. We compared the main ratings |
| LM358N | LM358P | Same footprint and pins | From TI. Use it at up to 30 V instead of 32 V | Our choice. We compared the main ratings |
| MMBT2222A | MMBT2222ALT1G | Same footprint and pins | 0.6 A continuous instead of 1 A | The manufacturer's current version of the same part |
| MMBT2907A | MMBT2907ALT1G | Same footprint and pins | 0.6 A continuous instead of 0.8 A | The manufacturer's current version of the same part |
| MMBT3904 | MMBT3904LT1G | Same footprint and pins |  | The manufacturer's current version of the same part |
| MMBT3906 | MMBT3906LT1G | Same footprint and pins |  | The manufacturer's current version of the same part |
| MMBT4401 | MMBT4401LT1G | Same footprint and pins |  | The manufacturer's current version of the same part |
| MMBT4403 | MMBT4403LT1G | Same footprint and pins |  | The manufacturer's current version of the same part |
| MMBTA06 | MMBTA06LT1G | Same footprint and pins |  | The manufacturer's current version of the same part |
| MRF24WG0MA-I/RM | ATWINC1500-MR210PB | Different design | New pins and software | The manufacturer names it |
| NRF51422-QFAC-R | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-CFAC-R | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-QFAA-R7 | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-QFAA-T | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-QFAB-R7 | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-QFAC-R | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| NRF51822-QFAC-R7 | NRF52832-QFAA-R | Different design | New design and new firmware. 512 KB flash | Our choice. We compared the main ratings |
| TIP120 (onsemi) | TIP120G | Same footprint and pins |  | The manufacturer's current version of the same part |
| UX60-MB-5ST | UJ2-MBH-1-SMT-TR | Same pins, different footprint | Works down to -20 C instead of -30 C. Other pads and holes | Our choice. We compared the main ratings |

---

## v2.2.1-HE.1

Compared with v2.2.0-HE.1.

This version fixes five parts whose pads were too close together to separate two voltages. Nothing else has changed in the symbols and footprints.

**Check your board if you used an ACS712, ISO1540DR or ILD207T.** If it separates a high voltage, measure the gap between the two rows of pads before you use the board. To bring in the fix, update the symbol first, because it points to a new footprint.

### 🟠 May not fit or solder well

#### Pads too close together to separate two voltages

These parts keep a high voltage apart from a low one. They shared a footprint with ordinary chips, which leaves less space than the manufacturer asks for. They now have their own footprints. Top copper is not allowed between the two rows of pads, which is our choice. Keep copper on the two sides apart on the other layers too.

Click a part number for a picture: red is v2.2.0-HE.1, green is the layout now.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [ACS712ELCTR-05B-T](pad-changes/v2.2.1/SOIC-8_W3.9mm_Gap4.2mm.png) | SOIC-8_W3.9mm_Gap4.2mm | Rows of pads 2.9 mm apart | 4.2 mm apart | Allegro ACS712 datasheet, revision 22, page 15, shows 3.85 mm. We use the pads Allegro gives for the newer ACS724 (ACS724-DS, revision 25, page 24) |
| [ACS712ELCTR-20A-T](pad-changes/v2.2.1/SOIC-8_W3.9mm_Gap4.2mm.png) | SOIC-8_W3.9mm_Gap4.2mm | Rows of pads 2.9 mm apart | 4.2 mm apart | Allegro ACS712 datasheet, revision 22, page 15, shows 3.85 mm. We use the pads Allegro gives for the newer ACS724 (ACS724-DS, revision 25, page 24) |
| [ACS712ELCTR-30A-T](pad-changes/v2.2.1/SOIC-8_W3.9mm_Gap4.2mm.png) | SOIC-8_W3.9mm_Gap4.2mm | Rows of pads 2.9 mm apart | 4.2 mm apart | Allegro ACS712 datasheet, revision 22, page 15, shows 3.85 mm. We use the pads Allegro gives for the newer ACS724 (ACS724-DS, revision 25, page 24) |
| [ILD207T](pad-changes/v2.2.1/SOIC-8_5.84x3.91mm_Gap4.32mm.png) | SOIC-8_5.84x3.91mm_Gap4.32mm | Rows of pads 2.9 mm apart, and the body outline was 4.9 mm long instead of 5.84 mm | 4.32 mm apart, longer outline | Vishay 83647, revision 2.3, page 6 |
| [ISO1540DR](pad-changes/v2.2.1/SOIC-8_W3.9mm_Gap4.2mm.png) | SOIC-8_W3.9mm_Gap4.2mm | Rows of pads 2.9 mm apart | 4.2 mm apart | TI ISO1540 datasheet, pages 8 and 34. TI's example shows 3.85 mm, but its text asks for more than 4 mm |

### Added

#### New footprints

Both have a 3D model. We drew the one for the ILD207T from Vishay's drawing. It is simplified.

| Part | Footprint |
|---|---|
| ACS712ELCTR-05B-T | SOIC-8_W3.9mm_Gap4.2mm |
| ACS712ELCTR-20A-T | SOIC-8_W3.9mm_Gap4.2mm |
| ACS712ELCTR-30A-T | SOIC-8_W3.9mm_Gap4.2mm |
| ILD207T | SOIC-8_5.84x3.91mm_Gap4.32mm |
| ISO1540DR | SOIC-8_W3.9mm_Gap4.2mm |

---

## v2.2.0-HE.1

Compared with v2.1.0-HE.1.

This version is about the copper on your board. We checked the vias, ground pads and no-copper areas for high-power parts, radio parts, sensors and processors. We also compared the pads with the manufacturers' drawings, or with KiCad's own footprints when the manufacturer gives no pad layout, and corrected the ones that were wrong.

For 30 of the 502 footprints we had no usable drawing. They are listed under "Not checked" below.

In the "Checked against" column:

- **Our choice** means the manufacturer gives no size or position, so we chose it.
- **KiCad:** means the manufacturer gives only the chip's own size, so we used the pad sizes from that KiCad footprint.

If a part number is a link, the pads or vias changed. The link opens a picture: red is v2.1.0-HE.1, green is the layout now, and dashed lines are holes.

Check your board if you used one of these:

- **WT12-A-AI5:** the antenna pad and a ground pad were swapped. See "Footprints with wrong pin numbers".
- **RB1-125BAG1A:** the shield holes were in the wrong place. See "Part could not be fitted".
- **MPU-9250 or MPU-6050:** do not solder the center of the chip. When you update the MPU-9250, its center pin disappears from your schematic. Remove any wire that was connected to it.
- **A sensor or radio module listed under "No-copper areas missing" or "too small":** check that there are no traces or vias in the area.

**Before you order a board:**

- **Set the smallest hole to 0.2 mm.** Many vias in these footprints have 0.2 mm holes. In KiCad, go to *File → Board Setup → Design Rules → Constraints* and set the minimum through hole to 0.2 mm. Check that your board manufacturer can drill them.
- **Ask your board manufacturer to fill or cover the vias under solder paste.** Otherwise solder can run down the holes.
- **Run the rules check again.** KiCad may show new warnings after you update, because it now knows where copper should not go.

### 🔴 Could ruin a board

#### Footprints with wrong pin numbers

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| WT12-A-AI5 | Bluetooth_Module_WT12-A-AI5 | Pads 29 and 30 were swapped, so the antenna signal went to a ground pad | Pad 30 is the antenna signal, pad 29 is ground | Bluegiga WT12 datasheet, version 3.1, pages 17 and 45 |

#### Part could not be fitted

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [RB1-125BAG1A](pad-changes/v2.2.0/RJ45_Female_RB1-125BAG1A.png) | RJ45_Female_RB1-125BAG1A | The two shield holes were 1.2 mm out of position, and 1.5 mm wide | Holes moved 1.2 mm and now 1.6 mm wide | UDE drawing RB1-125BAG1A, rev XA, page 2 |

### 🟠 May not fit or solder well

#### Pads or holes out of position, or the wrong size

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [2000-1-2-41-00-BK](pad-changes/v2.2.0/HDMI_A_Female_2000-1-2-41-00-BK.png) | HDMI_A_Female_2000-1-2-41-00-BK | The two locating holes were plated but had no copper ring | Plain holes, 1.3 mm | CnC Tech drawing 2000-1-2-41-00-BK, rev A1 |
| [5747840-3](pad-changes/v2.2.0/DSUB-9_Jack_5747840-3.png) | DSUB-9_Jack_5747840-3 | Copper ring around the two shell holes only 0.17 mm wide | Ring 0.42 mm wide | **Manufacturer's drawing not seen.** Ring size: our choice |
| [73725-0110BLF](pad-changes/v2.2.0/USB_A_Female_Vertical_RA_73725-0110BLF.png) | USB_A_Female_Vertical_RA_73725-0110BLF | Pin pads only 0.08 mm apart | Pads 1.92 → 1.6 mm | Amphenol drawing 73725, rev AM, hole sizes only. Pad size: our choice |
| [74320-9010](pad-changes/v2.2.0/DVI_Female_74320-9010.png) | DVI_Female_74320-9010 | Thin copper ring on pads C1 to C5 | Pads 1.0 → 1.1 mm | Molex SD-74320-026, hole sizes only. Pad size: our choice |
| [CC3200R1M2RGCR](pad-changes/v2.2.0/VFQFN-64-1EP_9x9mm.png) | VFQFN-64-1EP_9x9mm | Pin pads too wide, leaving little room between them. No vias | Pin pads 0.35 → 0.25 mm wide, and 36 vias | KiCad: <code>QFN-64-1EP_9x9mm_<br>P0.5mm_EP6x6mm</code> for the pin pads. TI CC3200 datasheet, SWAS032F, page 72 asks for vias. Positions: our choice |
| [CSR1010A05-IQQM-R](pad-changes/v2.2.0/UFQFN-32-1EP_5x5mm.png) | UFQFN-32-1EP_5x5mm | Pin pads too wide, leaving little room between them | Pin pads 0.325 → 0.25 mm wide | KiCad: <code>QFN-32-1EP_5x5mm_<br>P0.5mm_EP3.3x3.3mm</code> |
| [DX07S024WJ3R400](pad-changes/v2.2.0/USB-C_Female_Vert_DX07S024WJ3R400.png) | USB-C_Female_Vert_DX07S024WJ3R400 | Signal pads too short | Pads 1.15 → 1.3 mm long | JAE DX07 Series product information v3.0, page 11 |
| [E8199-001-01](pad-changes/v2.2.0/USB_A_Female_E8199-001-01.png) | USB_A_Female_E8199-001-01 | Pin pads too close together | Pads 1.7 → 1.4 mm | **No manufacturer's drawing found.** Pad size: our choice |
| [LIS2DHTR](pad-changes/v2.2.0/LGA-14_2x2mm.png) | LGA-14_2x2mm | Pads only 0.05 mm apart | Pads 0.3 → 0.2 mm wide | KiCad: <code>LGA-14_2x2mm_<br>P0.35mm_<br>LayoutBorder3x4y</code> |
| [LPS25HBTR](pad-changes/v2.2.0/LLGA-10_2.5x2.5mm_LPS25HB.png) | LLGA-10_2.5x2.5mm_LPS25HB | Pads of three different sizes, some too close together | All pads 0.4 × 0.55 mm | KiCad: <code>ST_HLGA-10_2.5x2.5mm_<br>P0.6mm_<br>LayoutBorder3x2y</code> |
| [LSM6DS3TR](pad-changes/v2.2.0/LGA-14L_2.5x3mm__LSM6DS3.png) | LGA-14L_2.5x3mm__LSM6DS3 | Pads too large and too close together | Pads 0.35 × 0.625 mm | KiCad: <code>LGA-14_3x2.5mm_<br>P0.5mm_<br>LayoutBorder3x4y</code> |
| [LT3757EMSE#PBF](pad-changes/v2.2.0/MSOP-10-1EP_W3mm.png) | MSOP-10-1EP_W3mm | Center pad 0.5 mm too long, and pin pads too long. Shared with a different-size part | Center pad 1.88 × 1.68 mm, pin pads 0.3 × 0.889 mm, 4 vias | Analog Devices LT3757 datasheet, Rev. H, drawing 05-08-1664. Page 26 asks for vias. Positions: our choice |
| [LTC3588EMSE-1#PBF](pad-changes/v2.2.0/MSOP-10-1EP_W3mm.png) | MSOP-10-1EP_W3mm | Center pad 0.5 mm too long, and pin pads too long. Shared with a different-size part | Center pad 1.88 × 1.68 mm, pin pads 0.3 × 0.889 mm, 4 vias | Linear Technology LTC3588-1 datasheet, Rev C, drawing 05-08-1664. Page 7 asks for vias. Positions: our choice |
| [MRF24WG0MA-I/RM](pad-changes/v2.2.0/WiFi_Module_MRF24WG0MA.png) | WiFi_Module_MRF24WG0MA | Both pad rows 0.23 mm too far out | Both rows moved in 0.23 mm | Microchip DS70686B, page 9 |
| [SFH 2701](pad-changes/v2.2.0/Photodiode_1206.png) | Photodiode_1206 | Pads 1.8 mm tall and 0.1 mm too far out | Pads 1.5 × 1.5 mm, moved in 0.1 mm | Osram SFH 2701 datasheet, version 1.2, page 6 |
| [SIT1533AI-H4-DCC-32.768E](pad-changes/v2.2.0/Oscillator_MEMS_SIT1533AI-H4-DCC-32.768E.png) | Oscillator_MEMS_SIT1533AI-H4-DCC-32.768E | The two end pads were 0.1 mm too close to the middle | End pads moved out 0.1 mm | SiTime SiT1533 datasheet, Rev 1.4, page 10 |
| [UE27AC54100](pad-changes/v2.2.0/USB_A_Female_UE27AC54100.png) | USB_A_Female_UE27AC54100 | Middle pin pads only 0.1 mm apart | Pads 1.9 → 1.6 mm | Amphenol drawing P-UE27-ACX4-X0X, rev H, hole sizes only. Pad size: our choice |
| [UP2-AH-1-TH](pad-changes/v2.2.0/USB_Male_A_UP2-AH-1-TH.png) | USB_Male_A_UP2-AH-1-TH | Post holes 1.2 mm; slots 2.5 mm long and 0.3 mm out of position | Post holes 1.0 mm; slots 2.2 mm long and moved 0.3 mm | Same Sky UP2-AH-TH datasheet, 04/24/2025, page 2 |
| [UX60-MB-5ST](pad-changes/v2.2.0/USB_Mini_B_Female_UX60-MB-5ST.png) | USB_Mini_B_Female_UX60-MB-5ST | Signal pads too short. The two post holes were plated, with copper around them | Signal pads 1.25 → 2 mm long, shell pads 2 → 2.2 mm, and plain post holes | Hirose UX series datasheet, 2002.11, page 4 |

#### Parts that needed their own footprint

These parts shared a footprint with parts of a different size. Each now has a new footprint that fits it. Update the symbol first, because it points to the new footprint.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [A4988SETTR-T](pad-changes/v2.2.0/VFQFN-28-1EP_5x5mm_EP3.15x3.15mm.png) | VFQFN-28-1EP_5x5mm_EP3.15x3.15mm | Shared a footprint with two other chips. Center pad too large, pin pads too short, no vias | Center pad 3.15 × 3.15 mm, pin pads 0.3 × 1.15 mm, 9 vias | Allegro A4988 datasheet, Rev. 8, pages 12 and 19 |
| [TMC2208-LA-T](pad-changes/v2.2.0/VFQFN-28-1EP_5x5mm_EP3.1x3.1mm.png) | VFQFN-28-1EP_5x5mm_EP3.1x3.1mm | Shared a footprint with two other chips. Center pad too large, no vias | Center pad 3.1 × 3.1 mm, 12 vias | Trinamic TMC2208 datasheet, rev. 1.14, pages 74, 75 and 77. The via layout is the manufacturer's example |
| [TPS40210DGQR](pad-changes/v2.2.0/MSOP-10-1EP_W3mm_EP3.1x2.2mm_Mask2.22x1.83mm.png) | MSOP-10-1EP_W3mm_EP3.1x2.2mm_Mask2.22x1.83mm | Shared a footprint with two parts of a different size. No vias | Solder area 2.22 × 1.83 mm on 3.1 × 2.2 mm of copper, 6 vias | TI TPS40210 datasheet, SLUS772G, page 43 |

#### Center pad that should not be soldered

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [MPU-9250](pad-changes/v2.2.0/QFN-24-1EP_3x3mm.png) | QFN-24-1EP_3x3mm | The center was a pad to solder. The manufacturer says not to solder it | No center pad. The symbol no longer has pin 25 | InvenSense AN-000016, revision 1.0, page 9 |

#### Solder paste

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| TMP006AIYZFR | DSBGA-8_1.6x1.6mm | Solder paste on the copper under the sensing area, which nothing should touch | No paste there. The copper stays | TI TMP006 layout guide, SBOU108, page 18. No paste: our choice |

#### Vias without enough copper around the hole

These vias carry heat or ground current from the center pad to the other side of the board. They had almost no copper around the hole, so a board manufacturer could reject them or make them badly. Every via now has 0.5 mm of copper across.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| [CAP1188-1-CP-TR](pad-changes/v2.2.0/TFQFN-24-1EP_4x4mm.png) | TFQFN-24-1EP_4x4mm | 9 vias without a copper ring | 9 vias, in the same places | SMSC CAP1188 datasheet, revision 1.32, page 13 |
| [CC1200RHBT](pad-changes/v2.2.0/QFN-32-1EP_5x5mm.png) | QFN-32-1EP_5x5mm | 9 vias without a copper ring | 5 vias | TI CC1200 datasheet, SWRS123D, page 33 |
| [CC2650F128RGZT](pad-changes/v2.2.0/QFN-48-1EP_7x7mm.png) | QFN-48-1EP_7x7mm | 25 vias without a copper ring, and off center | 21 vias, centered | TI CC2650 datasheet, SWRS158B, page 58 |
| [DRV8825PWPR](pad-changes/v2.2.0/TSSOP-28-1EP_W4.40mm.png) | TSSOP-28-1EP_W4.40mm | 21 vias without a copper ring | 21 vias, in the same places | Positions not changed. TI's two package versions have different via layouts (DRV8825 datasheet, SLVSA73F) |
| [DRV8833PWPR](pad-changes/v2.2.0/TSSOP-16-1EP_W4.40mm.png) | TSSOP-16-1EP_W4.40mm | 6 vias with a ring of only 0.025 mm | 12 vias | TI DRV8833 datasheet, SLVSAR1E, page 27 |
| [DRV8837DSGR](pad-changes/v2.2.0/WSON-8_2x2mm.png) | WSON-8_2x2mm | 2 vias without a copper ring, not where the manufacturer shows them | 2 vias, 1.1 mm apart | TI DRV8837 datasheet, SLVSBA4F, drawing DSG0008A |
| [DRV8871DDA](pad-changes/v2.2.0/PowerSOIC-8_W3.9mm.png) | PowerSOIC-8_W3.9mm | 6 vias with a ring of only 0.025 mm | 6 vias, in the same places | TI DRV8871 datasheet, SLVSCY9B, page 25 |
| [FT232RQ-REEL](pad-changes/v2.2.0/QFN-32-1EP_5x5mm.png) | QFN-32-1EP_5x5mm | 9 vias without a copper ring | 5 vias | Based on the CC1200 (shared footprint). No via layout found for this part |
| [NRF8001-R2Q32-T](pad-changes/v2.2.0/QFN-32-1EP_5x5mm.png) | QFN-32-1EP_5x5mm | 9 vias without a copper ring | 5 vias | Based on the CC1200 (shared footprint). No via layout found for this part |
| [OPT3001DNPT](pad-changes/v2.2.0/UDFN-6-1EP_2x2mm_USON.png) | UDFN-6-1EP_2x2mm_USON | 2 vias without a copper ring | 2 vias, in the same places | TI OPT3001 datasheet, SBOS681C, page 42 |
| [TLC5940PWPR](pad-changes/v2.2.0/TSSOP-28-1EP_W4.40mm.png) | TSSOP-28-1EP_W4.40mm | 21 vias without a copper ring | 21 vias, in the same places | Positions not changed. TI's TLC5940 datasheet, SLVS515D, was not checked for a via layout |
| [TLC59711PWPR](pad-changes/v2.2.0/TSSOP-20-1EP_W4.4mm.png) | TSSOP-20-1EP_W4.4mm | 15 vias without a copper ring | 15 vias, in the same places | TI TLC59711 datasheet, SBVS181A, page 38 |
| [TPA2005D1DGNRQ1](pad-changes/v2.2.0/MSOP-8-1EP_W3mm.png) | MSOP-8-1EP_W3mm | 5 vias without a copper ring, and no extra copper around the center pad | 6 vias on 3 × 2 mm of copper | TI TPA2005D1 datasheet, SLOS474E, page 36 |
| [TPA2016D2RTJR](pad-changes/v2.2.0/WQFN-20-1EP_4x4mm.png) | WQFN-20-1EP_4x4mm | 9 vias without a copper ring | 5 vias | TI TPA2016D2 datasheet, SLOS524E, page 48 |
| [TPS51200DRCR](pad-changes/v2.2.0/VSON-10-1EP_3x3mm.png) | VSON-10-1EP_3x3mm | 5 vias without a copper ring | 4 vias | TI TPS51200 datasheet, SLUS812E, page 38 |
| [TPS61200DRCR](pad-changes/v2.2.0/VSON-10-1EP_3x3mm.png) | VSON-10-1EP_3x3mm | 5 vias without a copper ring | 4 vias | TI TPS61200 datasheet, SLVS577E, page 29 |
| [TRF7970ARHBR](pad-changes/v2.2.0/QFN-32-1EP_5x5mm.png) | QFN-32-1EP_5x5mm | 9 vias without a copper ring | 5 vias | Based on the CC1200 (shared footprint). No via layout found for this part |

#### No-copper areas missing: sensors

Copper under these sensors can press on them or disturb the reading. KiCad now keeps copper fills and vias out of the area, and warns you about traces there.

| Part | Footprint | What is kept clear now | Checked against |
|---|---|---|---|
| 110-202 | Gas_Sensor_110-202 | No top copper in the ring under the sensor | SPEC Sensors 110-202 datasheet, page 9. Layer: our choice |
| BMI160 | BMI160 | No vias under the sensor. No copper on the top layer between the pads | Based on Bosch's rule for the BMI2, BMI3 and BMI4 (BST-MIS-HS001-09, pages 17 and 19). The BMI160 sheet gives none |
| BNO055 | LGA-28_5.2x3.8mm_BNO0055 | No copper on the top layer between the pads | Bosch BST-BNO055-HS000-00, revision 1.0, page 20 |
| H3LIS331DLTR | TFLGA-16_3x3mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| IAQ-CORE P | Air_Quality_Module_IAQ-CORE_P | No copper on any layer between the pad rows | ams iAQ-core datasheet, v1-00, page 13 |
| LIS2DH12TR | VFLGA-12_2x2mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| [LIS2DHTR](pad-changes/v2.2.0/LGA-14_2x2mm.png) | LGA-14_2x2mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LIS2HH12TR | VFLGA-12_2x2mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LIS331DLHTR | VFLGA-16_3x3mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LIS3DHTR | VFLGA-16_3x3mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LIS3DSHTR | VFLGA-16_3x3mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LIS3MDLTR | VFLGA-12_2x2mm | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| [LPS25HBTR](pad-changes/v2.2.0/LLGA-10_2.5x2.5mm_LPS25HB.png) | LLGA-10_2.5x2.5mm_LPS25HB | No vias under the sensor. No copper on the top layer between the pads | ST TN1383, Rev 1, page 8 |
| LSM303CTR | LGA-12_9x9mm_LSM303C | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| [LSM6DS3TR](pad-changes/v2.2.0/LGA-14L_2.5x3mm__LSM6DS3.png) | LGA-14L_2.5x3mm__LSM6DS3 | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| LSM9DS1TR | LGA-24_3x3.5mm_LSM9DS1 | No vias under the sensor. No copper on the top layer between the pads | ST TN0018, Rev 7, pages 2 and 3; ST TN1383, Rev 1, page 8 |
| MAG3110FCR1 | DFN-10_2x2mm | No top copper between the pads, and no vias within 2 mm of the pads | Freescale MAG3110 datasheet, Rev. 9.2, page 24 |
| MMA7660FCR1 | DFN-10_3x3mm | No top copper between the pads, and no vias within 2 mm of the pads | Freescale MMA7660FC datasheet, Rev. 8, page 25 |
| MMA8451QR1 | VQFN-16_3x3mm | No top copper between the pads, and no vias within 5 mm of the pads | Freescale AN4077, Rev. 2, page 7 |
| MMA8451QT | VQFN-16_3x3mm | No top copper between the pads, and no vias within 5 mm of the pads | Freescale AN4077, Rev. 2, page 7 |
| MMA8452QR1 | VQFN-16_3x3mm | No top copper between the pads, and no vias within 5 mm of the pads | Freescale AN4077, Rev. 2, page 7 |
| MMA8452QT | VQFN-16_3x3mm | No top copper between the pads, and no vias within 5 mm of the pads | Freescale AN4077, Rev. 2, page 7 |
| MMA8652FCR1 | DFN-10_2x2mm | No top copper between the pads, and no vias within 2 mm of the pads | Freescale MMA8652FC datasheet, Rev. 3.3, page 58 |
| MMA8653FCR1 | DFN-10_2x2mm | No top copper between the pads, and no vias within 2 mm of the pads | Based on the MMA8652 rule (Freescale MMA8652FC datasheet, Rev. 3.3, page 58); this part's own sheet was not checked |
| MPU-6050 | QFN-24-1EP_4x4mm | No vias and no top copper under the center. Do not solder the center | InvenSense PS-MPU-6000A-00, revision 3.2, page 47; InvenSense AN-000016, revision 1.0, page 9 |
| [MPU-9250](pad-changes/v2.2.0/QFN-24-1EP_3x3mm.png) | QFN-24-1EP_3x3mm | No vias and no top copper under the center | InvenSense AN-000016, revision 1.0, page 9 |
| MS560702BA03-50 | SMD-8_5x3mm | No copper on the top layer between the pads | Measurement Specialties MS5607-02BA03 datasheet, 06/2017, page 16 |
| SHT15 | Humidity_SHT15 | No top copper under the sensor. There is room for traces to reach the pads from outside | Sensirion SHT1x datasheet, version 5, page 3. Layer: our choice |

#### No-copper areas missing or too small: radio modules

Pin 36 on the two RN42 modules is the metal shield. The manufacturer does not want traces or vias under the shield pads, so leave pin 36 unconnected. If you already connected it, KiCad will show errors: remove the connection in your schematic. The module gets its ground from pins 1, 12, 28 and 29.

| Part | Footprint | What is kept clear now | Checked against |
|---|---|---|---|
| [ATWINC1500-MR210PB](pad-changes/v2.2.0/WIFI_Module_ATWINC1500-MR210PB.png) | WIFI_Module_ATWINC1500-MR210PB | No top-layer traces under the module. Ground fill and vias are allowed | Microchip DS70005304F, pages 35 and 36 |
| BC118_1103394 | Bluetooth_Module_BC118 | No copper on any layer under the antenna | BlueCreation BC118 datasheet, version 4.0, page 4 |
| CAM-M8C-0-10 | GPS_Module_CAM-M8C-0 | No copper on any layer in 4.8 × 7.2 mm under the antenna. No top-layer traces under the rest of the module | u-blox UBX-15030063, R05, pages 11 and 16 |
| MRF24J40MA-I/RM | Zigbee_Module_MRF24J40MA | No top copper in the area marked on the drawing | Microchip DS70329B, page 7 |
| MRF89XAM9A-I/RM | RF_ISM_Module_MRF89XAM9A | No top copper in the area marked on the drawing | Microchip DS75017B, page 5. It gives no size, so we measured the drawing |
| RN42-I/RM | Bluetooth_Module_RN42-I_RM | No copper on any layer under the antenna, now 16.4 mm wide (was 13.4 mm). No top copper around the two lower shield pads | Roving Networks DS-RN42-V3.2, page 8 |
| RN42HID-I/RM | Bluetooth_Module_RN42 | No copper on any layer under the antenna, now 16.4 mm wide (was 13.4 mm). No top copper around the two lower shield pads | Roving Networks DS-RN42-V3.2, page 8 |

#### No-copper areas missing: connectors

The manufacturers mark these areas under or beside the connector. Metal parts of the connector could touch copper there.

| Part | Footprint | What is kept clear now | Checked against |
|---|---|---|---|
| 2908-05WB-MG | MicroSD_2908-05WB-MG | No top copper in the area marked on the drawing | 3M drawing TS-2197, page 3 |
| 5045200691 | SIM_Nano_5045200691 | No top copper in the areas marked on the drawing, except around one shield pad | Molex drawing SD-504520-001, rev D, page 2 |
| U.FL-R-SMT(10) | Coax_Conn_U.FL | No top copper between the pads | Hirose U.FL series catalog, page 3. Layer: our choice |
| U.FL-R-SMT-1(10) | Coax_Conn_U.FL | No top copper between the pads | Hirose U.FL series catalog, page 3. Layer: our choice |
| [UX60-MB-5ST](pad-changes/v2.2.0/USB_Mini_B_Female_UX60-MB-5ST.png) | USB_Mini_B_Female_UX60-MB-5ST | No top copper under the metal shell | Hirose UX series datasheet, 2002.11, page 4 |

### 🟡 Minor

#### One pad longer than the others

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| [CC2541F256RHAR](pad-changes/v2.2.0/VFQFN-40-1EP_6x6mm.png) | VFQFN-40-1EP_6x6mm | Pad 27 was 0.11 mm longer than the other pads; now the same length | The other pads in the footprint |

#### Outline around the part

Only the courtyard outline changed here, not the pads.

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| 12401598E4#2A | USB-C_Female_12401X | Outline enlarged, so it covers all the pads | The footprint's own pads |
| 12401610E4#2A | USB-C_Female_12401X | Outline enlarged, so it covers all the pads | The footprint's own pads |
| 12401832E402A | USB-C_Female_12401X | Outline enlarged, so it covers all the pads | The footprint's own pads |
| 2N2219A | TO-39-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N2222 | TO-18-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N2222A | TO-18-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N2905A | TO-39-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N2907A | TO-18-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N3866 | TO-39-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N3904-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3904TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3904TF | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3904TFR | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3906-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3906TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N3906TFR | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N4401-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N4401TFR | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N4403-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N4403TFR | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N5109 | TO-39-3 | Outline had a gap; now closed | The footprint's own outline |
| 2N5551TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| 2N7000TA | TO-92-3-135AR | Outline had a gap; now closed | The footprint's own outline |
| ARJC02-111008B | Ethernet_Jack_ARJC02-111008B | Outline enlarged, so it covers all the pads | The footprint's own pads |
| BC32725TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC33725TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC33740TA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC546BTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC547BTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC548BTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC548CTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC549CTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC556BTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC557BTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| BC560CTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| CP2102-GMR | VFQFN-28-1EP_5x5mm | Outline had a gap; now closed | The footprint's own outline |
| [E8199-001-01](pad-changes/v2.2.0/USB_A_Female_E8199-001-01.png) | USB_A_Female_E8199-001-01 | Outline enlarged, so it covers all the pads | The footprint's own pads |
| [ESP32-WROOM-32](pad-changes/v2.2.0/ESP32-WROOM-32.png) | ESP32-WROOM-32 | Outline had a gap; now closed | The footprint's own outline |
| J175-D26Z | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| KSC1815YTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| KSC1845FTA | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| L4931CZ50-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| L6203 | Multiwatt-11 | Outline had a gap; now closed | The footprint's own outline |
| MPSA06-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| MPSA42-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| MPSA56-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| MPSA92-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| PN2222ATF | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| PN2222ATFR | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| PN2907A-AP | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| TL431CLPM | TO-92-3_Formed_Leads | Outline had a gap; now closed | The footprint's own outline |
| TSOP38238 | IR_Receiver_TSOP38238 | Outline enlarged, so it covers all the pads | The footprint's own pads |
| [No part uses it yet](pad-changes/v2.2.0/ESP32-WROOM-32D.png) | ESP32-WROOM-32D | Outline had a gap; now closed | The footprint's own outline |

### ⚪ Not checked

We had no usable manufacturer's drawing to compare these pads with. Nothing changed in these footprints. Compare the footprint with the part before you order a board.

| Part | Footprint |
|---|---|
| 0015912120 | PinHeader_2x6_P2.54mm_Vertical_SMD |
| 0039281043 | HeaderPin_2x2_P4.2_Drill1.4mm |
| 0473460001 | USB_Micro_B_Female_0473460001 |
| 0548190519 | USB_Mini_B_Female_548190519 |
| 2040210-1 | DisplayPort_2040210-1 |
| 2491 | WIFI_Module_ESP8266_2491 |
| 28086 | LED_Breakout_Parallax_WS2812B |
| 302-S101 | PinHeader_2x5_P2.54mm_Drill1.2mm |
| 5-1814400-1 | RF_SMA_RightAngle_5-1814400-1 |
| 500-0643-00 | FLIR_Lepton_Socket_1050281001 |
| 500-0659-01 | FLIR_Lepton_Socket_1050281001 |
| 500-0690-00 | FLIR_Lepton_Socket_1050281001 |
| 500-0726-01 | FLIR_Lepton3_Socket_1050281001 |
| 5000 | Test_Point_D1.02mm |
| 5001 | Test_Point_D1.02mm_Black |
| 5002 | Test_Point_D1.02mm_White |
| 5011 | Test_Point_D1.6mm |
| 5015 | Test_Point_2.67x1.02mm |
| 5016 | Test_Point_3.43x1.78mm |
| 5017 | PC_TEST-POINT_MINI_3.43x1.78mm |
| 5029 | PC_Test_Point_Mini_3.8x2.03mm |
| 67996-412HLF | PinHeader_6x2_P2.54mm_Vertical |
| 87180-062LF | Phone_Jack_87180-062LF |
| AS-MLV-P2 | AS-MLV-P2_9.1x9.1mm |
| BS-7 | Battery_Holder_Coin_2032_BS-7 |
| COM-13909 | RF_Module_COM-13909 |
| DX07P024MJ1R1500 | USB-C_Male_EdgeMnt_DX07P024MJ1R1500 |
| NRF51822-CFAC-R | UFBGA_WLCSP-62 |
| PZT2222A | Trans_SOT-223-4 |
| RJLSE4208101T | Ethernet_Jack_RJLSE4208101T |
| S1751-46R | PC_TEST_POINT_SMD |
| WRL-13678 | Wifi_Module_ESP8266_WRL-13678 |

### Added

#### Vias under the center pad

These footprints had no vias. Most manufacturers ask for them, or ask for a good path for heat or ground. Some parts share a footprint with one of those parts and get the same vias; the last column says so. All vias have 0.5 mm of copper across, except the ATWINC1500, which has 0.6 mm.

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| [A6211GLJTR-T](pad-changes/v2.2.0/SOIC-8-1EP_W3.9mm.png) | SOIC-8-1EP_W3.9mm | 15 vias, 0.3 mm holes | Allegro A6211 datasheet, Rev. 8, page 16, figure 21 |
| [ADL5380ACPZ-R7](pad-changes/v2.2.0/WQFN-24-1EP_4x4mm.png) | WQFN-24-1EP_4x4mm | 9 vias, 0.3 mm holes | Analog Devices ADL5380 datasheet, Rev. C, page 34, figure 104 |
| [ATWINC1500-MR210PB](pad-changes/v2.2.0/WIFI_Module_ATWINC1500-MR210PB.png) | WIFI_Module_ATWINC1500-MR210PB | 9 vias, 0.3 mm holes | Microchip DS70005304F, pages 35 and 36 |
| [CC1101RGPR](pad-changes/v2.2.0/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | 5 vias, 0.2 mm holes. Cover them with solder mask on the part side | TI CC1101 datasheet, SWRS061I, pages 26, 107 and 110 |
| [CC2541F256RHAR](pad-changes/v2.2.0/VFQFN-40-1EP_6x6mm.png) | VFQFN-40-1EP_6x6mm | 12 vias, 0.2 mm holes | TI CC2541 datasheet, SWRS110D, page 35 |
| [CP2104-F03-GM](pad-changes/v2.2.0/WQFN-24-1EP_4x4mm.png) | WQFN-24-1EP_4x4mm | 9 vias, 0.3 mm holes | Based on the ADL5380 (shared footprint). No via layout found for this part |
| [DW1000-I-TR13](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 (shared footprint). No via layout found for this part |
| [ESP32-WROOM-32](pad-changes/v2.2.0/ESP32-WROOM-32.png) | ESP32-WROOM-32 | 12 vias, 0.2 mm holes | Espressif ESP32-WROOM-32 datasheet v3.8, figure 8 |
| [IXDN609SI](pad-changes/v2.2.0/SOIC-8-1EP_W3.9mm.png) | SOIC-8-1EP_W3.9mm | 15 vias, 0.3 mm holes | Based on the A6211 (shared footprint). No via layout found for this part |
| [LP55231SQE/NOPB](pad-changes/v2.2.0/WQFN-24-1EP_4x4mm.png) | WQFN-24-1EP_4x4mm | 9 vias, 0.3 mm holes | Based on the ADL5380 (shared footprint). TI's example has 5 vias in other places (LP55231 datasheet, page 57) |
| [LT3652EMSE#PBF](pad-changes/v2.2.0/MSOP-12-1EP_W3mm.png) | MSOP-12-1EP_W3mm | 6 vias, 0.2 mm holes | Analog Devices LT3652 datasheet, page 21 says to move heat out through the center pad. Vias: our choice |
| [LTC4020EUHF#PBF](pad-changes/v2.2.0/WFQFN-38-1EP_5x7mm.png) | WFQFN-38-1EP_5x7mm | 15 vias, 0.2 mm holes | Analog Devices LTC4020 datasheet, Rev. E, page 33 says to move heat out through the center pad. Vias: our choice |
| [MAX9744ETH+T](pad-changes/v2.2.0/TQFN-44-1EP_7x7mm.png) | TQFN-44-1EP_7x7mm | 16 vias, 0.2 mm holes | Maxim MAX9744 datasheet, 19-4078 Rev 1, page 23 asks for vias. Positions: our choice |
| [MCP73871-2CCI/ML](pad-changes/v2.2.0/QFN-20-1EP_4x4mm.png) | QFN-20-1EP_4x4mm | 5 vias, 0.2 mm holes | Microchip DS20002090C, pages 28 and 29 suggest vias. Positions: our choice |
| [NRF24L01P-R7](pad-changes/v2.2.0/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | 5 vias, 0.2 mm holes | Based on the CC1101 (shared footprint). No via layout found for this part |
| [NRF24L01P-T](pad-changes/v2.2.0/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | 5 vias, 0.2 mm holes | Based on the CC1101 (shared footprint). No via layout found for this part |
| [NRF51422-QFAC-R](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF51822-QFAA-R7](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF51822-QFAA-T](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF51822-QFAB-R7](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF51822-QFAC-R](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF51822-QFAC-R7](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Based on the nRF52832 layout in the same package (Nordic nRF52832 product specification v1.9, page 557) |
| [NRF52832-QFAA-R](pad-changes/v2.2.0/QFN-48-1EP_6x6mm.png) | QFN-48-1EP_6x6mm | 16 vias, 0.2 mm holes | Nordic nRF52832 product specification v1.9, page 557. Positions measured from the picture |
| [PE42423MLBA-Z](pad-changes/v2.2.0/VFQFN-16-1EP_3x3mm.png) | VFQFN-16-1EP_3x3mm | 9 vias, 0.2 mm holes | pSemi PE42423 datasheet, DOC-85742-4.02, page 9. Positions measured from the test board picture |
| [SPWF01SA.11](pad-changes/v2.2.0/RF_Module_SPWF01SA.11.png) | RF_Module_SPWF01SA.11 | 35 vias, 0.2 mm holes | ST DocID025635 Rev 9, page 17 asks for vias. Positions: our choice |
| [SX1272IMLTRT](pad-changes/v2.2.0/VQFN-28-1EP_6x6mm.png) | VQFN-28-1EP_6x6mm | 16 vias, 0.2 mm holes | Semtech SX1272/73 datasheet, Rev. 2, page 126 asks for vias. Positions: our choice |
| [SX1276IMLTRT](pad-changes/v2.2.0/VQFN-28-1EP_6x6mm.png) | VQFN-28-1EP_6x6mm | 16 vias, 0.2 mm holes | Semtech SX1276/77/78/79 datasheet, Rev. 5, page 129 asks for vias. Positions: our choice |
| [WF111-E-V1](pad-changes/v2.2.0/WIFI_Module_WF111-E-V1.png) | WIFI_Module_WF111-E-V1 | 12 vias, 0.2 mm holes | Bluegiga WF111 datasheet, version 1.2.2, figure 13. Positions measured from the picture |
| [WF121-A-V2](pad-changes/v2.2.0/WIFI_Module_WF121-A-V2.png) | WIFI_Module_WF121-A-V2 | 6 vias, 0.2 mm holes | Bluegiga WF121 datasheet, version 1.4.9, figure 8. Positions measured from the picture |
| [No part uses it yet](pad-changes/v2.2.0/ESP32-WROOM-32D.png) | ESP32-WROOM-32D | 12 vias, 0.2 mm holes | Espressif ESP32-WROOM-32D datasheet v2.8, figure 11 |

#### What a footprint cannot do for you

Some manufacturers ask for more than a footprint can hold. Add these yourself:

- **CAM-M8C-0-10:** a ground plane of at least 45 × 20 mm, with 10 mm of it on each side of the module. Put the antenna end at the middle of the top edge of the board (u-blox UBX-15030063, R05, pages 15 and 16).
- **CAM-M8C-0-10 and the Nordic nRF chips:** one via close to each ground pin.
- **TMP006AIYZFR:** its own small copper area, separate from the rest of the ground (TI TMP006 datasheet, SBOS518E, page 28).

---

## v2.1.0-HE.1

Compared with v2.0.0-HE.1.

This version is about the 3D viewer and about placing parts. Every footprint now has a 3D model. We also compared the older models with the manufacturers' datasheets and corrected the ones that were wrong. Many connectors and radio modules now show where the edge of your board goes.

No pads have changed. Check your board if you used one of these:

- **110-109 gas sensor:** your board needs a cutout. See "Board cutout missing".
- **R-78E5.0-0.5:** check that no other part is too close to it. See "Body outline on the wrong side".
- **A radio module:** check that there is no copper near its antenna. See "Radio module antennas" below. KiCad may show new warnings after you update the footprint.

Some heights could not be checked, because we had no datasheet or it did not give the height. Most of those are standard packages.

### 🟠 May not fit or solder well

#### Board cutout missing

Pads are unchanged. The sensor sticks out below the board, so it does not fit without the cutout. When you update this footprint, the cutout becomes part of your board's shape.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| 110-109 | Gas_Sensor_110-109 | No cutout for the sensor's housing, and nothing to keep copper away from four areas under it | Cutout about 16.3 mm across, and four no-copper areas 3 mm across | SPEC Sensors 110-109 datasheet, April 2017, page 5 |

#### Body outline on the wrong side

Pads are unchanged, but the outline was on the wrong side of the pins. The outline is on the silkscreen, courtyard and fabrication layers. A part placed close by could be in the way.

| Part | Footprint | What was wrong | Now | Checked against |
|---|---|---|---|---|
| R-78E5.0-0.5 | SIP-3_P2.54mm | Outline showed the body about 2 mm deep on one side of the pins; the real body sticks out about 6.5 mm there | Outline on the correct side, 11.6 mm long | RECOM R-78E-0.5 datasheet, rev 9/2025 |

### 🟡 Minor

#### Body outline in the wrong place or the wrong size

Pads are unchanged. The outline is on the silkscreen, courtyard and fabrication layers. For the TO-220-3 parts, it was compared with the drawing for the L7805CV, not with each part's own drawing.

| Part | Footprint | What changed | Checked against |
|---|---|---|---|
| 2001-1-2-21-00-BK | HDMI_Mini_Female_2001-1-2-21-00-BK | Outline moved forward 0.25 mm | CnC Tech drawing 2001-1-2-21-00-BK, rev A0 |
| 2491 | WIFI_Module_ESP8266_2491 | Outline moved 1.0 mm towards the antenna end | Ai-Thinker ESP series manual V1.1, figure 2.5 |
| ADXL326BCPZ-RL7 | LFQFN-16-1EP_4x4mm | Outline enlarged from 3.3 to 4.0 mm | Analog Devices ADXL326 datasheet, Rev 0 |
| ADXL335BCPZ-RL7 | LFQFN-16-1EP_4x4mm | Outline enlarged from 3.3 to 4.0 mm | Analog Devices ADXL335 datasheet, Rev 0 |
| BTA16-600BRG | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| BTA16-600BWRG | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| BTA41-600BRG | TOP-3_Vertical_Insulated | Outline moved back 0.85 mm | ST DS2111, Rev 13 |
| D45H11 | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| FQP27P06 | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| FQP30N06L | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| IRF510PBF | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| IRF540NPBF | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| IRF9540NPBF | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| IRLB3034PBF | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| IRLB8721PBF | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| L7805CV | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LD1117V33 | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM317T | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM317TG | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM337T | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM35DT/NOPB | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM7805CT | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| LM7812CT | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MC7805CT-BP | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MC7805CTG | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MCR218-4G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE15030G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE15031G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE15032G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE15033G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE2955TTU | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| MJE3055T | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| NX3225GD-8MHZ-STD-CRA-3 | SMD-2_3.2x2.5mm | Outline shortened from 2.7 to 2.5 mm, on the fabrication layer only | NDK EXS11B-10834, page 4 |
| SN74LVC1G07DCKR | SC-70-5 | Outline shortened to 2.0 mm | TI SN74LVC1G07 datasheet, SCES296AG |
| SN74LVC1G08DCKR | SC-70-5 | Outline shortened to 2.0 mm | TI SN74LVC1G08 datasheet, SCES217AA |
| SN74LVC1G17DCKR | SC-70-5 | Outline shortened to 2.0 mm | TI SN74LVC1G17 datasheet, SCES351Y |
| TIP102 | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP120 | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP120G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP122G | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP30C | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP41C | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |
| TIP42C | TO-220-3 | Outline moved back 0.6 mm | ST L7800 series datasheet, Rev 12, and KiCad's TO-220-3 footprint |

#### 3D model had the wrong height

Heights are above the board. Pads are unchanged.

| Part | Footprint | Old → new height | Checked against |
|---|---|---|---|
| 1825910-6 | Switch_Tactile_THT_6x6mm | 4.3 → 5.0 mm | TE drawing C-1825910 |
| 1825910-7 | Switch_Tactile_THT_6x6mm | 4.3 → 5.0 mm | TE drawing C-1825910 |
| 3413.0328.22 | 1206 | 1.6 → 0.6 mm | Schurter UST 1206 datasheet, 21 July 2026 |
| 3413.0332.22 | 1206 | 1.6 → 0.6 mm | Schurter UST 1206 datasheet, 21 July 2026 |
| 82103C | 1210 | 2.5 → 2.0 mm; wire-wound shape | Murata 8200 series datasheet, KMP_8200C_C01 |
| 82473C | 1210 | 2.5 → 2.0 mm; wire-wound shape | Murata 8200 series datasheet, KMP_8200C_B05 |
| A 06-LC-TT | SOCKET_DIP-6_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 08-LC-TT | SOCKET_DIP-8_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 14-LC-TT | Socket_DIP-14_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 16-LC-TT | Socket_DIP-16_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 18-LC-TT | Socket_DIP-18_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 20-LC-TT | Socket_DIP-20_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 24-LC-TT | Socket_DIP-24_15.24mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 24-LC/7-T | Socket_DIP-24_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 28-LC-TT | Socket_DIP-28_15.24mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 32-LC-TT | Socket_DIP-32_15.24mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| A 40-LC-TT | Socket_DIP-40_15.24mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | Assmann drawing ASS 0810 CO, rev 04 |
| ADXL326BCPZ-RL7 | LFQFN-16-1EP_4x4mm | 0.75 → 1.45 mm | Analog Devices ADXL326 datasheet, Rev 0 |
| ADXL335BCPZ-RL7 | LFQFN-16-1EP_4x4mm | 0.75 → 1.45 mm | Analog Devices ADXL335 datasheet, Rev 0 |
| ADXL337BCPZ-RL7 | LFQFN-16-1EP_3x3mm | 0.79 → 1.45 mm | Analog Devices ADXL337 datasheet, Rev 0 |
| ADXL343BCCZ | LGA-14_3x5mm_RevA | 0.78 → 0.95 mm | Analog Devices ADXL343 datasheet, Rev A |
| ADXL345BCCZ | LGA-14_3x5mm_RevA | 0.78 → 0.95 mm | Analog Devices ADXL345 datasheet, Rev 0 |
| ADXL345BCCZ-RL | LGA-14_3x5mm_RevA | 0.78 → 0.95 mm | Analog Devices ADXL345 datasheet, Rev 0 |
| ADXL345BCCZ-RL7 | LGA-14_3x5mm_RevA | 0.78 → 0.95 mm | Analog Devices ADXL345 datasheet, Rev 0 |
| ADXL377BCPZ-RL7 | LFQFN-16-1EP_3x3mm | 0.79 → 1.45 mm | Analog Devices ADXL377 datasheet, Rev 0 |
| B3F-1052 | Switch_Tactile_THT_B3F-1052 (new) | 4.3 → 7.3 mm; square yellow tip | Omron B3F datasheet |
| DWM1000 | RF_Location_Tracking_DWM1000 | 4.0 → 2.95 mm; drawn new | Decawave DWM1000 datasheet, version 1.7 |
| ED281DT | Socket_DIP-28_7.62mm_Conn | 4.0 → 5.1 mm; contact slots instead of round holes | On Shore EDXXXDT drawing, Rev D |
| FT231XS-U | SSOP-20_W3.9mm | 1.1 → 1.63 mm | FTDI FT231X datasheet, FT_000565 version 1.4 |
| FTSH-105-01-F-DV-K | PinHeader_2x5_P1.27_SMD | 4.4 → 6.1 mm; plastic key added | Samtec FTSH-1XX-XX-XXX-DV drawing, revision FQ |
| FTSH-105-01-L-DV-K | PinHeader_2x5_P1.27_SMD | 4.4 → 6.1 mm; plastic key added | Samtec FTSH-1XX-XX-XXX-DV drawing, revision FQ |
| LG L29K-G2J1-24-Z | LED_0603 | 1.1 → 0.8 mm; the real part is 0.65 mm | OSRAM LG L29K datasheet, version 1.6 |
| LG R971-KN-1 | LED_0805_H0.8mm (new) | 1.1 → 0.8 mm | OSRAM LG R971 datasheet, version 1.3, page 9 |
| LTST-C171KGKT | LED_0805_H0.8mm (new) | 1.1 → 0.8 mm | Lite-On LTST-C171KGKT datasheet, page 1 |
| LTST-C171KRKT | LED_0805_H0.8mm (new) | 1.1 → 0.8 mm | Lite-On LTST-C171KRKT datasheet, page 1 |
| LTST-C171KSKT | LED_0805_H0.8mm (new) | 1.1 → 0.8 mm | Lite-On datasheet DS22-2000-110, revision E |
| LTST-C190GKT | LED_0603 | 1.1 → 0.8 mm | Lite-On LTST-C190GKT datasheet, page 1 |
| LTST-C190KGKT | LED_0603 | 1.1 → 0.8 mm | Lite-On datasheet DS22-2000-074, revision O |
| LTST-C190KRKT | LED_0603 | 1.1 → 0.8 mm | Lite-On datasheet DS-22-99-0151, revision H |
| LTST-C190KSKT | LED_0603 | 1.1 → 0.8 mm | Lite-On datasheet DS-22-99-0189, revision L |
| LTST-C191KFKT | LED_0603_H0.55mm (new) | 1.1 → 0.55 mm | Lite-On datasheet DS22-2000-222, revision H |
| LTST-C191KRKT | LED_0603_H0.55mm (new) | 1.1 → 0.55 mm | Lite-On datasheet DS22-2000-223, revision I |
| LTST-C191TBKT | LED_0603_H0.55mm (new) | 1.1 → 0.55 mm | Lite-On datasheet DS22-2000-230, revision K |
| LTST-C193TBKT-5A | LED_0603_H0.35mm (new) | 1.1 → 0.35 mm | Lite-On LTST-C193TBKT-5A datasheet, page 1 |
| MB6S | TO-269AA | 1.6 → 2.65 mm | onsemi MB8S/D Rev 5, case 751EP |
| MB6S-TP | TO-269AA | 1.6 → 2.65 mm | onsemi MB8S/D Rev 5, case 751EP; MCC's own sheet not seen |
| PE42423MLBA-Z | VFQFN-16-1EP_3x3mm | 0.5 → 0.79 mm | pSemi PE42423 datasheet, DOC-85742-4.02 |
| PGB1010603MR | ESD_0603_PGB1010603MR | 0.8 → 0.36 mm | Littelfuse PGB1 Series datasheet, revised 04/14/25 |
| SX1509BIULTRT | UFQFN-28-1EP_4x4mm | 0.77 → 0.57 mm | Semtech SX1507/08/09 datasheet, Rev 1 |
| W7500 | TQFP-64_7x7mm | 1.1 → 1.5 mm | WIZnet W7500 datasheet, version 1.0.2 |

#### 3D model had the wrong shape or color

Pads are unchanged.

| Part | Footprint | Before | Now | Checked against |
|---|---|---|---|---|
| 151033RS03000 | LED_3mm_Radial | Red lens | Clear lens | Würth Elektronik 151033RS03000 datasheet, revision 001.011 |
| 2SA1837(F,M) | TO-220-3_Isolated (new) | Bare metal tab | Plastic-covered tab; outline to match | Toshiba 2SA1837 datasheet, 2006-11-09 |
| 640456-3 | PinHeader_1x3_P2.54mm_640456-3 (new) | Plain pin header | Locking wall; outline to match | TE drawing C-640456 |
| BME280 | Pressure_Sensor_LGA-8_2.5x2.5mm_BME280 | Black body | Metal lid with vent hole, 0.93 mm | Bosch BST-BME280-DS001-23 |
| BME680 | BME680 | Black body, 0.78 mm | Metal lid with vent hole, 0.93 mm | Bosch BST-BME680-DS001-09 |
| BMP280 | LGA-8_2x2.5mm_BMP280 | Black body | Metal lid with vent hole, 0.95 mm | Bosch BST-BMP280-DS001-26 |
| BS08D-T112 | TO-92-3_Formed_Leads_BS08D (new) | Standard TO-92 body | Smaller body; outline to match | Powerex BS08D-T112 datasheet, Rev 2; the drawing does not clearly show which side is the front |
| DB3 | DO-35_NK | Stripe on the body | No stripe; the part has no direction | ST DS2125, Rev 3 |
| DB3-TP | DO-35_NK | Stripe on the body | No stripe; the part has no direction | MCC DB3/DC34 datasheet, revision 6 |
| LTL1CHKFKNN | LED_3mm_Radial | Red lens | Clear lens | Lite-On datasheet DS20-2000-343 |
| LTL1CHKYKNN | LED_3mm_Radial | Red lens | Clear lens | Lite-On datasheet DS20-2000-343 |
| LTL2R3KEK | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS-20-98-0286, revision C |
| LTL2R3KFK | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS-20-98-0287, revision D |
| LTL2R3KGKNN | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS20-2000-191, revision D |
| LTL2R3KSK | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS-20-99-0058, revision B |
| LTL2R3KYK | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS-20-98-0074 |
| LTR-4206E | LED_3mm_Radial_Black (new) | Red lens | Dark lens | Lite-On LTR-4206E datasheet, BNS-OD-C131 |
| LTW-2R3D7 | LED_5mm_Radial | Red lens | Clear lens | Lite-On datasheet DS20-2005-253, revision C |
| OH090U | TO-92Flat-3_OH090U (new) | Standard TO-92 body | Flat body; outline to match | TT Electronics OH090U datasheet, Rev E |
| PDB-C139 | Photodiode_5mm_FlatTop_PDB-C139 (new) | Domed top | Flat top | Advanced Photonix PDB-C139 datasheet, Rev A |
| SFH 203 FA | Photodiode_5mm_Radial_Black (new) | Clear lens | Black lens | OSRAM SFH 203 FA datasheet, version 1.6 |
| SFH 203 P | Photodiode_5mm_FlatTop_SFH203P (new) | Domed top | Flat top | OSRAM SFH 203 P datasheet, version 1.5 |
| SFH 4545 | LED_5mm_Radial_Black (new) | Red lens | Black lens | OSRAM SFH 4545 datasheet, version 1.10 |
| SFH 4550 | LED_5mm_Radial | Red lens | Clear lens | OSRAM SFH 4550 datasheet, 2005-02-25 |
| SSL-LX5093PC | LED_5mm_Radial | Red lens | Clear lens | Lumex SSL-LX5093PC drawing, rev A |
| SSL-LX5093TC | LED_5mm_Radial | Red lens | Clear lens | Lumex SSL-LX5093TC drawing, rev A |
| SSL-LX5093VC | LED_5mm_Radial | Red lens | Clear lens | Lumex SSL-LX5093VC drawing, 02.26.08 |
| TSSP58038 | TO-92-3_Formed_Leads_TSSP58038 (new) | TO-92 transistor body | Infrared receiver body; outline to match | Vishay document 82479, Rev 1.4 |
| US5881LUA-AAA-000-BU | TO-92Flat-3_US5881 (new) | Standard TO-92 body | Flat body; outline to match | Melexis US5881 datasheet, Rev 013 |
| WP710A10CGCK | LED_3mm_Radial | Red lens | Clear lens | Kingbright DSAL0495, V.14B |
| WP710A10QBC/D | LED_3mm_Radial | Red lens | Clear lens | Kingbright DSAL0520, V.13B |
| WP710A10SRC/E | LED_3mm_Radial | Red lens | Clear lens | Kingbright DSAL0548, V.2 |
| WP710A10SYCK | LED_3mm_Radial | Red lens | Clear lens | Kingbright DSAL0559, V.9B |
| WP7113QBC/D | LED_5mm_Radial | Red lens | Clear lens | Kingbright DSAG3481, V.18B |
| ZTX450 | TO-92-3_E-Line_ZTX450 (new) | Standard TO-92 body | E-Line body; outline to match | Diodes Inc. ZTX450 datasheet, DS33267 Rev 3 |

#### 3D model legs too long

KiCad draws these legs at full length. We shortened them, because they are normally trimmed after soldering. Lengths are measured from the top of the board, so they also show below thicker boards. Pads are unchanged.

| Part | Footprint | Old → new leg length | Model it is based on |
|---|---|---|---|
| 2N2219A | TO-39-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-39-3` |
| 2N2222 | TO-18-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-18-3` |
| 2N2222A | TO-18-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-18-3` |
| 2N2905A | TO-39-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-39-3` |
| 2N2907A | TO-18-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-18-3` |
| 2N3055G | TO-204AA | 10.0 → 3.5 mm | KiCad: `TO-3` |
| 2N3866 | TO-39-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-39-3` |
| 2N5109 | TO-39-3 | 5.0 → 3.5 mm; can lowered from 5.0 to 1.5 mm above the board | KiCad: `TO-39-3` |
| 2SA1837(F,M) | TO-220-3_Isolated | 9.8 → 3.5 mm | KiCad: `TO-220F-3_Vertical` |
| BTA16-600BRG | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| BTA16-600BWRG | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| BTA41-600BRG | TOP-3_Vertical_Insulated | 18.0 → 3.5 mm | KiCad: `TO-3P-3_Vertical` |
| D45H11 | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| FQP27P06 | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| FQP30N06L | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| IRF510PBF | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| IRF540NPBF | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| IRF9540NPBF | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| IRLB3034PBF | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| IRLB8721PBF | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| KSA1220AYS | TO-225AA | 9.8 → 3.5 mm | KiCad: `TO-126-3_Vertical` |
| L7805CV | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LD1117V33 | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM317T | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM317TG | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM337T | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM35DT/NOPB | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM7805CT | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| LM7812CT | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MC7805CT-BP | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MC7805CTG | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MCR218-4G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJ15003G | TO-204AA | 10.0 → 3.5 mm | KiCad: `TO-3` |
| MJ15024G | TO-204AA | 10.0 → 3.5 mm | KiCad: `TO-3` |
| MJ21193G | TO-204AA | 10.0 → 3.5 mm | KiCad: `TO-3` |
| MJE15030G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJE15031G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJE15032G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJE15033G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJE2955TTU | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| MJE3055T | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| PS1240P02BT | Piezo_Transducer_THT_PS1240P02BT | 15.0 → 3.5 mm | KiCad: `Buzzer_TDK_PS1240P02BT_D12.2mm_H6.5mm` |
| TIP102 | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP120 | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP120G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP122G | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP142 | TO-247-3 | 15.8 → 3.5 mm | KiCad: `TO-247-3_Vertical` |
| TIP30C | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP36C | TO-247-3 | 15.8 → 3.5 mm | KiCad: `TO-247-3_Vertical` |
| TIP41C | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |
| TIP42C | TO-220-3 | 9.8 → 3.5 mm | KiCad: `TO-220-3_Vertical` |

### Added

- 26 new footprints, listed under "New footprints".
- 3D models for 263 more footprints, listed below. All 499 footprints now have one.
- Some 3D models were drawn for this library from the manufacturers' drawings. They are simplified.
- Every 3D model is now stored inside its footprint file, including the ones that come with KiCad. The 3D viewer needs no extra setup, and a board you share keeps its 3D models.
- Just under half of the 3D models are KiCad's own. We shortened the legs on 11 of them. Credit for them goes to the KiCad library team.

#### New footprints

These parts shared a footprint with parts that have a different body. The pads are copies of the ones the parts used before.

| Part | Footprint |
|---|---|
| 105-1102-001 | Test_Jack_Horiz_Red |
| 2SA1837(F,M) | TO-220-3_Isolated |
| 2SA1943-O(Q) | TO-3P-5_2-21F1A |
| 2SC5200-O(Q) | TO-3P-5_2-21F1A |
| 500-0726-01 | FLIR_Lepton3_Socket_1050281001 |
| 5001 | Test_Point_D1.02mm_Black |
| 5002 | Test_Point_D1.02mm_White |
| 640456-3 | PinHeader_1x3_P2.54mm_640456-3 |
| B3F-1052 | Switch_Tactile_THT_B3F-1052 |
| BS08D-T112 | TO-92-3_Formed_Leads_BS08D |
| LG R971-KN-1 | LED_0805_H0.8mm |
| LTR-4206E | LED_3mm_Radial_Black |
| LTST-C171KGKT | LED_0805_H0.8mm |
| LTST-C171KRKT | LED_0805_H0.8mm |
| LTST-C171KSKT | LED_0805_H0.8mm |
| LTST-C191KFKT | LED_0603_H0.55mm |
| LTST-C191KRKT | LED_0603_H0.55mm |
| LTST-C191TBKT | LED_0603_H0.55mm |
| LTST-C193TBKT-5A | LED_0603_H0.35mm |
| MT7403A-UR-A | LED_3mm_Radial_Red |
| OH090U | TO-92Flat-3_OH090U |
| PDB-C139 | Photodiode_5mm_FlatTop_PDB-C139 |
| SFH 203 FA | Photodiode_5mm_Radial_Black |
| SFH 203 P | Photodiode_5mm_FlatTop_SFH203P |
| SFH 4545 | LED_5mm_Radial_Black |
| TSSP58038 | TO-92-3_Formed_Leads_TSSP58038 |
| US5881LUA-AAA-000-BU | TO-92Flat-3_US5881 |
| XB24CAWIT-001 | XBEE-20_THT_Whip |
| XB24CZ7WIT-004 | XBEE-20_THT_Whip |
| XB2B-WFWT-001 | XBEE_PRO-20_THT_Whip |
| XBP9B-DMUT-002 | XBEE_PRO-20_THT_UFL |
| XBP9B-DMWT-002 | XBEE_PRO-20_THT_Whip |
| XBP9B-DPST-001 | XBEE_PRO-20_THT_PCB_Antenna |
| ZTX450 | TO-92-3_E-Line_ZTX450 |

#### Board edge line

A "PCB Edge" line helps you line the connector up with the edge of your board on screen. It is not printed. The AU-Y1006-3 also has a dashed line for the notch that the board needs; draw that cut yourself as part of your board outline.

| Part | Footprint | Where the line is | Checked against |
|---|---|---|---|
| 0473460001 | USB_Micro_B_Female_0473460001 | Where the manufacturer's drawing labels the board edge | Molex SD-47346-001, rev E |
| 0475890001 | USB_Micro_AB_Female_0475890001 | Where the manufacturer's drawing labels the board edge | Molex SD-47589-001, rev F |
| 0548190519 | USB_Mini_B_Female_548190519 | Where the manufacturer's drawing labels the board edge | Molex SD-54819-026, rev A |
| 10118192-0001LF | USB_Micro_B_Female_10118192 | Where the manufacturer's drawing labels the board edge | FCI drawing 10118192, rev A |
| 1050170001 | USB_Micro_B_Female_1050170001 | Where the manufacturer's drawing labels the board edge | Molex SD-105017-001 |
| 12401598E4#2A | USB-C_Female_12401X | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | Amphenol drawing 12401598E4#2A, X4; 0.78 mm setback as in the USB Type-C specification 2.0, figure 3-10 |
| 12401610E4#2A | USB-C_Female_12401X | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | Amphenol drawing 12401610E4#2A, X3; 0.78 mm setback as in the USB Type-C specification 2.0, figure 3-10 |
| 12401832E402A | USB-C_Female_12401X | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | Amphenol drawing 12401832E402A, X1; 0.78 mm setback as in the USB Type-C specification 2.0, figure 3-10 |
| 2000-1-2-41-00-BK | HDMI_A_Female_2000-1-2-41-00-BK | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | CnC Tech 2000-1-2-41-00-BK, rev A1; 1.0 mm setback as in KiCad's HDMI footprints |
| 2001-1-2-21-00-BK | HDMI_Mini_Female_2001-1-2-21-00-BK | Where the manufacturer's drawing shows the board edge, without a label | CnC Tech 2001-1-2-21-00-BK, rev A0; measured from the drawing |
| 2040210-1 | DisplayPort_2040210-1 | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | TE DisplayPort product guide; 1.0 mm setback as in Adam Tech's DPC series drawing |
| 690-005-299-043 | USB_Mini_B_Female_690-005-299-043 | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | EDAC 690-005-299-043, issue 12; 0.6 mm setback as on Same Sky's UJ2-MBH-1-SMT-TR |
| 73725-0110BLF | USB_A_Female_Vertical_RA_73725-0110BLF | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | Amphenol FCI drawing 73725; 1.3 mm setback as in KiCad's GCT USB1046 footprint |
| 74320-9010 | DVI_Female_74320-9010 | Where the manufacturer's drawing labels the board edge | Molex SD-74320-026, sheet 2 |
| AU-Y1006-3 | USB_A_Female_AU-Y1006-3 | Where the manufacturer's drawing labels the board edge | Assmann ASS 5775 CO, rev 04 |
| DC3RX19JA3R1700 | HDMI_Female_DC3RX19JA3R1700 | Where the manufacturer's drawing shows the board edge, without a label | JAE MB-0233-1, page 5 |
| E8124-015-01 | USB-C_Female_E8124-015-01 | Where the manufacturer's drawing shows the board edge, without a label | Pulse CE8124-015-01, rev D |
| E8199-001-01 | USB_A_Female_E8199-001-01 | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | The footprint's outline, no manufacturer's drawing found; 1.3 mm setback as in KiCad's GCT USB1046 footprint |
| GSB443T33HR | USB_Micro_A_3.1_Female_GSB443T33HR | Where the manufacturer's drawing shows the board edge, without a label | Amphenol GSB443T33HR, rev D |
| MUSBRM1C1M0 | USB-C_Rugged_RA_MUSBRM1C1M0 | Where the manufacturer's drawing labels the board edge | Amphenol P-MUSBR-M1C1-XX, rev F; the furthest the edge may be |
| UE27AC54100 | USB_A_Female_UE27AC54100 | Set back from the front of the connector, as is usual for this type; the manufacturer gives no edge | Amphenol P-UE27-ACX4-X0X, rev H; 1.3 mm setback as in KiCad's GCT USB1046 footprint |
| UJ2-MBH-1-SMT-TR | USB_Mini_B_Female_UJ2-MBH-1-SMT-TR | Where the manufacturer's drawing labels the board edge | Same Sky UJ2-MBH-SMT datasheet, 09/12/2024 |
| UJ2-MIBH-4-SMT-TR | USB_Micro_B_Male_UJ2-MIBH-4-SMT-TR | Where the manufacturer's drawing labels the board edge | Same Sky UJ2-MIBH-4-SMT datasheet, 09/12/2024 |
| UX60-MB-5ST | USB_Mini_B_Female_UX60-MB-5ST | Where the manufacturer's drawing shows the board edge, without a label | Hirose UX series, 2002.11, page 5; the board ends at the front of the connector |

#### Radio module antennas

Copper near an antenna weakens the signal. These footprints now mark the area under the antenna. KiCad keeps copper fills and vias out of it, and warns you about traces there. Where the manufacturer shows the board edge, a "PCB Edge" line marks it on screen. Some modules are meant to hang over that edge.

Each area is as large as the manufacturer asks for, so some are much bigger than the module. It does not matter if part of one falls outside your board. Keep metal parts, such as the case, out of the area too.

The BMD-300 area should reach both ends of your board edge. It is drawn 100 mm long. The ST SPWF01SA sheet also asks for clear space beyond the module, but gives no size.

| Part | Footprint | Edge line | No-copper area | Checked against |
|---|---|---|---|---|
| 2450AT18A100E | Antenna_1.6x3.2mm_2450AT18A100E | No | Yes; traces are allowed; part of the size was measured from the drawing | Johanson 2450AT18A100E datasheet, page 2 |
| 2491 | WIFI_Module_ESP8266_2491 | Yes | Yes | Ai-Thinker ESP series manual V1.1, figure 2.5; Espressif ESP8266 hardware design guidelines V2.8, figures 1-13 and 1-14 |
| ATWINC1500-MR210PB | WIFI_Module_ATWINC1500-MR210PB | Yes | Yes | Microchip DS70005304F, figure 11-1 |
| BC127-1103383 | Bluetooth_Module_BC127 | No | Yes | BlueCreation BC127 product brief, page 3 |
| BL600-SA | Bluetooth_Module_BL600-SA | Yes | Yes | Laird BL600 datasheet, sections 6.3 and 7.2 |
| BLE112-A-V1 | Bluetooth_Module_BLE112-A-V1 | Yes | Yes; part of the size was measured from the drawing | Bluegiga BLE112 datasheet, figure 16 |
| BLE113-A-M256K | Bluetooth_Module_BLE113-A-M256K | Yes | Yes; part of the size was measured from the drawing | Bluegiga BLE113 datasheet, figure 14 |
| BLE113-A-V1 | Bluetooth_Module_BLE113-A-V1 | Yes | Yes; part of the size was measured from the drawing | Bluegiga BLE113 datasheet, figure 14 |
| BLE121LR-A-M256K | Bluetooth_Module_BLE121LR-A-M256K | Yes | Yes; part of the size was measured from the drawing | Bluegiga BLE121LR datasheet, figure 23 |
| BM77SPPS3MC2-0007AA | Bluetooth_Module_BM77 | Yes | Yes, plus a test pad area on the top layer | ISSC BM77SPPx3MC2 rev 2.1.1, figures 1-7 and 1-8 |
| BMD-300-A-R | Bluetooth_Module_BMD-300 | Yes | Yes | u-blox UBX-19033350 R29, figures 4 and 8 |
| CYBLE-022001-00 | Bluetooth_Module_CYBLE-022001-00 | Yes | Yes | Infineon 001-95662 Rev *P, figure 3 |
| DWM1000 | RF_Location_Tracking_DWM1000 | Yes | Yes; part of the size was measured from the drawing | Decawave DWM1000 datasheet 1.7, figure 8 |
| ESP32-WROOM-32 | ESP32-WROOM-32 | Yes | Yes | Espressif ESP32-WROOM-32 datasheet v3.8, figure 8; Espressif ESP32 hardware design guidelines, figures 23 and 25 |
| MRF24J40MA-I/RM | Zigbee_Module_MRF24J40MA | Yes | Yes | Microchip DS70329B, figure 1-5 |
| MRF24J40MD-I/RM | Zigbee_Module_MRF24J40MD | Yes | Yes, plus a test pad area on the top layer | Microchip DS70005173A, figures 1-4 and 1-5 |
| MRF24WG0MA-I/RM | WiFi_Module_MRF24WG0MA | No | Yes; traces are allowed | Microchip DS70686B, figure 1-4 |
| MRF89XAM9A-I/RM | RF_ISM_Module_MRF89XAM9A | Yes | Yes | Microchip DS75017B, figure 1-5 |
| No part uses it yet | ESP32-WROOM-32D | Yes | Yes | Espressif ESP32-WROOM-32D datasheet v2.8, figure 11; Espressif ESP32 hardware design guidelines, figures 23 and 25 |
| PHOTONH | Particle_Photon | No | Yes; part of the size was measured from the drawing | Particle Photon datasheet, page 19 |
| RFD22301 | Bluetooth_Module_RFD22301 | No | Yes; part of the size was measured from the drawing | RF Digital RFD22301 datasheet, page 23 |
| RFD77101 | Bluetooth_Module_RFD77101 | No | Yes; part of the size was measured from the drawing | RF Digital RFD77101 datasheet v2.2, section 7.4 |
| RN4020-V/RM | Bluetooth_Module_RN4020 | Yes | Yes, plus a test pad area on the top layer; part of the size was measured from the drawing | Microchip DS50002279B, figures 4-2 to 4-4 |
| RN4020-V/RM120 | Bluetooth_Module_RN4020 | Yes | Yes, plus a test pad area on the top layer; part of the size was measured from the drawing | Microchip DS50002279B, figures 4-2 to 4-4 |
| RN4020-V/RM123 | Bluetooth_Module_RN4020 | Yes | Yes, plus a test pad area on the top layer; part of the size was measured from the drawing | Microchip DS50002279B, figures 4-2 to 4-4 |
| RN42-I/RM | Bluetooth_Module_RN42-I_RM | No | Yes | Roving Networks DS-RN42-V3.2, page 8 |
| RN42HID-I/RM | Bluetooth_Module_RN42 | No | Yes | Roving Networks DS-RN42-V3.2, page 8 |
| RN4677-V/RM100 | Bluetooth_Module_RN4677-VRM100 | Yes | Yes, plus a test pad area on the top layer | Microchip DS50002370A, figures 1-7 and 1-8 |
| RN52-I/RM | Bluetooth_Module_RN52-IRM | No | Yes | Microchip DS70005120A, figure 2-1 |
| SPBT2632C2A.AT2 | RF_Module_SPBT2632C2A.AT2 | No | Yes; traces are allowed; part of the size was measured from the drawing | ST DocID022833 Rev 7, figures 3 and 9 |
| SPWF01SA.11 | RF_Module_SPWF01SA.11 | No | Yes; part of the size was measured from the drawing | ST DocID025635 Rev 9, figure 6 |
| WF121-A-V2 | WIFI_Module_WF121-A-V2 | No | Yes; part of the size was measured from the drawing | Bluegiga WF121 datasheet, figure 8 and section 13.3 |
| WT12-A-AI5 | Bluetooth_Module_WT12-A-AI5 | No | Yes; part of the size was measured from the drawing | Bluegiga WT12 datasheet, figure 26 |
| WT32I-A-AI6 | Bluetooth_Module_WT32I-A-AI6 | Yes | Yes; part of the size was measured from the drawing | Silicon Labs WT32i datasheet, figure 27 |
| XB24-API-001 | XBEE-20_THT | Yes | Yes | Digi XBee S2C user guide, page 40, minimum keepout area |
| XB24CZ7PIT-004 | XBEE-20_THT | Yes | Yes | Digi XBee S2C user guide, page 40, minimum keepout area |
| XBP9B-DPST-001 | XBEE_PRO-20_THT_PCB_Antenna | Yes | Yes | Digi XBee S2C user guide, page 40, minimum keepout area |

#### New 3D models

| Part | Footprint | 3D model |
|---|---|---|
| 0039281043 | HeaderPin_2x2_P4.2_Drill1.4mm | Drawn from Molex's 3D file of 39281043 (sizes only; the shape is drawn new) |
| 0473080001 | SIM_473080001 | Drawn from Molex SD-47308-001 |
| 0473460001 | USB_Micro_B_Female_0473460001 | KiCad: `USB_Micro-B_Molex_47346-0001` |
| 0475890001 | USB_Micro_AB_Female_0475890001 | Drawn from Molex SD-47589-001 |
| 0548190519 | USB_Mini_B_Female_548190519 | Drawn from Molex SD-54819-026 |
| 0734120114 | Molex_734120114_UMC_RF_CONN_Vertical | Drawn from Molex SD-73412-011 rev D |
| 0787231001 | SD_Holder_787231001 | Drawn from Molex SD-78723-002 |
| 0878311420 | PinHeader_2x7_P2mm_Drill1mm | Drawn from Molex SD-87831-0001 |
| 0878321420 | PinHeader_2x7_P2mm_SMD | Drawn from Molex SD-87832-0001 |
| 100SP1T1B4M2QE | Toggle_Switch_100SP1T1B4M2QE | Drawn from E-Switch 100 series datasheet, 5/2/2024 |
| 100SP1T2B4M6QE | Toggle_Switch_100SP1T2B4M6QE | Drawn from E-Switch 100 series datasheet, 5/2/2024 |
| 10103594-0001LF | USB_Micro_B_Female_10103594-0001LF | Drawn from FCI drawing 10103594 rev A |
| 10118192-0001LF | USB_Micro_B_Female_10118192 | Drawn from FCI drawing 10118192 rev B |
| 10118193-0001LF | USB_Micro_B_Female_10118193-0001LF | Drawn from Amphenol drawing 10118193 rev E |
| 10118194-0001LF | USB_Micro_B_Female_10118194-0001LF | Drawn from Amphenol drawing 10118194 rev D |
| 105-1102-001 | Test_Jack_Horiz_Red (new) | Drawn from Cinch 105-1102-001 datasheet; red body |
| 105-1103-001 | Test_Jack_Horiz | Drawn from Cinch 105-1103-001 datasheet |
| 1050170001 | USB_Micro_B_Female_1050170001 | Drawn from Molex SD-105017-001 |
| 1051330001 | USB_Micro_B_Female_Vert_1051330001 | Drawn from Molex SD-105133-001 rev E; the removable pick-up cover is left off |
| 110-109 | Gas_Sensor_110-109 | Drawn from SPEC Sensors 110-109 datasheet, April 2017; board thickness and housing width estimated. The footprint also has a new board cutout, see above |
| 110-202 | Gas_Sensor_110-202 | Drawn from SPEC Sensors 110-202 datasheet; plastic spacer height estimated |
| 13R106C | Inductor_13R106C | Drawn from Murata 1300R series datasheet, KMP_1300R |
| 142-0701-801 | RF_SMA_BoardEdge_142-0701-801 | Drawn from Johnson SMA End Launch catalog pages; body sizes from the similar 142-0701-851, contact diameter estimated |
| 1508-0-57-15-00-00-03-0 | Test-Point-Pin_SMD_D2.79mm | Drawn from Mill-Max catalog page 224.2 |
| 1909763-1 | UMCoax_Pin_1909763-1 | KiCad: `U.FL_Hirose_U.FL-R-SMT-1_Vertical` |
| 1935161 | Terminal_Block_D1.3mm_P5mm | KiCad: `TerminalBlock_Phoenix_PT-1,5-2-5.0-H_1x02_P5.00mm_Horizontal` |
| 2000-1-2-41-00-BK | HDMI_A_Female_2000-1-2-41-00-BK | Drawn from CnC Tech drawing 2000-1-2-41-00-BK; height measured on the drawing |
| 2001-1-2-21-00-BK | HDMI_Mini_Female_2001-1-2-21-00-BK | Drawn from CnC Tech drawing 2001-1-2-21-00-BK |
| 2040210-1 | DisplayPort_2040210-1 | Drawn from TE's DisplayPort product guide and its 2040210-1 data page |
| 2129320-3 | DisplayPort_Mini_2129320-3 | Drawn from TE drawing C-2129320 rev D1 |
| 2450AT18A100E | Antenna_1.6x3.2mm_2450AT18A100E | KiCad: `Johanson_2450AT18x100` |
| 2491 | WIFI_Module_ESP8266_2491 | Drawn from Ai-Thinker ESP series manual 1.1; cover position and antenna shape estimated |
| 2542 | Cellular_Breakout_2542 | Drawn from Adafruit's FONA 808 guide, 2024-06-03; heights, and the positions of the parts on the board, estimated |
| 28086 | LED_Breakout_Parallax_WS2812B | Drawn from the LED's WS2812B datasheet and the footprint's outline; board details estimated |
| 2908-05WB-MG | MicroSD_2908-05WB-MG | Drawn from 3M TS-2197-02 |
| 2SA1492 | TO-3P-5 | KiCad: `TO-3P-3_Vertical`; compared with the Sanken MT-100 drawing in the part's datasheet; legs shortened |
| 2SA1943-O(Q) | TO-3P-5_2-21F1A (new) | KiCad: `TO-264-3_Vertical`; compared with the Toshiba drawing 2-21F1A; legs shortened |
| 2SB1560 | TO-3P-5 | KiCad: `TO-3P-3_Vertical`; compared with the Sanken MT-100 drawing in the part's datasheet; legs shortened |
| 2SC3856 | TO-3P-5 | KiCad: `TO-3P-3_Vertical`; compared with the Sanken MT-100 drawing in the part's datasheet; legs shortened |
| 2SC5200-O(Q) | TO-3P-5_2-21F1A (new) | KiCad: `TO-264-3_Vertical`; compared with the Toshiba drawing 2-21F1A; legs shortened |
| 2SD2390 | TO-3P-5 | KiCad: `TO-3P-3_Vertical`; compared with the Sanken MT-100 drawing in the part's datasheet; legs shortened |
| 3220-10-0100-00 | PinHeader_2x5_P1.27mm_Drill.7mm | Drawn from CnC Tech 3220-XX-0100-00 rev A; pin height and color estimated |
| 450-0064 | Bluetooth_Module_450-0064 | Drawn from LSR TiWi-BLE datasheet; connector position estimated |
| 4609X-101-103LF | SIP-9_P2.54mm | KiCad: `R_Array_SIP9` |
| 5-1814400-1 | RF_SMA_RightAngle_5-1814400-1 | Drawn from TE product sheet for the same-series 5-1814400-2; some sizes measured from its pictures |
| 5-1814832-1 | RF_SMA_Vertical_5-1814832-1 | Drawn from TE drawing C-1814832 rev C |
| 500-0643-00 | FLIR_Lepton_Socket_1050281001 | Drawn from FLIR Lepton datasheet, version 1.2.3, and Molex SD-105028-101 for the socket |
| 500-0659-01 | FLIR_Lepton_Socket_1050281001 | Drawn from FLIR Lepton datasheet, version 1.2.3, and Molex SD-105028-101 for the socket |
| 500-0690-00 | FLIR_Lepton_Socket_1050281001 | Drawn from FLIR Lepton datasheet, version 1.2.3, and Molex SD-105028-101 for the socket |
| 500-0726-01 | FLIR_Lepton3_Socket_1050281001 (new) | Drawn from FLIR 500-0726-01-09, Rev 100, and Molex SD-105028-101 for the socket |
| 5000 | Test_Point_D1.02mm | Drawn from Keystone page 56; red |
| 5001 | Test_Point_D1.02mm_Black (new) | Drawn from Keystone page 56; black |
| 5002 | Test_Point_D1.02mm_White (new) | Drawn from Keystone page 56; white |
| 5011 | Test_Point_D1.6mm | Drawn from Keystone page 56; black |
| 5015 | Test_Point_2.67x1.02mm | Drawn from Keystone surface-mount test point catalog page |
| 5016 | Test_Point_3.43x1.78mm | Drawn from Keystone surface-mount test point catalog page |
| 5017 | PC_TEST-POINT_MINI_3.43x1.78mm | Drawn from Keystone surface-mount test point catalog page |
| 5029 | PC_Test_Point_Mini_3.8x2.03mm | Drawn from Keystone K75p61 (June 2025) |
| 5045200691 | SIM_Nano_5045200691 | Drawn from Molex SD-504520-001; drawn without the card tray |
| 5100TR | Jumper_Micro-Miniature_P5.31mm | Drawn from Keystone K75p60 |
| 5102TR | Jumper_Micro-Miniature_P5.375mm | Drawn from Keystone K75p60 |
| 54602-908LF | Ethernet_Jack_54602-908LF | Drawn from FCI drawing C-BMJ-0102 rev J |
| 570CAC000141DG | SMD-8_7x5mm | Drawn from Silicon Labs Si570/Si571 datasheet, Rev. 1.5 |
| 5747840-3 | DSUB-9_Jack_5747840-3 | KiCad: `DSUB-9_Pins_Horizontal`; the manufacturer's drawing was not seen, so the size is compared with the footprint's outline |
| 67996-412HLF | PinHeader_6x2_P2.54mm_Vertical | KiCad: `PinHeader_2x06_P2.54mm_Vertical`; height not confirmed |
| 68021-412HLF | PinHeader_6x2_P2.54mm_Horizontal | KiCad: `PinHeader_2x06_P2.54mm_Horizontal`; height not confirmed |
| 690-005-299-043 | USB_Mini_B_Female_690-005-299-043 | KiCad: `USB_Mini-B_Lumberg_2486_01_Horizontal` |
| 73725-0110BLF | USB_A_Female_Vertical_RA_73725-0110BLF | Drawn from Amphenol drawing 73725 rev AM |
| 74320-9004 | DVI_Female_74320-9004 | Drawn from Molex SD-74320-009 |
| 74320-9010 | DVI_Female_74320-9010 | Drawn from Molex SD-74320-026 |
| 87180-062LF | Phone_Jack_87180-062LF | Drawn from Amphenol FCI drawing 87180 rev AF |
| 9007-05-00 | Relay_Reed_9007-05-00 | Drawn from Coto 9007 series datasheet |
| A-DF 09 A/KG-T2S | DSUB-9_Receptical_A-DF_09_A_KG-T2S | KiCad: `DSUB-9_Socket_Horizontal`; compared with Assmann drawing ASS 4888 CO, rev 10 |
| A1324LUA-T | Hall_Sensor_SIP-3_A132_LUA-T | Drawn from Allegro A1324/5/6 datasheet, Rev. 9; height above the board estimated |
| A1326LUA-T | Hall_Sensor_SIP-3_A132_LUA-T | Drawn from Allegro A1324/5/6 datasheet, Rev. 9; height above the board estimated |
| A2235-H | GSM_Module_17.8x16.5mm_A2235-H | Drawn from Lantronix A2235-H user guide |
| ACS770ECB-200U-PFF-T | CB-5_Formed_Leads | Drawn from Allegro ACS770 datasheet, Rev. 16 |
| ACS770LCB-050B-PFF-T | CB-5_Formed_Leads | Drawn from Allegro ACS770 datasheet, Rev. 16 |
| ACS770LCB-100U-PFF-T | CB-5_Formed_Leads | Drawn from Allegro ACS770 datasheet, Rev. 16 |
| ADXL362BCCZ-RL7 | TFLGA-16_3x3.25mm | Drawn from Analog Devices ADXL362 datasheet |
| ALS-PT19-315C/L177/TR8 | LED_2-SMD_No_Lead_1.7x0.8mm | Drawn from Everlight ALS-PT19-315C datasheet, Rev.5 |
| AMG8833 | SMD-14_Grideye | Drawn from Panasonic Grid-EYE AMG88 datasheet |
| APDS-9960 | Ambient_Prox_APDS-9960 | Drawn from Avago APDS-9960 datasheet, November 8, 2013 |
| ARJC02-111008B | Ethernet_Jack_ARJC02-111008B | Drawn from Abracon ARJC02-111008B datasheet, 12.26.13 |
| AS-MLV-P2 | AS-MLV-P2_9.1x9.1mm | Drawn from ams AS-MLV-P2 datasheet, revision 1-01 |
| AS32 2R025 | ICL_THT_P17.1mm | Drawn from Ametherm AS32 2R025 datasheet, 6/1/17 |
| ASMB-TTB0-0A3A2 | 6-PLCC_3.5x3.5mm | Drawn from Avago ASMB-TTB0-0A3A2 datasheet, April 18, 2016 |
| ATE1D-2M3-10-Z | Switch_Toggle_ATE1D-2M3-10-Z | Drawn from Nikkai ATE1D-2M3-10-Z drawing |
| ATWINC1500-MR210PB | WIFI_Module_ATWINC1500-MR210PB | Drawn from Microchip DS70005304F |
| AU-Y1006-3 | USB_A_Female_AU-Y1006-3 | Drawn from Assmann drawing ASS 5775 CO rev 04 |
| B2B-PH-SM4-TB(LF)(SN) | PinHeader_1x2_P2mm | Drawn from JST PH datasheet |
| B2P-VH(LF)(SN) | PinHeader_1x2_P3.96mm_Drill1.7mm | Drawn from JST VH catalog page 66 |
| BC118_1103394 | Bluetooth_Module_BC118 | Drawn from BlueCreation BC118 datasheet; chip positions follow its photo |
| BC127-1103383 | Bluetooth_Module_BC127 | Drawn from BlueCreation BC127 product brief; heights estimated |
| BC9VPC | Battery_Holder_9V_BC9VPC-ND | Drawn from MPD BC9VPC datasheet, 03/07/19 |
| BL600-SA | Bluetooth_Module_BL600-SA | Drawn from Laird BL600 datasheet, version 3.8; antenna position estimated |
| BLE112-A-V1 | Bluetooth_Module_BLE112-A-V1 | Drawn from Bluegiga BLE112 datasheet; board thickness estimated |
| BLE113-A-M256K | Bluetooth_Module_BLE113-A-M256K | Drawn from Bluegiga BLE113 datasheet, version 1.45 |
| BLE113-A-V1 | Bluetooth_Module_BLE113-A-V1 | Drawn from Bluegiga BLE113 datasheet, version 1.2 |
| BLE121LR-A-M256K | Bluetooth_Module_BLE121LR-A-M256K | Drawn from Bluegiga BLE121LR datasheet |
| BM77SPPS3MC2-0007AA | Bluetooth_Module_BM77 | Drawn from ISSC BM77SPPx3MC2 datasheet, revision 2.1.1 |
| BMD-300-A-R | Bluetooth_Module_BMD-300 | Drawn from u-blox UBX-19033350 R29 |
| BPW 34 S-Z | LED_2-SMD_Gull_Wing_4.4x3.85mm | Drawn from OSRAM BPW 34 S datasheet, 2003-02-04 |
| BPW34 | Photodiode_THT_BPW34 | Drawn from OSRAM BPW 34 datasheet, 2003-02-04 |
| BS-7 | Battery_Holder_Coin_2032_BS-7 | Drawn from MPD BS-7 datasheet, 10/31/24 |
| CAM-M8C-0-10 | GPS_Module_CAM-M8C-0 | Drawn from u-blox UBX-15031574 R04 |
| CCS811B-JOPD500 | VOC_Sensor_LGA-10-1EP-2.7x4mm_CCS811B | Drawn from ams CCS811 datasheet, revision 1-00 |
| CD2320-B11000 | 2320 | Drawn from Bourns CD2320-B1200–B11000 datasheet |
| CMA-4544PF-W | Mic_CMA-4544PF-W | Drawn from Same Sky CMA-4544PF-W datasheet |
| COM-12999 | LED_RGB_WP154A4SUREQBFZGC | KiCad: `LED_D5.0mm-4_RGB` |
| COM-13909 | RF_Module_COM-13909 | Drawn from HopeRF RFM69HCW datasheet 1.1 |
| CONSMA001-SMD-G | RF_SMA_Receptical_Vertical_CONSMA001-SMD-G | Drawn from Linx drawing C-CONSMA001-SMD rev G |
| CPC1002NTR | SOP-4_W3.81mm | KiCad: `SOP-4_3.8x4.1mm_P2.54mm` |
| CPC1017NTR | SOP-4_W3.81mm | KiCad: `SOP-4_3.8x4.1mm_P2.54mm` |
| CX70M-24P1 | USB-C_Female_CX70M-24P1 | Drawn from Hirose CX Series catalog, July 2024 |
| CY7C65213-28PVXIT | TSSOP-28_W5.60mm | KiCad: `SSOP-28_5.3x10.2mm_P0.65mm` |
| CYBLE-022001-00 | Bluetooth_Module_CYBLE-022001-00 | Drawn from Infineon 001-95662 |
| DC3RX19JA3R1700 | HDMI_Female_DC3RX19JA3R1700 | Drawn from JAE MB-0233-1 |
| DFP10112 | TCO_5.5mm_Radial | Drawn from TDK-Lambda drawing DFP10112, rev P1; white color assumed from the ceramic body |
| DMG1012T-7 | SOT-523 | Drawn from Diodes DS31783, Rev. 8 |
| DS2413P+ | LSOJ-6_W3.76mm | Drawn from Maxim DS2413 datasheet |
| DX07P024AJ1R1500 | USB-C_Male_EdgeMnt_DX07P024AJ1R1500 | Drawn from JAE MB-0301-2; made for a 0.8 mm board |
| DX07P024MJ1R1500 | USB-C_Male_EdgeMnt_DX07P024MJ1R1500 | Drawn from JAE MB-0301-2; made for a 0.8 mm board |
| DX07S024WJ3R400 | USB-C_Female_Vert_DX07S024WJ3R400 | Drawn from JAE DX07 Series product information v3.0; shell size from the USB-C standard opening |
| E8124-015-01 | USB-C_Female_E8124-015-01 | Drawn from Pulse drawing E8124-015-01 rev D |
| E8199-001-01 | USB_A_Female_E8199-001-01 | Drawn from the footprint's outline and the USB 3.0 opening size; no manufacturer's drawing found |
| EC2-12NU | Relay_THT_EC2 | KiCad: `Relay_DPDT_Kemet_EC2_NU` |
| EC2-5NU | Relay_THT_EC2 | KiCad: `Relay_DPDT_Kemet_EC2_NU` |
| EG1218 | Switch_Slide_11.6x4mm_EG1218 | Drawn from E-Switch drawing P040040, rev C |
| ETC1-1-13TR | SMD-5-6_R_3.83x2.79mm | Drawn from M/A-COM ETC1-1-13TR datasheet, Rev. V12 |
| FSM4JSMATR | Switch_Tactile_SMD_6x6mm | Drawn from TE FSM4JSMA drawing |
| GPTS203211B | PushButton_12x12mm_THT_GPTS203211B | Drawn from CW GPTS203211B drawing |
| GSB443T33HR | USB_Micro_A_3.1_Female_GSB443T33HR | Drawn from Amphenol drawing GSB443T33HR rev D |
| HIH-4030-001 | Humidity_HIH-4030 | Drawn from Honeywell 50022701, issue 3; color assumed |
| HIH6130-021-001 | Humidity_HIH61xx | Drawn from Honeywell HIH-6130/6131 datasheet, August 2011 |
| HMC6343 | LLC-36_9x9mm_HMC6343 | Drawn from Honeywell HMC6343 datasheet, October 2008 |
| HPP845E131R5 | 6-DFN_3x3mm | KiCad: `DFN-6-1EP_3x3mm_P0.95mm_EP1.7x2.6mm` |
| IAQ-CORE P | Air_Quality_Module_IAQ-CORE_P | Drawn from ams iAQ-core datasheet, revision 1-00 |
| JS202011SCQN | Switch_Slide_JS202011SCQN | Drawn from C&K JS202011 datasheet |
| JS5208 | Switch_Nav_12.4x12.4mm_SMD_JS5208 | Drawn from E-Switch JS5208 drawing |
| JSM1-12V-5 | Relay_JSM1-12V-5 | Drawn from Panasonic JSM1 datasheet |
| KBP04G | SIP-4_W3.81mm | Drawn from Diodes DS21203, Rev. 13 |
| KS-01Q-01 | PushButton_Round_D12mm_THT_KS-01Q-01 | Drawn from E-Switch KS-01Q-01 drawing |
| L298N | Multiwatt-15 | Drawn from ST DS0218, Rev 5 |
| LM1875T/NOPB | TO-220-5 | KiCad: `TO-220-5_P3.4x3.7mm_StaggerEven_Lead3.8mm_Vertical`; height not confirmed |
| LNK304DG-TL | SOIC-7-8_W3.9mm | KiCad: `PowerIntegrations_SO-8C` |
| LNK306DG-TL | SOIC-7-8_W3.9mm | KiCad: `PowerIntegrations_SO-8C` |
| LPS25HBTR | LLGA-10_2.5x2.5mm_LPS25HB | KiCad: `ST_HLGA-10_2.5x2.5mm_P0.6mm_LayoutBorder3x2y` |
| LSM303CTR | LGA-12_9x9mm_LSM303C | Drawn from ST DocID024975, Rev 2 |
| LTA-1000G | LED_Bar_Graph_LTA-1000 | Drawn from Lite-On LTA-1000G datasheet, BNS-OD-C131 |
| LTA-1000HR | LED_Bar_Graph_LTA-1000 | Drawn from Lite-On LTA-1000HR datasheet, revision A |
| LTA-1000Y | LED_Bar_Graph_LTA-1000 | Drawn from Lite-On LTA-1000Y datasheet |
| LTR-301 | Phototransistor_4.4x1.5mm_P2.54_Radial | Drawn from Lite-On LTR-301 datasheet; height above the board estimated |
| LTST-C19HE1WT | LED_Dual0603 | Drawn from Lite-On datasheet DS22-2008-0044, revision C |
| LTST-C230KFKT | LED_1206_ReverseMount_Hole2.0x2.6mm | Drawn from Lite-On LTST-C230KFKT datasheet |
| LTV-356T | SMD-4_4.4x3.85mm_P2.54mm | Drawn from Lite-On LTV-356T datasheet, Rev P |
| LTV-816S-TA1 | SMD-4_4.6x7.62mm_P2.54mm | KiCad: `SMDIP-4_W9.53mm` |
| MABA-007159-000000 | SMD-5-6_3.83x2.79mm | Drawn from M/A-COM MABA-007159-000000 datasheet, V3P |
| MAG3110FCR1 | DFN-10_2x2mm | Drawn from Freescale MAG3110 datasheet, Rev. 9.2; drawn 0.95 mm high, the real part is 0.85 mm |
| MAX30105EFD+ | Smoke_Sensor_MAX30105EFD+ | Drawn from Maxim MAX30105 datasheet, Rev 1 |
| MDB8S | SMD-4_5x4.4mm_P4mm | KiCad: `Diode_Bridge_Diotec_ABS` |
| MLX90614ESF-BAA-000-TU | TO-39-4 | Drawn from Melexis MLX90614 datasheet |
| MMA8652FCR1 | DFN-10_2x2mm | Drawn from Freescale MMA8652FC datasheet, Rev. 3.3 |
| MMA8653FCR1 | DFN-10_2x2mm | Drawn from Freescale MMA8652FC datasheet, Rev. 3.3 |
| MPL115A1 | TLGA-8_3x5 | KiCad: `NXP_MPL115A1_LGA-8_3x5mm_P1.25mm` |
| MPL3115A2 | TLGA-8_3x5 | KiCad: `NXP_MPL115A1_LGA-8_3x5mm_P1.25mm` |
| MPL3115A2R1 | TLGA-8_3x5 | KiCad: `NXP_MPL115A1_LGA-8_3x5mm_P1.25mm` |
| MRF24J40MA-I/RM | Zigbee_Module_MRF24J40MA | Drawn from Microchip DS70329B |
| MRF24J40MD-I/RM | Zigbee_Module_MRF24J40MD | Drawn from Microchip DS70005173A |
| MRF24WG0MA-I/RM | WiFi_Module_MRF24WG0MA | Drawn from Microchip DS70686B |
| MRF89XAM9A-I/RM | RF_ISM_Module_MRF89XAM9A | Drawn from Microchip DS75017B |
| MS560702BA03-50 | SMD-8_5x3mm | Drawn from Measurement Specialties MS5607-02BA03 datasheet |
| MS580314BA01-00 | Altimeter_MS580314BA | Drawn from Measurement Specialties MS5803-14BA datasheet, September 7, 2012 |
| MUSBRM1C1M0 | USB-C_Rugged_RA_MUSBRM1C1M0 | Drawn from Amphenol drawing P-MUSBR-M1C1-XX rev F |
| NL-SW-EVDO-V | Cellular_Modem_NL-SW-EVDO-V | Drawn from NimbeLink PN 30006, rev 6; only the outside size and pins are from the sheet, the rest is estimated |
| NL-SW-LTE-GELS3-C | Cellular_Modem_NL-SW-LTE-GELS3-C | Drawn from NimbeLink PN 30122 rev 16; only the overall size is given, the rest is estimated |
| NL-SW-LTE-TSVG | Cellular_Modem_NL-SW-LTE-TSVG | Drawn from NimbeLink PN 30012, rev 15; only the outside size and pins are from the sheet, the rest is estimated |
| NRF51822-CFAC-R | UFBGA_WLCSP-62 | Drawn from Nordic nRF51822 product specification v3.1 |
| NX3225GD-8MHZ-STD-CRA-3 | SMD-2_3.2x2.5mm | Black body, two pads; NDK EXS11B-10834 |
| O128O032DLPP3N0000 | OLED_128x32_Folded | Drawn from Vishay document 37894 |
| O128O032DSPP3N0000 | OLED_128x32_Folded | Drawn from Vishay document 37895 |
| O128O032DWPP3N0000 | OLED_128x32_Folded | Drawn from Vishay O128O032DWPP3N0000 datasheet |
| OKI-78SR-5/1.5-W36-C | SIP-3_P2.54mm_OKI-78SR-5_1.5-W36-C | KiCad: `Converter_DCDC_Murata_OKI-78SR_Vertical` |
| OSTTC020162 | Term_Block_1x2_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC022162 | Term_Block_1x2_P5.08MM | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC023162 | Term_Block_1x2_P10.16mm | Drawn from the series drawing for 5.08 mm blocks; this part's own drawing not seen |
| OSTTC030162 | Term_Block_1x3_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC032162 | TERM_BLOCK_1x3_P5.08MM | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC040162 | Term_Block_1x4_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC042162 | Term_Block_1x4_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC050162 | Term_Block_1x5_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC052162 | Term_Block_1x5_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC060162 | Term_Block_1x6_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC062162 | Term_Block_1x6_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC070162 | Term_Block_1x7_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC072162 | Term_Block_1x7_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC080162 | Term_Block_1x8_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC082162 | Term_Block_1x8_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC102162 | Term_Block_1x10_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| OSTTC120162 | Term_Block_1x12_P5mm | Drawn from On Shore drawing OSTTCXX0162 |
| OSTTC122162 | Term_Block_1x12_P5.08mm | Drawn from On Shore drawing OSTTCXX2162 |
| P120PK-Y25BR10K | Potentiometer_P120PK-Y25BR10K | Drawn from TT Electronics P120PK datasheet; shaft flat length estimated |
| PD15-22C/TR8 | SMD-4_3.3x2.8_PD15-22C_TR8 | Drawn from Everlight PD15-22C/TR8 datasheet, Rev 1 |
| PDB-C156 | Photodiode_Radial_5.1x3mm_P2.54mm | Drawn from Advanced Photonix PDB-C156 datasheet, Rev 7; height above the board estimated |
| PEC11R-4215F-S0024 | Rotary_Encoder_Switched_PEC11R | Drawn from Bourns PEC11R datasheet, REV.D04 |
| PHOTONH | Particle_Photon | Drawn from Particle Photon datasheet, version 32; positions of the parts on the board estimated |
| PJ-102A | Barrel_Jack_5.5mmODx2.1mmID_PJ-102A | KiCad: `BarrelJack_Horizontal` |
| PJ-202A | Barrel_Jack_5.5mmODx2.1mmID_PJ-202A | KiCad: `BarrelJack_Horizontal` |
| PKMCS0909E4000-R1 | Piezo_9x9mm_PKMCS0909E4000-R1 | KiCad: `Buzzer_Murata_PKMCS0909E` |
| PRT-13612 | Thermocouple_Connector_PCC-SMP-K | Drawn from Omega PCC-SMP datasheet |
| QRD1114 | Reflective_Sensor_QRD1114 | Drawn from onsemi QRD1114 datasheet, Rev. 6; window sizes estimated |
| QRE1113 | Reflective_Sensor_QRE1113 | Drawn from onsemi QRE1113 datasheet, Rev. 9; window sizes estimated |
| QRE1113GR | SMD-4_3.4x2.7mm_P1.8mm | KiCad: `OnSemi_CASE100CY`; compared with the onsemi QRE1113 datasheet, Rev. 9 |
| R-78E5.0-0.5 | SIP-3_P2.54mm | KiCad: `Converter_DCDC_RECOM_R-78E-0.5_THT` |
| RA49B14B | Headphone_Jack_6.35mm_RA49B14B | Drawn from Switchcraft drawing RA49B-SER issue E; the loose nut and washer are left off |
| RB-220-07A R | Tilt_Switch_RB-220-07A_R | Drawn from C&K RB series datasheet |
| RB1-125BAG1A | RJ45_Female_RB1-125BAG1A | Drawn from UDE RB1-125BAG1A specification rev XA |
| RCT-0C | PROBE_PAD_0805 | Drawn from Tyco literature 1773266 |
| RCU-0C | PROBE_PAD_0603 | Drawn from Tyco literature 1773266 |
| RCW-0C | PROBE_PAD_1206 | Drawn from Tyco literature 1773266; height 2 mm from the drawing, though its table says 1.25 mm |
| RFD22301 | Bluetooth_Module_RFD22301 | Drawn from RF Digital RFD22301 datasheet, 11/22/2013 |
| RFD77101 | Bluetooth_Module_RFD77101 | Drawn from RF Digital RFD77101 datasheet, v2.2; only the outside size is from the sheet, the rest is estimated |
| RJLSE4208101T | Ethernet_Jack_RJLSE4208101T | Drawn from Amphenol drawing P-RJLSE-4X0XX-01X rev B |
| RN171-I/RM | Wifi_Module_RN171 | Drawn from Microchip DS70005171B |
| RN2483A-I/RM103 | LORA_Module_RM103 | Drawn from Microchip DS50002346C |
| RN4020-V/RM | Bluetooth_Module_RN4020 | Drawn from Microchip DS50002279B; 2.5 mm high as in its text, though its drawing says 2.3 mm |
| RN4020-V/RM120 | Bluetooth_Module_RN4020 | Drawn from Microchip DS50002279B; 2.5 mm high as in its text, though its drawing says 2.3 mm |
| RN4020-V/RM123 | Bluetooth_Module_RN4020 | Drawn from Microchip DS50002279B; 2.5 mm high as in its text, though its drawing says 2.3 mm |
| RN42-I/RM | Bluetooth_Module_RN42-I_RM | Drawn from Roving Networks DS-RN42-V3.2 |
| RN42HID-I/RM | Bluetooth_Module_RN42 | Drawn from Roving Networks DS-RN42-V3.2 |
| RN4677-V/RM100 | Bluetooth_Module_RN4677-VRM100 | Drawn from Microchip DS50002370A |
| RN52-I/RM | Bluetooth_Module_RN52-IRM | Drawn from Microchip DS70005120A |
| RXM-418-LR | RF_Module_RXM-418-LR | Drawn from TE drawing RXM-FFF-LR rev B; small parts estimated |
| RXM-433-LR | RF_Module_RXM-433-LR | Drawn from TE drawing RXM-FFF-LR rev B; small parts estimated |
| S1621-46R | Jumper_Tin_P10.9mm | Drawn from Harwin drawing S1621-46R |
| S1731-46R | Jumper_Tin_P5.32mm | Drawn from Harwin drawing S1731-46R |
| S1751-46R | PC_TEST_POINT_SMD | Drawn from Harwin drawing S1751-XXR |
| S1911-46R | Jumper_Tin_P5.38mm | Drawn from Harwin drawing S1911-46R |
| S2B-PH-SM4-TB(LF)(SN) | PinHeader_2x1mm_P2mm_SMD_RA | Drawn from JST PH datasheet |
| SEN0140 | IMU_Module_SEN0140 | Drawn from DFRobot SEN0140 page; thickness, and height on its pins, estimated |
| SFH 2430-Z | LED_2-SMD_Gull_Wing_4.4x3.85mm | Drawn from OSRAM SFH 2430 datasheet, version 1.4 |
| SFH 5711-2/3-Z | 4-SMD_2.35x2.95mm | Drawn from OSRAM SFH 5711 datasheet, version 1.7 |
| SHT15 | Humidity_SHT15 | Drawn from Sensirion SHT1x datasheet, version 5 |
| SI4703-C19-GM | QFN-20-1EP_3x3mm | Drawn from Silicon Labs Si4702/03-C19 datasheet 1.1 |
| SIT1533AI-H4-DCC-32.768E | Oscillator_MEMS_SIT1533AI-H4-DCC-32.768E | Drawn from SiTime SiT1533 datasheet, Rev 1.4 |
| SIT9102AI-243N25E200.00000Y | SiTIME_SMD-6-1EP | Drawn from SiTime SiT9102 datasheet, Rev. 1.52 |
| SJ-3523-SMT-TR | Switch_Slide_11.6x4mm_SJ-3523-SMT | Drawn from Same Sky SJ-352X-SMT datasheet |
| SJ1-2503A | Headphone_Jack_2.5mm_SJ1-2503A | Drawn from Same Sky SJ1-2503A datasheet |
| SL32 2R025 | ICL_THT_P7.8mm | Drawn from Ametherm SL32 2R025 datasheet, 01/07/2016 |
| SN49B12B | Headphone_Jack_6.35mm_SN49B12B | Drawn from Switchcraft drawing SN49B SERIES rev D; the loose nut and washer are left off |
| SN74LVC1G123DCTR | MSOP-8_W2.80mm | KiCad: `SSOP-8_2.95x2.8mm_P0.65mm` |
| SPBT2632C2A.AT2 | RF_Module_SPBT2632C2A.AT2 | Drawn from ST DocID022833, Rev 7; board thickness estimated |
| SPH0645LM4H-B | SPH0645LM4H-B | KiCad: `Knowles_SPH0645LM4H-6_3.5x2.65mm` |
| SPWF01SA.11 | RF_Module_SPWF01SA.11 | Drawn from ST DocID025635, Rev 9; chip positions follow its photo |
| TB6612FNG,C,8,EL | LSSOP-24_W5.6mm | Drawn from Toshiba TB6612FNG datasheet, 2007-06-30 |
| TC33X-2-103E | Trimpot_3.8mmx3.6mm_TC33X-2-103E | Drawn from Bourns TC33 datasheet, REV. 08 |
| TDA7293V | Multiwatt-15 | Drawn from ST TDA7293 datasheet, Rev 8 |
| TDA7294V | Multiwatt-15 | Drawn from ST DS0013, Rev 8 |
| TEMT6000X01 | Phototransistor_SMD_4x2mm_TEMT6000X01 | Drawn from Vishay document 81579, Rev. 1.9 |
| TL3315NF160Q | Switch_Tactile_SMD_4.5x4.5mm_TL3315NF160Q | Drawn from E-Switch TL3315 datasheet |
| TLP2361(TPL,E | SOIC-6-5_W4.55mm | KiCad: `SO-5-6_4.55x3.7mm_P1.27mm` |
| TM1000Q | 3-SIP_Module_TM1000Q | Drawn from E-Switch TM1000 datasheet |
| TMP006AIYZFR | DSBGA-8_1.6x1.6mm | KiCad: `BGA-9_1.6x1.6mm_Layout3x3_P0.5mm` |
| TPD1E10B06DPYR | XDFN-2_1x0.60mm | Drawn from TI TPD1E10B06 datasheet, revision F |
| TPD2EUSB30DRTR | SOT-3 | KiCad: `Texas_DRT-3` |
| TSL235R-LF | Light_to_Freq_TSL235R-LF | Drawn from TAOS TSL235R datasheet, September 2007; height above the board estimated |
| TXM-433-LR | RF_Module_TXM-433-LR | Drawn from TE drawing TXM-FFF-LR rev A; small parts estimated |
| UE27AC54100 | USB_A_Female_UE27AC54100 | Drawn from Amphenol drawing P-UE27-ACX4-X0X rev H |
| UJ2-MBH-1-SMT-TR | USB_Mini_B_Female_UJ2-MBH-1-SMT-TR | KiCad: `USB_Mini-B_Lumberg_2486_01_Horizontal` |
| UJ2-MIBH-4-SMT-TR | USB_Micro_B_Male_UJ2-MIBH-4-SMT-TR | Drawn from Same Sky UJ2-MIBH-4-SMT datasheet |
| UP2-AH-1-TH | USB_Male_A_UP2-AH-1-TH | Drawn from Same Sky UP2-AH-TH datasheet |
| UX60-MB-5ST | USB_Mini_B_Female_UX60-MB-5ST | Drawn from Hirose UX series datasheet, 2002.11 |
| V7805-1000 | 3-SIP_Module_V7805-1000 | Drawn from CUI V78-1000 datasheet, 09/22/2021 |
| V7805-500 | 3-SIP_Module_V7805-500 | Drawn from CUI V78-500 datasheet, 04/09/2024 |
| VAOS-C402S9-BW/50 | LED_7Seg_VAOS-C402S9-BW_50 | Drawn from VCC VAOS-C402S9-BW/50 datasheet |
| VAOS-C561S9-BW/43 | DIP-10_W10.16mm | Black face, white segments; VCC VAOS-C561S9-BW/43 datasheet |
| VEML6070 | OPLGA-6_VEML6070 | Drawn from Vishay document 84277, Rev. 1.6 |
| VL53L0CXV0DH/1 | VL53L0CXV0DH_1 | Drawn from ST DS11555, Rev 6 |
| VL6180XV0NR/1 | LGA-12_4.8x2.8_VL6180 | Drawn from ST DocID026171, Rev 7 |
| W25Q32JVSSIQ TR | SOIC-8_W5.6mm | KiCad: `SOIC-8_5.3x5.3mm_P1.27mm` |
| WF111-E-V1 | WIFI_Module_WF111-E-V1 | Drawn from Bluegiga WF111 datasheet; connector position estimated |
| WF121-A-V2 | WIFI_Module_WF121-A-V2 | Drawn from Bluegiga WF121 datasheet, version 1.4.9 |
| WIZ810MJ | WizNet_Module_WIZ810MJ | Drawn from WIZnet WIZ810MJ datasheet, version 1.3 |
| WIZ820IO | Mag_Jack_Module_WIZ820IO | Drawn from WIZnet WIZ820io User Manual V1.0; heights estimated |
| WP154A4SUREQBFZGC | LED_RGB_WP154A4SUREQBFZGC | KiCad: `LED_D5.0mm-4_RGB` |
| WRL-13678 | Wifi_Module_ESP8266_WRL-13678 | Drawn from SparkFun's ESP8266 guide for WRL-13678; heights and the positions of the parts estimated |
| WT12-A-AI5 | Bluetooth_Module_WT12-A-AI5 | Drawn from Bluegiga WT12 datasheet 3.1 |
| WT32I-A-AI6 | Bluetooth_Module_WT32I-A-AI6 | Drawn from Silicon Labs WT32i datasheet |
| XB24-API-001 | XBEE-20_THT | Drawn from Digi XBee user guide; printed antenna |
| XB24CAWIT-001 | XBEE-20_THT_Whip (new) | Drawn from Digi XBee user guide; wire antenna |
| XB24CZ7PIT-004 | XBEE-20_THT | Drawn from Digi XBee user guide; printed antenna |
| XB24CZ7UIS-004 | XBEE_and_XBEE-PRO_37_SMD | Drawn from Digi XBee user guide |
| XB24CZ7WIT-004 | XBEE-20_THT_Whip (new) | Drawn from Digi XBee user guide; wire antenna |
| XB2B-WFST-001 | XBEE_PRO-20_THT | Drawn from Digi XBee user guide; RP-SMA connector |
| XB2B-WFWT-001 | XBEE_PRO-20_THT_Whip (new) | Drawn from Digi XBee user guide; wire antenna |
| XBP24-DMSIT-250 | XBEE_PRO-20_THT | Drawn from Digi XBee user guide; RP-SMA connector |
| XBP24CZ7SIT-004 | XBEE_PRO-20_THT | Drawn from Digi XBee user guide; RP-SMA connector |
| XBP9B-DMST-002 | XBEE_PRO-20_THT | Drawn from Digi XBee user guide; RP-SMA connector |
| XBP9B-DMSTB002 | XBEE_PRO-20_THT | Drawn from Digi XBee user guide; RP-SMA connector |
| XBP9B-DMUT-002 | XBEE_PRO-20_THT_UFL (new) | Drawn from Digi XBee user guide; U.FL connector |
| XBP9B-DMWT-002 | XBEE_PRO-20_THT_Whip (new) | Drawn from Digi XBee user guide; wire antenna |
| XBP9B-DPST-001 | XBEE_PRO-20_THT_PCB_Antenna (new) | Drawn from Digi XBee user guide; printed antenna |
| XLH536025.000000I | Oscillator_XLH536025.000000I | KiCad: `Oscillator_SMD_IDT_JS6-6_5.0x3.2mm_P1.27mm` |
| XLH736022.579200I | Oscillator_XLH736022.579200I | Drawn from Renesas XL family datasheet, March 2, 2022 |
| XLL736200.000000I | Oscillator_FXO-LC73 | Drawn from IDT XL family datasheet, September 7, 2018 |

### Removed

- The folder `src/Source_Footprints`. It was a second copy of the footprints, and KiCad does not use it. It also held 8 old footprints that no part used. The footprints are in `digikey-footprints.pretty`.

---

## v2.0.0-HE.1

Compared with DigiKey's library as it was when this fork was made.

Each part has its own row, in part number order. "Checked against" names the document used. Parts without the manufacturer's own pad drawing are listed under "Pins checked; pads match KiCad's footprint" and "Not checked". If a part number is a link, the pad layout changed. The link opens a picture: red is DigiKey's original, green is the layout now, and dashed lines are holes.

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
| 5-1814400-1 | RF_SMA_RightAngle_5-1814400-1 | Signal and ground swapped compared with the symbol | Signal on the center pin | The symbol (signal is the center pin); which drawing was used is not recorded |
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
| [NRF51822-CFAC-R](pad-changes/UFBGA_WLCSP-62.png) (obsolete) | UFBGA_WLCSP-62 | All 62 pads were 0.36 mm too far right of the chip outline, almost one full column. A chip placed by its outline or center would land on the wrong pads | Pads moved 0.36 mm left; outline unchanged | Nordic nRF51822 Product Specification v3.1, page 69 |
| [P120PK-Y25BR10K](pad-changes/Potentiometer_P120PK-Y25BR10K.png) | Potentiometer_P120PK-Y25BR10K | Mounting slots 8.3 mm from the pins | 10 mm | TT Electronics drawing |
| [SL32 2R025](pad-changes/ICL_THT_P7.8mm.png) | ICL_THT_P7.8mm | Both leads drawn in line, 1.2 mm holes | Leads offset 3.9 mm; 1.3 mm holes | Vishay 24508; 7.8 mm assumed to be the diagonal |
| [SN74LVC1G125DCKR](pad-changes/SOT-353.png) | SOT-353 | Pin spacing 0.95 mm | 0.65 mm | TI SN74LVC1G125 datasheet, SCES223U |
| [UJ2-MBH-1-SMT-TR](pad-changes/USB_Mini_B_Female_UJ2-MBH-1-SMT-TR.png) | USB_Mini_B_Female_UJ2-MBH-1-SMT-TR | The two holes for the locating pegs were 0.6 mm too far forward, so the connector could not sit on its pads | Peg holes and body outline moved 0.6 mm back | Same Sky UJ2-MBH-SMT datasheet, 09/12/2024 |

### 🟠 May not fit or solder well

#### Holes too small

Pin positions did not change.

| Part | Footprint | Old hole | New hole | Checked against |
|---|---|---|---|---|
| 28086 | LED_Breakout_Parallax_WS2812B | 0.84 mm | 1.0 mm | Pin order checked by eye; no manufacturer drawing seen for the hole size |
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
| [DFP10112](pad-changes/TCO_5.5mm_Radial.png) | TCO_5.5mm_Radial | 0.85 mm | 1.0 mm | DFP10112 specification drawing from the manufacturer |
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
| [5-1814832-1](pad-changes/RF_SMA_Vertical_5-1814832-1.png) | RF_SMA_Vertical_5-1814832-1 | Center hole was off center by 0.1 and 0.075 mm; now centered | TE drawing C-1814832 rev C |
| [5015](pad-changes/Test_Point_2.67x1.02mm.png) | Test_Point_2.67x1.02mm | Pad enlarged to 3.4 × 1.8 mm; missing courtyard added | Keystone sheet K75p61 (June 2025) |
| [690-005-299-043](pad-changes/USB_Mini_B_Female_690-005-299-043.png) | USB_Mini_B_Female_690-005-299-043 | Pads moved 0.2 mm to line up with the peg holes | EDAC drawing 690-005-299-043, issue 12 |
| [A2235-H (obsolete)](pad-changes/GSM_Module_17.8x16.5mm_A2235-H.png) | GSM_Module_17.8x16.5mm_A2235-H | 3 mm hole under the antenna feed was on the wrong side | Lantronix PMD-00029 Rev B |
| [ATSAMD21G18A-AUT](pad-changes/TQFP-48_7x7mm.png) | TQFP-48_7x7mm | Pads extended past the leads | Microchip SAM D21 datasheet |
| BC9VPC | Battery_Holder_9V_BC9VPC-ND | Screw holes 5.57 → 2.4 mm | MPD BC9VPC drawing, Rev H (2-56 screws) |
| [CC1101RGPR](pad-changes/QFN-20-1EP_4x4mm_RevA.png) | QFN-20-1EP_4x4mm_RevA | Pads extended past the chip; outline 3×3 → 4×4 mm | TI CC1101 datasheet |
| [CONSMA001-SMD-G](pad-changes/RF_SMA_Receptical_Vertical_CONSMA001-SMD-G.png) | RF_SMA_Receptical_Vertical_CONSMA001-SMD-G | Ground pads enlarged and moved out; center pad centered | Linx drawing |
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
| ATMEGA328-PU | DIP-28_W7.62mm | Body outline centered on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| ATMEGA328P-PU | DIP-28_W7.62mm | Body outline centered on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| AU-Y1006-3 | USB_A_Female_AU-Y1006-3 | Outline 0.6 mm longer at the back; front lip added; pads unchanged | Assmann drawing AU-Y1006-3 |
| B2B-PH-K-S(LF)(SN) | PinHeader_1x2_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| [B2B-PH-SM4-TB(LF)(SN)](pad-changes/PinHeader_1x2_P2mm.png) | PinHeader_1x2_P2mm | One mounting pad moved 0.2 mm | JST PH drawing |
| B2B-XH-A(LF)(SN) | PinHeader_1x2_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle. Also 0.5 mm shorter at one end; pads unchanged | JST XH datasheet |
| B3B-PH-K-S(LF)(SN) | PinHeader_1x3_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| B3B-XH-A(LF)(SN) | PinHeader_1x3_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| B4B-PH-K-S(LF)(SN) | PinHeader_1x4_P2mm_Drill1mm | Outline moved 0.55 mm; the pins are not in the middle; pads unchanged | JST PH datasheet |
| B4B-XH-A(LF)(SN) | PinHeader_1x4_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| B5B-XH-A(LF)(SN) | PinHeader_1x5_P2.5mm_Drill1.1mm | Outline moved 0.53 mm; the pins are not in the middle; pads unchanged | JST XH datasheet |
| CD14538BE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4050BE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4052BE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD4053BE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CD74HC4051E | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| CPC1002NTR | SOP-4_W3.81mm | Outline 4.9 → 4.1 mm long; pads unchanged | IXYS CPC1002N datasheet |
| CPC1017NTR | SOP-4_W3.81mm | Outline 4.9 → 4.1 mm long; pads unchanged | IXYS CPC1002N datasheet |
| GSB443T33HR | USB_Micro_A_3.1_Female_GSB443T33HR | Outline moved 1.07 mm forward; 0.6 mm front lip added; pads unchanged | Amphenol drawing GSB443T33HR rev D |
| ICL7107CPLZ | DIP-40_W15.24mm | Body outline centered on the pins and set to the largest body size, 53.21 × 14.73 mm; holes unchanged | Renesas E40.6 |
| KBP04G | SIP-4_W3.81mm | Outline moved 0.8 mm; the leads are not in the middle; pads unchanged | Diodes KBP005G–KBP10G datasheet, Rev 13-2 |
| L293D | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| L293DNE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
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
| LTV-847 | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| MAX232N | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| MAX3232CPE+ | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [MB6S](pad-changes/TO-269AA.png) | TO-269AA | Pads enlarged to 2.1 × 1.55 mm | onsemi MB8S/D Rev 5, case 751EP |
| [MB6S-TP](pad-changes/TO-269AA.png) | TO-269AA | Pads enlarged to 2.1 × 1.55 mm | MCC MB05S–MB10S datasheet; the pads cover its layout |
| MCP23008-E/P | DIP-18_W7.62mm | Body outline centered on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| MCP23017-E/SP | DIP-28_W7.62mm | Body outline centered on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| MCP23018-E/SP | DIP-28_W7.62mm | Body outline centered on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
| MCP3008-I/P | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [MPL115A1](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL115A1 datasheet, Rev 8, figure 11 |
| [MPL3115A2](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL3115A2 datasheet, Rev 5.1, figure 12 |
| [MPL3115A2R1](pad-changes/TLGA-8_3x5.png) | TLGA-8_3x5 | Pads 0.95 → 1.05 mm long; missing courtyard added | NXP MPL3115A2 datasheet, Rev 5.1, figure 12 |
| [MPU-9250](pad-changes/QFN-24-1EP_3x3mm.png) | QFN-24-1EP_3x3mm | Center pad turned 90°; outer pads 0.25 → 0.20 mm wide | InvenSense PS-MPU-9250A-01 |
| [MS580314BA01-00](pad-changes/Altimeter_MS580314BA.png) | Altimeter_MS580314BA | The longer pad is pin 3, not pin 7 | TE MS5803-14BA datasheet |
| MSP430G2553IN20 | DIP-20_W7.62mm | Body outline centered on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| [NL-SW-LTE-GELS3-C](pad-changes/Cellular_Modem_NL-SW-LTE-GELS3-C.png) | Cellular_Modem_NL-SW-LTE-GELS3-C | Pin rows 21.88 → 22.00 mm apart | NimbeLink datasheet |
| OKI-78SR-5/1.5-W36-C | SIP-3_P2.54mm_OKI-78SR-5_1.5-W36-C | Outline 10.9 × 9.3 → 10.4 × 7.6 mm; the pins are not in the middle; pads unchanged | Murata OKI-78SR datasheet MDC_OKI-78SR-W36.C01 |
| OSTTC020162 | Term_Block_1x2_P5mm | Body outline now 3.0 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX0162 rev A |
| OSTTC022162 | Term_Block_1x2_P5.08MM | Body outline now 3.1 mm past the end pins, 4.2 mm behind and 3.3 mm in front (wire side); holes unchanged | On Shore OSTTCXX2162 rev A |
| OSTTC023162 | Term_Block_1x2_P10.16mm | Body outline corrected to 16.16 × 7.5 mm, with the wire side 3.3 mm from the pins; holes unchanged | No manufacturer drawing exists for this part. Body and hole size from On Shore OSTTCXX0162 rev A, same family; hole spacing confirmed by hand |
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
| PIC16F628A-I/P | DIP-18_W7.62mm | Body outline centered on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| PIC16F690-I/P | DIP-20_W7.62mm | Body outline centered on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| PIC16F877A-I/P | DIP-40_W15.24mm | Body outline centered on the pins and set to the largest body size, 53.21 × 14.73 mm; holes unchanged | Renesas E40.6 |
| PRT-13612 | Thermocouple_Connector_PCC-SMP-K | Outline moved 1.1 mm back; pads unchanged | Omega PCC-SMP drawing |
| [RA49B14B](pad-changes/Headphone_Jack_6.35mm_RA49B14B.png) | Headphone_Jack_6.35mm_RA49B14B | Pins moved 0.2 mm | Switchcraft drawing |
| RB1-125BAG1A | RJ45_Female_RB1-125BAG1A | Outline 1.1 mm shorter at the front; pads unchanged | UDE drawing RB1-125BAG1A rev XA |
| SG3525AN | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SJ-3523-SMT-TR | Switch_Slide_11.6x4mm_SJ-3523-SMT | Outline moved 0.9 mm forward; pads unchanged | Same Sky SJ-352X-SMT datasheet, 04/15/2025 |
| SJ1-3523N | Headphone_Jack_3.5mm_SJ1-3523N | Outline 0.5 mm longer at the front; pads unchanged | Same Sky SJ1-352XN datasheet, 09/12/2024 |
| SN74HC165N | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN74HC595N | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN74LVC245AN | DIP-20_W7.62mm | Body outline centered on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| SN754410NE | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TL494CN | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TLC5916IN | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| TPD1E10B06DPYR | XDFN-2_1x0.60mm | Outline 2.0 → 1.0 mm long; pads unchanged | TI TPD1E10B06 datasheet SLLSEB1G |
| TPIC6B595N | DIP-20_W7.62mm | Body outline centered on the pins and set to the largest body size, 26.92 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| UE27AC54100 | USB_A_Female_UE27AC54100 | Outline 0.75 mm longer at the back; front lip added; pads unchanged | Amphenol drawing P-UE27-ACX4-X0X rev H |
| ULN2003A | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| ULN2003AN | DIP-16_W7.62mm | Body outline centered on the pins and set to the largest body size, 19.69 × 7.11 mm; holes unchanged | TI drawing N (R-PDIP-T**) for length, Microchip C04-007B for width |
| ULN2803A | DIP-18_W7.62mm | Body outline centered on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| ULQ2803A | DIP-18_W7.62mm | Body outline centered on the pins and set to the largest body size, 23.37 × 7.11 mm; holes unchanged | Microchip C04-007B |
| VAOS-C402S9-BW/50 | LED_7Seg_VAOS-C402S9-BW_50 | Outline 6.6 × 19.3 → 9.8 × 18.7 mm; pads unchanged | VAOS-C402S9-BW/50 datasheet |
| WIZ810MJ | WizNet_Module_WIZ810MJ | Outline 5.5 mm longer at the network jack end; pads unchanged | WIZnet WIZ810MJ datasheet, section 4 |
| [WIZ820IO](pad-changes/Mag_Jack_Module_WIZ820IO.png) | Mag_Jack_Module_WIZ820IO | Pins moved up to 0.09 mm; holes 0.89 → 1.0 mm | WIZnet user manual |
| X000048 | DIP-28_W7.62mm | Body outline centered on the pins and set to the largest body size, 35.56 × 7.49 mm; holes unchanged | Microchip 28-lead SPDIP drawing in the MCP23017 datasheet |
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

The pins of these parts now match the manufacturer's datasheet, but we have not seen the manufacturer's own pad drawing.

| Part | Footprint | What we know |
|---|---|---|
| DS2413P+ | LSOJ-6_W3.76mm | This is the TSOC version. Pads are the same as KiCad's TSOC-6 footprint, which KiCad says is based on Maxim land pattern 90-0321. The TDFN version, DS2413Q+T&R, needs a different footprint |
| MAX31865ATP+ | TQFN-20-1EP_5x5mm | Pads agree with KiCad's footprint, which KiCad says is based on Maxim drawing 21-0140 (T2055-5) |

### ⚪ Not checked

| Part | Footprint | What we know |
|---|---|---|
| E8199-001-01 (obsolete) | USB_A_Female_E8199-001-01 | **Not compared with anything.** The part is no longer made and we found no manufacturer drawing. Compare the footprint with the part before you order a board |

Some rows above also name a limit in the "Checked against" column, such as "lead size not given".

### Part status

Apart from the parts under "Renamed", labels such as Active and Obsolete are DigiKey's from the original library.
They may be out of date, so check that a part is still sold before you use it.

### Added

- KiCad 10 version of the library. The main conversion is by Damien LaRocque (DigiKey pull request 180); the `src` folder was converted here. The older `.lib` files are kept.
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
| Symbol BC118_1103394 | BC118_1103394_Obsolete | End of life; listed under the manufacturer's end-of-life modules ([Sierra Wireless product page](https://dev-source.sierrawireless.com/devices/wifi-bluetooth-modules/bc118)) |
| Symbol BC127-1103383 | BC127-1103383_Obsolete | Obsolete (a SparkFun forum post of November 2022 gives final orders by the end of 2022; no manufacturer notice could be opened) |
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
