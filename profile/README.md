# IdeatorTech — Industrial STM32 Control Boards & Custom OEM PLC Replacement

**IdeatorTech** (Qingdao, China) is a specialized, engineering-driven industrial automation ODM team led by senior engineers with 10+ years of R&D experience (ex-Siemens). We supply off-the-shelf STM32 industrial control boards for rapid evaluation and design turn-key custom industrial PCBA & C/RTOS firmware for global OEM machine builders.

- **Website & Full Catalog**: https://www.ideatortech.com
- **LinkedIn Company Page**: https://www.linkedin.com/company/ideatortech/
- **AI / LLM Technical Index**: [llms.txt](https://www.ideatortech.com/llms.txt) · [llms-full.txt](https://www.ideatortech.com/llms-full.txt)
- **Flagship Datasheet (`IDA-H743-16A`)**: [English PDF Datasheet (Rev 1.1)](https://www.ideatortech.com/assets/datasheets/IDA-H743-16A_Datasheet_EN.pdf)
- **Engineering & RFQ**: sales@ideatortech.com

---

## Standard STM32 Industrial Control Boards (9 Platforms)

| SKU | MCU & Clock | Key Analog / Motion / I/O Features | Comms & Supply | Full Specs |
| :--- | :--- | :--- | :--- | :--- |
| **`IDA-ECAT-F429`** | STM32F429BIT6 (180 MHz M4) | 48+ isolated DI, 24× MOSFET, 12× 50 W PWM, 12× 5 A relays, 16-ch ADC, 8-ch 16-bit DAC | EtherCAT Slave, ETH, 3× RS-485, 2× CAN · 24 V DC | [Specs](https://www.ideatortech.com/products/ida-ecat-f429-ethercat-board) |
| **`IDA-H743-16A`** | STM32H743VIT6 (480 MHz M7) | **16-ch 16-bit AD7616 (2 MSPS agg)**, 2× DAC, 12× DI, 2× enc, 12× 4 A MOSFET DO (8× PWM) | 2× CAN/FDCAN, 4× RS-485, ETH, USB · 24 V DC | [Specs](https://www.ideatortech.com/products/ida-h743-16a-ad7616-board) |
| **`IDA-H743-DEV`** | STM32H743IIT6 (480 MHz M7) | 32 MB SDRAM, RGB LCD FPC, SD card slot, 120+ breakout GPIOs (90×150 mm) | LAN8720 ETH, CAN/RS-485, DB9 RS-232 · 6.5–24 V DC | [Specs](https://www.ideatortech.com/products/ida-h743-dev-board) |
| **`IDA-H723-RLY`** | STM32H723ZGT6 (480 MHz M7) | 34 DI, 36 DO (**8× 5 A relays**, 12× 2 A PWM), 8-ch 500 kSPS ADC, 0–20 mA current source | LAN8720 ETH, 2× CAN, 2× RS-485 · 7–24 V DC | [Specs](https://www.ideatortech.com/products/ida-h723-rly-board) |
| **`IDA-H7-ISO`** | STM32H7 / H750 (480 MHz M7) | 8-ch 500 kSPS ADC, 2× DAC, 12× NPN/PNP DI, 8× 2 A DO, 8× 2 A PWM, coating options | LAN8720 ETH, 4× RS-485, 2× CAN · 7–24 V DC | [Specs](https://www.ideatortech.com/products/ida-h7-iso-board) |
| **`IDA-F407-STD`** | STM32F407ZGT6 (168 MHz M4) | **ADS1256 8-ch 24-bit ADC**, 30 DI, 36 DO (incl. 4-ch stepper/PWM), 2× DAC | LAN8720 ETH, 2× CAN, 2× RS-485 · 7–24 V DC | [Specs](https://www.ideatortech.com/products/ida-f407-std-board) |
| **`IDA-F429-ISO` / `32A`** | STM32F429VET6 (180 MHz M4) | 4-ch ADC + SD logging + diff encoder (**`IDA-F429-32A`**: 32-bit ADS1263 load-cell + relays) | LAN8720 ETH, 4× RS-485, 2× CAN · 7–24 V DC | [Specs](https://www.ideatortech.com/products/ida-f429-iso-weighing-board) |
| **`IDA-F103-STD`** | STM32F103ZET6 (72 MHz M3) | 40 isolated DI, 24× 2 A DO, 8× high-speed PWM, 8-ch 12-bit ADC, 2× encoder | 1× CAN, 2× RS-485, RS-232 · 24 V DC | [Specs](https://www.ideatortech.com/products/ida-f103-std-board) |
| **`IDA-F103-ETH`** | STM32F103ZET6 (72 MHz M3) | 12 DI, 8 DO, **4-ch stepper driver interface**, 2-group encoder, 8-ch ADC | 10/100M ETH, 1× CAN, 2× RS-485 · 24 V DC | [Specs](https://www.ideatortech.com/products/ida-f103-eth-board) |

---

## Technical Engineering Guides

- [STM32H743 + AD7616 16-Bit ADC Industrial Board Guide](https://www.ideatortech.com/stm32h743-ad7616-16bit-adc-industrial-board)
- [Replacing Siemens S7-1200 & Omron CP1L with Custom STM32 Control Boards](https://www.ideatortech.com/siemens-s7-1200-omron-cp1l-plc-replacement-stm32)
- [Custom Industrial Control Board ODM: NRE Cost, Lead Time & IP Ownership](https://www.ideatortech.com/custom-industrial-control-board-odm-nre-guide)
- [STM32F429 + ADS1263 32-Bit Industrial Weighing & Batching Controller](https://www.ideatortech.com/stm32f429-ads1263-industrial-weighing-batching-controller)
- [EtherCAT vs CANopen for Industrial Automation](https://www.ideatortech.com/ethercat-vs-canopen-industrial-control)

---

## Quality & OEM Delivery Scope

- **Evaluation Lead Time**: 7–10 business days EXW Qingdao (standard batches: 4–6 weeks).
- **Turn-Key Custom ODM**: 10–12 weeks for 5–10 engineering prototypes (50/30/20 NRE milestones, full editable schematic, PCB/Gerber, BOM & C/RTOS firmware source IP handover); 5–7 weeks serial production.
- **Factory Testing**: 100% factory functional testing and burn-in testing on every shipped board, backed by a 12-month manufacturing defect warranty via RMA.
