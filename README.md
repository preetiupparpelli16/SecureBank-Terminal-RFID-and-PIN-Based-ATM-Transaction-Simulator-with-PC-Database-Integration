# SecureBank Terminal

## RFID and PIN-Based ATM Transaction Simulator with PC Database Integration

SecureBank Terminal is an embedded ATM simulator using the LPC2148 ARM7 microcontroller, RFID authentication, keypad PIN verification, and 16×2 LCD interfacing. It communicates with a Linux-based PC application through UART for database integration and supports balance inquiry, deposits, withdrawals, PIN changes, and mini statements.

**Project Type:** Embedded Systems + UART Serial Communication + C/Linux
**Main Controller:** LPC2148 (ARM7TDMI-S)
**Firmware IDE:** Keil µVision (project files included)
**PC Software:** C program compiled with GCC on Linux
## Contents

## Table of Contents

1. [Features](#features)
2. [System Architecture](#system-architecture)
3. [Hardware and Peripherals](#hardware-and-peripherals)
4. [Pin Connections](#pin-connections)
5. [How It Works](#how-it-works)
6. [Menu and Keypad Operation](#menu-and-keypad-operation)
7. [Serial Communication Protocol](#serial-communication-protocol)
8. [Project Structure](#project-structure)
9. [Setup and Running](#setup-and-running)
10. [User Database Format](#user-database-format)
11. [Transaction Log](#transaction-log)
12. [Troubleshooting](#troubleshooting)
13. [Limitations and Security Note](#limitations-and-security-note)


##  Features
- RFID card detection and user authentication.
- PIN verification for secure ATM access.
- Masked PIN input on 16×2 LCD display.
- Balance inquiry, deposit, and withdrawal operations.
- Mini statement generation.
- PIN change functionality.
- Account status management (active/blocked).
- UART communication between LPC2148 and PC.
- Transaction records stored in PC database files.

##  System Architecture
## Hardware Block Diagram
<img width="492" height="382" alt="block-diagram" src="https://github.com/user-attachments/assets/6ec0e9ba-b4ca-436d-be29-fab1dd89d1e1" />

The diagram shows the LPC2148 interfacing with the 4×4 matrix keypad, RFID reader, LCD, buzzer, and Linux PC through the UART0/MAX232 serial link. The RFID reader communicates with the controller through UART1.

              +-------------+
              |  RFID Card  |
              +-------------+
                     |
                     v
              +-------------+
              | RFID Reader |
              +-------------+
                     |
                     v
              +-------------+
              | UART1 (TTL) |
              +-------------+
                     |
                     v
        +---------------------------+
        |       LPC2148 ARM7        |
        |                           |
        | - RFID Authentication     |
        | - PIN Verification        |
        | - ATM Menu Control        |
        | - Transaction Handling    |
        +---------------------------+
             |          |          |
             |          |          |
             v          v          v
       +---------+  +---------+  +-------------+
       | Keypad  |  |  LCD    |  | ATM State  |
       | PIN     |  | Display |  | / Menu     |
       +---------+  +---------+  +-------------+
                     |
                     v
              +-------------+
              | UART0 (TTL) |
              +-------------+
                     |
                     v
          +-------------------+
          | MAX232 / USB-UART |
          +-------------------+
                     |
                     v
          +-------------------+
          |    Linux PC       |
          |  PC Application   |
          |    pc_main.c      |
          +-------------------+
                 |       |
                 |       |
                 v       v
        +-------------+  +----------------+
        |  users.txt  |  | transactions.txt|
        | User Data   |  | Transaction Log|
        +-------------+  +----------------+

The LPC2148 firmware reads the card, collects keypad input, and displays messages. It sends protocol requests over UART0 to the Linux program. The Linux program checks the card/PIN and account status, processes transactions, updates users.txt, and appends transaction records to transactions.txt. It sends a response back to the microcontroller for display.

## Hardware and Peripherals

| Component | Purpose |
|---|---|
| LPC2148 Development Board | Runs embedded firmware and controls peripherals |
| RFID Reader and RFID Card/Tag | Reads card identifier for user/account authentication |
| 4×4 Matrix Keypad | Used for PIN entry, amount input, and menu selection |
| 16×2 Character LCD (HD44780 Compatible) | Displays prompts, menus, balances, and transaction details |
| MAX232 Level Converter | Converts UART logic signals to/from RS-232 voltage levels |
| USB-to-TTL UART Adapter | Connects MCU UART signals directly to PC USB port |
| Linux PC/Laptop | Runs account database and transaction management application |
| Jumper Wires and Power Supply | Provides hardware connections and required power |

## 🔌 MAX232 – Where It Is Used

The LPC2148 UART pins use logic-level UART signals. A traditional RS-232 serial port uses different voltage levels and polarity, so a MAX232 is placed between the MCU UART and an RS-232 interface.

**Important:** Do not connect an RS-232 voltage-level signal directly to an LPC2148 UART pin.

If a USB-to-TTL UART adapter is used, connect its logic-level TX/RX/GND appropriately; a MAX232 is generally not needed between the adapter and the MCU.

Confirm the voltage level supported by the adapter and board before connecting.

## 🔌 Pin Connections

The following pin assignments are taken from the project source definitions. Confirm the exact pin mapping and board wiring before powering the circuit.

### 1. 16×2 LCD — 8-bit Interface

The LCD driver writes the data byte to IOPIN0 starting at bit 16. The control-pin definitions are in `mcu/lcd_defines.h`.

| LCD Signal | LPC2148 Pin | Project Definition |
|---|---|---|
| D0–D7 | P0.16–P0.23 | `LCD_DATA 16` (8-bit data bus) |
| RS | P0.5 | `LCD_RS 5` |
| R/W | P0.6 | `LCD_RW 6` |
| Enable (E) | P0.4 | `LCD_EN 4` |
| VSS / VDD | GND / suitable supply | Follow the LCD module specification |
| V0 / Contrast | Contrast circuit/potentiometer | Adjust for readable text |

## 2. 4×4 Matrix Keypad

The keypad uses Port 1 pins, as defined in `mcu/KPM_defines.h`.

| Keypad Lines | LPC2148 Pins |
|---|---|
| Row 0 | P1.16 |
| Row 1 | P1.17 |
| Row 2 | P1.18 |
| Row 3 | P1.19 |
| Column 0 | P1.20 |
| Column 1 | P1.21 |
| Column 2 | P1.22 |
| Column 3 | P1.23 |

### Keypad Key Lookup Table

The key lookup table in `mcu/KPM.c` is:

```text
1   2   3   A
4   5   6   B
7   8   9   *
C   0   =   E
```

The firmware uses numeric keys for PIN/amount input and the configured control keys for backspace, confirmation, and exit. The exact action depends on the current screen.
## 3. UART0 – LPC2148 to Linux PC

UART0 provides serial communication between the LPC2148 microcontroller and the Linux PC. It is used to transmit ATM-related requests and receive responses from the PC application.

### UART0 Pin Connections

| Signal | LPC2148 Pin | Connection Details |
|---|---|---|
| TXD0 | P0.0 | Connected to the RX pin of the external interface |
| RXD0 | P0.1 | Connected to the TX pin of the external interface |
| GND | GND | Shared ground between both devices |

### UART0 Configuration

The firmware enables UART0 through the `PINSEL0` register and configures the baud-rate divisor in `mcu/uart0_pc.c`.

The PC-side serial communication settings are:

| Parameter | Configuration |
|---|---|
| Baud Rate | 9600 bps |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Communication Mode | 8-N-1 |

## 4. UART1 – RFID Reader to LPC2148

The RFID reader communicates with the LPC2148 microcontroller through UART1. The interface is implemented in `mcu/rfid_uart1.c`.

### Pin Connections

| Signal | LPC2148 Pin | Connection |
|---|---|---|
| TXD1 | P0.8 | Connect to the RFID reader's RX pin if the reader requires commands from the MCU |
| RXD1 | P0.9 | Connect to the RFID reader's TX pin |
| GND | GND | Connect to the reader's GND for a common ground |

### UART Communication

UART communication uses crossed connections:

- **Reader TX → MCU RXD1:** Receives card data from the RFID reader.
- **MCU TXD1 → Reader RX:** Sends commands to the reader, if required.
- **GND → GND:** Provides a common ground.

For a reader that only transmits card IDs, the TX-to-RX connection and common ground may be sufficient.

### Firmware and Data Format

The firmware expects a framed card value and validates an **8-digit identifier**. If the RFID reader uses a different output format, the firmware may need to be modified.

## 5. Connections Overview

- Connect all grounds together wherever the interfaces require a common reference.
- Cross-connect TX and RX between UART devices:
  - TX of Device 1 → RX of Device 2
  - RX of Device 1 → TX of Device 2
- Do not connect two TX outputs together.
- Before testing, verify the LPC2148 board's pin multiplexing, voltage levels, and peripheral clock configuration.
- The source code is the reference for the current pin definitions. This README cannot verify undocumented physical wiring.

##  How It Works

The RFID and PIN-Based ATM system uses an LPC2148 microcontroller and a Linux-based PC application to perform secure account operations. The MCU handles RFID card detection, keypad input, and LCD display, while the PC application manages authentication, account validation, and database operations.

### 1. Idle / Card Scan

The firmware waits for the RFID reader to detect a card and provide its card ID.

### 2. Card Verification

- The MCU receives the card ID through UART1.
- The card ID is sent to the Linux PC application.
- The PC checks whether the card exists in the database and whether its account is active.
- If the card is valid, the system proceeds to PIN entry.

### 3. PIN Entry

- The LCD prompts the user to enter a PIN.
- The user enters the PIN using the keypad.
- The firmware sends the card ID and entered PIN to the PC application.

### 4. Authentication

The PC application validates the entered PIN and account status.

- If authentication is successful, the user can access the ATM menu.
- If authentication fails, access is denied.

### 5. Operation Selection

After successful authentication, the LCD displays the available ATM operations.

The user selects an operation using the keypad:

- Balance Enquiry
- Deposit
- Withdrawal
- Mini Statement
- PIN Change

### 6. Request Processing

The MCU sends the selected operation and the required amount (if applicable) to the Linux PC application for processing.

### 7. Database Update

The PC application performs the following operations:

- Validates the requested transaction.
- Updates the account balance for deposits and withdrawals.
- Saves the updated account information.
- Records deposit and withdrawal activities in the transaction history.

### 8. Result Display

The PC application sends the operation result back to the LPC2148 microcontroller.

The MCU receives the response and displays the transaction status or account information on the LCD.

### 9. Exit / Return to Card Scan

After completing an operation, the user can return to the ATM menu or end the session.

When the session ends, the firmware returns to the initial card-scan screen according to its current key-handling logic.

### System Communication Overview

- **RFID Reader → LPC2148:** Sends the card ID through UART1.
- **LPC2148 → Linux PC:** Sends card details, PIN, and transaction requests.
- **Linux PC → Database:** Validates users and processes account operations.
- **Linux PC → LPC2148:** Sends authentication and transaction responses.
- **LPC2148 → LCD:** Displays prompts, account information, and transaction results.

##  Menu and Keypad Operation

The firmware menu is divided into two pages. The user can navigate between menu options and perform ATM operations using the 4x4 keypad.

### Keypad Operations

| Key | Operation |
|---|---|
| 1 | Balance Inquiry |
| 2 | Deposit |
| 3 | Withdrawal |
| 4 | Next menu page / Back to previous page |
| 5 | Mini Statement (Second page) |
| 6 | PIN Change (Second page) |
| * | Exit session / Return to card scanning, depending on the screen |
| B | Backspace during numeric entry |
| E | Confirm numeric input or perform the screen's configured exit action |

The exact behavior of E and * is screen-dependent. If your physical keypad labels differ from the lookup table in KPM.c, update the lookup table or wiring accordingly.

##  Serial Communication Protocol
The firmware and PC program exchange text messages over UART0. Messages use $ as the end marker.

### Message Formats

| Message | Description |
|---|---|
| `#CARD:12535708$` | Sends the RFID card ID to the PC application. |
| `#CARD:12535708#PIN:1234$` | Sends the card ID along with the entered PIN for authentication. |
| `#TXN:BALANCE#REQ$` | Requests the account balance. |
| `#TXN:DEPOSIT#AMOUNT:100$` | Requests a deposit of 100. |
| `#TXN:WITHDRAW#AMOUNT:200$` | Requests a withdrawal of 200. |

### Protocol Structure

- `#CARD:` – Identifies an RFID card message.
- `#PIN:` – Indicates the entered PIN.
- `#TXN:` – Identifies an ATM transaction request.
- `BALANCE` – Requests the account balance.
- `DEPOSIT` – Indicates a deposit operation.
- `WITHDRAW` – Indicates a withdrawal operation.
- `#AMOUNT:` – Specifies the transaction amount.
- `$` – Indicates the end of a message.

## PC to MCU Communication 

The Linux-based PC application sends response messages to the LPC2148 microcontroller through UART communication. These responses indicate card verification status, PIN authentication results, and transaction details.

### Response Message Formats

| Response Message | Description |
|---|---|
| `@OK$` | Indicates successful card verification or operation. |
| `@ERR#INVALID_CARD$` | Indicates that the RFID card is not registered or valid. |
| `@ERR#INVALID_PIN$` | Indicates that the entered PIN is incorrect. |
| `@OK#BALANCE:7500.00$` | Indicates successful balance inquiry and returns the available balance. |

### Response Format Explanation

- `@` – Indicates the beginning of a response message.
- `OK` – Indicates a successful response.
- `ERR` – Indicates an error response.
- `INVALID_CARD` – Indicates an invalid RFID card.
- `INVALID_PIN` – Indicates incorrect PIN authentication.
- `BALANCE:` – Contains the account balance information.
- `$` – Indicates the end of the response message.

## Project Structure
```text
ARM_majorproject/
├── linux/
│   ├── pc_main.c          # PC-side ATM/account and transaction logic
│   ├── uart.c             # Linux serial-port helper functions
│   ├── uart.h             # UART helper declarations
│   ├── users.txt          # Demo account records
│   └── transactions.txt   # Transaction history/log
│
└── mcu/
    ├── main.c             # MCU application/state-machine source
    ├── demo.c             # Firmware variant
    ├── demo_fixed.c       # Updated firmware variant
    ├── rfid_uart1.c       # RFID reader UART1 driver/interrupt
    ├── uart0_pc.c         # UART0 PC communication functions
    ├── uart0_pc.h
    ├── KPM.c              # Keypad driver and numeric input
    ├── KPM.h
    ├── KPM_defines.h      # Keypad pin definitions
    ├── lcd.c              # LCD driver
    ├── lcd.h
    ├── lcd_defines.h      # LCD pin/command definitions
    ├── delay.c
    ├── delay.h
    ├── define.h
    ├── types.h
    ├── Startup.s          # Startup code
    └── project.uvproj     # Keil µVision project
```
The archive may also include generated build files (.hex, .axf, .o, .map, .dep, .crf, .lst, .htm, .plg) and IDE backup files. These are build artifacts, not all required for understanding the source. The source files listed above are the main files to read first.

## Setup and Running

### A. Build and run the Linux PC application

1. Use a Linux machine (or a Linux environment with access to the serial device).

2. Connect the LPC2148 UART0 through a compatible USB-to-TTL adapter or MAX232 plus a compatible serial interface.

3. Find the serial device, for example:

```bash
ls /dev/ttyUSB*
ls /dev/ttyACM*
```

4. Open a terminal in the linux directory:

```bash
cd ARM_majorproject/linux
gcc pc_main.c uart.c -o pc_main
```

5. Run the program with the actual serial-device path:

```bash
./pc_main /dev/ttyUSB0
```

Replace /dev/ttyUSB0 with the correct device on your computer. If permission is denied, check your Linux serial-port permissions and group membership.

6. Keep users.txt in the program's working directory because the program opens it by filename. The same applies to transactions.txt.

### B. Build and flash the LPC2148 firmware

1. Open `mcu/project.uvproj` in Keil µVision with a compatible ARM7/LPC2148 toolchain and device support installed.

2. Review the project target and startup settings.

3. Confirm the selected application source. The archive contains multiple firmware variants (main.c, demo.c, and demo_fixed.c); do not compile multiple files that each define the same application entry point. Select the intended version and ensure its required driver files are included.

4. Build the project and resolve compiler/linker errors.

5. Program the resulting firmware onto the LPC2148 board using a compatible programmer/ISP workflow.

6. Verify the RFID reader, keypad, LCD, UART wiring, baud rate, and clock configuration.

7. Start the Linux PC program, then power/reset the MCU and test with a demo card.

**Build note:** This README documents the supplied source layout; it does not claim that every firmware variant builds without modification. Select and test one matching MCU firmware version and PC protocol version together.

##  User Database Format

The PC application reads users.txt. Each record is one line with fields separated by |:

```text
CARD_ID|PIN|NAME|BALANCE|STATUS|FAILED_ATTEMPTS
```

Example format:

```text
12535708|1234|Demo User|7500.00|ACTIVE|0
87654321|6789|Test User|2500.50|ACTIVE|0
```

Field meanings:

| Field | Description |
|---|---|
| CARD_ID | RFID card identifier |
| PIN | Demo PIN |
| NAME | Account holder's display name |
| BALANCE | Account balance used by the simulator |
| STATUS | Account status such as ACTIVE or BLOCKED |
| FAILED_ATTEMPTS | Failed PIN attempt counter |

These are demo credentials only. Change the sample values before sharing the repository publicly if they represent real people or real credentials. Do not store real banking PINs or sensitive account data in this file.

##  Transaction Log

The PC application appends transaction records to transactions.txt. The basic record format is:

```text
CARD_ID|TRANSACTION_TYPE|AMOUNT
```

Example:

```text
12535708|Deposit|100.00
12535708|Withdraw|200.00
```

The mini-statement reads transaction records and displays recent activity for the currently authenticated card. The precise ordering and supported transaction types depend on the current pc_main.c implementation.

##  Troubleshooting

| Problem | Things to check |
|---|---|
| PC program says the serial device cannot be opened | Confirm the device path, adapter connection, permissions, and that another program is not using the port |
| LCD shows “PC not responding” | Start pc_main first; check UART0 TX/RX crossover, common ground, baud rate, clock/divisor, and `$` message terminators |
| RFID card is not detected | Confirm reader power, UART1 RX/TX mapping, reader baud rate, card-ID format, and interrupt configuration |
| Card is detected but rejected | Check the exact card ID in users.txt, including leading zeros and whitespace |
| PIN always fails | Verify the PIN field, keypad layout, request format, and that MCU and PC firmware versions agree |
| Keypad keys are incorrect | Check row/column wiring and the KPMLUT lookup table in KPM.c |
| LCD text is garbled or missing | Check LCD data/control wiring, contrast, initialization, and power |
| Transactions are not saved | Run the program from the directory containing users.txt, check write permissions, and inspect transactions.txt |
| Build has duplicate-symbol errors | Ensure only one application file (main.c, demo.c, or demo_fixed.c) defines the selected main logic |

##  Limitations and Security Note

This project is intended for academic demonstration and learning.

The database is stored in plain-text files, and demo PINs are not securely protected.

UART messages are not encrypted or authenticated.

The program is not connected to a real banking network and must not be used for real financial transactions.

Before publishing on GitHub, remove real personal information, credentials, local build outputs if not needed, and any private configuration.

Hardware pin assignments and clock-dependent baud-rate divisors must be verified against the exact board and wiring.

## Learning Outcomes

This project demonstrates practical use of:

- ARM7/LPC2148 microcontroller programming in C.
- GPIO and peripheral pin multiplexing.
- UART serial communication and message framing.
- UART receive interrupts for RFID input.
- LCD and matrix-keypad interfacing.
- Embedded state-machine design.
- Linux serial-port programming in C.
- File-based record persistence and transaction logging.
- Debugging communication between embedded firmware and a PC application.

## Author

**UPPARPELLI PREETI**

Embedded Systems Project | ARM7 | LPC2148 | Linux

Developed as part of an academic project to gain practical experience in microcontroller programming, UART communication, and Linux-based applications.

**Thank you for checking out my project!**
