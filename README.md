# Digital Priority-Based Level Comparison Indicator

## Project Information

| Item | Details |
|---|---|
| Course | CSE 2596 – FPGA Programming for IoT |
| Project title | Digital Priority-Based Level Comparison Indicator |
| Group | 5 |
| Section | 25E1L2 |
| FPGA board | Vicharak Shrike Lite |
| HDL | Verilog |
| Main module | `comparator_4bit` |

### Project Members

- Prabhupada Mahapatra (25E113A22) – Project Leader
- Mahesh Prasad Sahoo (25E119B65)
- Aariz Iftikhar (25E109A05)
- Priyanshu Kumar (25E111C03)

**Faculty Mentors:** Dr. Biswaranjan Swain & Dr. Anindita Chakraborty  
**Institution:** ITER, Siksha ‘O’ Anusandhan (Deemed to be University)

---

## 1. Project Introduction

The Digital Priority-Based Level Comparison Indicator is an FPGA-based system that compares two 4-bit binary numbers. Eight switches provide the inputs, and three external LEDs indicate whether A is greater than, less than, or equal to B. The design is implemented in Verilog HDL on the Vicharak Shrike Lite FPGA board.

## 2. Problem Statement

Manual comparison of binary numbers can be time-consuming. This project uses digital logic to compare two 4-bit inputs and indicate their relationship through LEDs.

## 3. Project Objectives

1. Design a 4-bit magnitude comparator using Verilog HDL.
2. Accept two 4-bit inputs using 8 switches.
3. Indicate greater-than, less-than and equal conditions using 3 LEDs.
4. Implement and verify the design on the Vicharak Shrike Lite FPGA board.

## 4. Proposed System and Working Principle

### System-level functional blocks

The system consists of three main parts:

1. **Digital inputs:** Eight switches provide the two 4-bit inputs.
   - A = SW0–SW3
   - B = SW4–SW7
2. **FPGA logic:** The Vicharak Shrike Lite FPGA runs the 4-bit comparator implemented in Verilog RTL.
3. **Digital outputs:**
   - Red: A < B
   - Green: A > B
   - Blue: A = B
   - Onboard LED: ON

### Working principle

1. Enter two 4-bit binary numbers using the switches.
2. The FPGA receives inputs A and B.
3. The comparator evaluates A > B, A < B or A = B.
4. The corresponding LED indicates the result; the onboard LED stays ON.

## 5. Digital Logic Design

The project uses a 4-bit magnitude comparator, binary comparison and the relational operators `>`, `<` and `==`.

The Boolean expressions stated in the project presentation are:

- G = (A > B)
- L = (A < B)
- E = (A == B)

The comparator checks two unsigned 4-bit numbers. Green indicates A > B, red indicates A < B, and blue indicates A = B. Only one comparison output should be active at a time.

### Functional analysis

- A and B are each 4-bit unsigned binary numbers.
- Exactly one comparison condition is true for any input pair.
- The matching external LED indicates the result.
- The onboard LED remains ON.

### Truth-table examples provided

| Input A | Input B | Operation | Output |
|---|---|---|---|
| 0101 (5) | 0011 (3) | A > B | Green LED ON |
| 0011 (3) | 0101 (5) | A < B | Red LED ON |
| 0101 (5) | 0101 (5) | A = B | Blue LED ON |
| 0111 (7) | 0010 (2) | A > B | Green LED ON |

## 6. Hardware and Software Requirements

### Hardware / Bill of Materials

- Vicharak Shrike Lite FPGA board
- 8 input switches
- 3 external LEDs (red, green and blue)
- 1 onboard LED
- 10 kΩ and 330 Ω resistors, as required
- Connecting wires

### Software / Development Tools

- Verilog HDL
- Renesas Go Configure
- RTL design and synthesis tools
- FPGA bitstream generation tools
- I/O Planner for GPIO assignments
- Board documentation

**Note:** Verify board specifications, GPIO pin assignments, voltage compatibility and tool availability before implementation.

## 7. System Architecture and Hardware Interfacing

### Functional architecture

**Input devices:** 8 switches (SW0–SW7)  
**FPGA logic:** Verilog RTL, 4-bit comparator  
**Output devices:** Red / Green / Blue LEDs and onboard LED

### GPIO pin mapping

The following assignments are taken from the supplied I/O Planner screenshots. GPIO numbers and the corresponding package pin numbers are both included.

| Signal | Direction | Component | GPIO | FPGA pin |
|---|---|---|---:|---:|
| `sw0` | Input | Switch SW0 | GPIO10 | 1 |
| `sw1` | Input | Switch SW1 | GPIO11 | 2 |
| `sw2` | Input | Switch SW2 | GPIO08 | 23 |
| `sw3` | Input | Switch SW3 | GPIO09 | 24 |
| `sw4` | Input | Switch SW4 | GPIO14 | 5 |
| `sw5` | Input | Switch SW5 | GPIO15 | 6 |
| `sw6` | Input | Switch SW6 | GPIO12 | 3 |
| `sw7` | Input | Switch SW7 | GPIO13 | 4 |
| `red` | Output | Red LED | GPIO07 | 20 |
| `red_en` | Output enable | Red LED enable | GPIO07 | 20 |
| `green` | Output | Green LED | GPIO01 | 14 |
| `green_en` | Output enable | Green LED enable | GPIO01 | 14 |
| `blue` | Output | Blue LED | GPIO00 | 13 |
| `blue_en` | Output enable | Blue LED enable | GPIO00 | 13 |
| `onboard_led` | Output | Onboard LED | GPIO16 | 7 |
| `onboard_led_en` | Output enable | Onboard LED enable | GPIO16 | 7 |

### Input grouping in the Verilog code

- `A = {sw3, sw2, sw1, sw0}`
- `B = {sw7, sw6, sw5, sw4}`

### Safety checks

- Verify GPIO voltage compatibility.
- Use current-limiting resistors for external LEDs.
- Confirm LED polarity and pin mapping.
- Check switch and output connections.

## 8. Verilog HDL Design and RTL Implementation

### Main module

- **Module:** `comparator_4bit`
- **Purpose:** Compare two 4-bit binary inputs and generate three comparison outputs.
- **Inputs:** `sw0`–`sw7` (8 switches; two 4-bit values A and B).
- **Outputs:** `red`, `green`, `blue` and `onboard_led`. Enable outputs are also declared in the RTL.

### Verilog source code

The following code is transcribed from the supplied `main.v` screenshot.

```verilog
(* top *) module comparator_4bit(

    (* iopad_external_pin *) input wire sw0,
    (* iopad_external_pin *) input wire sw1,
    (* iopad_external_pin *) input wire sw2,
    (* iopad_external_pin *) input wire sw3,

    (* iopad_external_pin *) input wire sw4,
    (* iopad_external_pin *) input wire sw5,
    (* iopad_external_pin *) input wire sw6,
    (* iopad_external_pin *) input wire sw7,

    (* iopad_external_pin *) output wire green,
    (* iopad_external_pin *) output wire green_en,
    (* iopad_external_pin *) output wire blue,
    (* iopad_external_pin *) output wire blue_en,
    (* iopad_external_pin *) output wire red,
    (* iopad_external_pin *) output wire red_en,

    (* iopad_external_pin *) output wire onboard_led,
    (* iopad_external_pin *) output wire onboard_led_en
);

wire [3:0] A;
wire [3:0] B;

// Enable signals
assign green_en = 1'b1;
assign blue_en = 1'b1;
assign red_en = 1'b1;
assign onboard_led_en = 1'b1;

// 4-bit inputs
assign A = {sw3, sw2, sw1, sw0};
assign B = {sw7, sw6, sw5, sw4};

// Comparator logic
assign green = ((~A) > (~B));
assign blue  = ((~A) == (~B));
assign red   = ((~A) < (~B));

// Onboard LED always ON
assign onboard_led = 1'b1;

endmodule
```

### Code explanation stated in the project presentation

- SW0–SW3 form input A; SW4–SW7 form input B.
- Relational operators compare the two unsigned values.
- The matching LED indicates the comparison result.
- The onboard LED output is held at logic 1.

### Verilog constructs used

- Module and port declarations
- Wire declarations
- Continuous assignments
- Concatenation
- Relational operators (`>`, `<`, `==`)

## 9. Implementation Procedure

The project presentation gives the following FPGA implementation workflow:

**RTL Design → Synthesis → Implementation → Bitstream → FPGA Programming → Hardware Test**

Follow the workflow in this order:

1. **RTL Design:** Use the `comparator_4bit` Verilog module as the project RTL source.
2. **GPIO assignment:** Open the I/O Planner and assign the switch and LED signals according to the GPIO mapping table in this README.
3. **Synthesis:** Run RTL linting and synthesis.
4. **Implementation:** Run the FPGA implementation stage.
5. **Bitstream generation:** Generate the FPGA bitstream.
6. **FPGA programming:** Program the Vicharak Shrike Lite FPGA board.
7. **Hardware test:** Apply two 4-bit values using the eight switches and check the corresponding LED.

The project presentation lists Renesas Go Configure, RTL design and synthesis tools, FPGA bitstream generation tools and the I/O Planner as the development tools.

## 10. Simulation and Functional Verification

### Purpose

Verify that the comparator correctly identifies greater-than, less-than and equal conditions for two 4-bit inputs.

### Test coverage

- A > B condition
- A < B condition
- A = B condition
- Representative input combinations and boundary cases

### Reported status

RTL linting and synthesis are reported as completed. The supplied log reports 0 errors and 0 warnings for these stages.

A warning is also visible in the supplied synthesis log:

`WARNING (PnR): User IO g_23_blue_obuf is not packed with an IOB FF. This may cause potential interface timing issues.`

## 11. FPGA Implementation, Hardware Testing and Results

### Implementation details

- **Board:** Vicharak Shrike Lite.
- **HDL:** Verilog; module: `comparator_4bit`.
- **Inputs:** 8 switches; outputs: 3 external LEDs and onboard LED.
- **Test method:** Apply two 4-bit values and check the corresponding LED.
- **Status:** RTL linting and synthesis completed; hardware test status to be confirmed in the presentation.
- **Observations:** Enter only results verified on the physical board.

### Hardware test cases and expected / observed outputs

| Test case | Input condition | Expected output | Observed output (as reported) |
|---:|---|---|---|
| 1 | A=0101, B=0011 | Green LED ON | correct |
| 2 | A=0011, B=0101 | Red LED ON | correct |
| 3 | A=0101, B=0101 | Blue LED ON | correct |
| 4 | A=0111, B=0010 | Green LED ON | correct |

### Physical-board observations shown in the presentation

1. **A = 4 (0100), B = 0 (0000):** A > B, so the green LED glows.
2. **A = 0 (0000), B = 0 (0000):** A = B, so the blue LED glows.
3. **A = 1 (0001), B = 4 (0100):** A < B, so the red LED glows.

### Resource report shown in the supplied screenshot

| Resource | Utilized | Available | % Utilized |
|---|---:|---:|---:|
| CLB LUT5s | 7 | 1120 | 0.63 |
| FFs | 0 | — | — |
| CLB FFs | 0 | 1120 | 0.00 |
| IOB FFs | 0 | 736 | 0.00 |
| CLBs | 1 | 140 | 0.71 |
| Tiles | 1 | 1 | 100.00 |
| RTL Input ports | 8 | — | — |
| RTL Output ports | 8 | — | — |
| GPIOs | 12 | 19 | 63.16 |
| PLLs | 0 | 1 | 0.00 |
| OSCs | 0 | 1 | 0.00 |
| 4k BRAMs | 0 | 8 | 0.00 |

## 12. Conclusion

The project implements a 4-bit magnitude comparator using Verilog HDL on the Vicharak Shrike Lite FPGA board. It compares two 4-bit inputs and indicates greater-than, less-than or equal conditions using three external LEDs.

## 13. Learning Outcomes

- Digital logic design and functional analysis
- Verilog HDL and RTL development
- FPGA synthesis, pin assignment and hardware interfacing

## 14. Limitations and Future Enhancements

**Limitations:** Current design supports two 4-bit inputs and LED-based indication.

**Future scope:** Wider comparator, seven-segment display and optional buzzer indication.

---

## Project Information Sources

This README is based on the materials supplied for the project:

- `main.v` source-code screenshot.
- I/O Planner GPIO mapping screenshots.
- FPGA resource and synthesis-log screenshot.
- `FINAL_EDITED_PPT.pdf` – Digital Priority-Based Level Comparison Indicator presentation.

The project names, stated functions, code, pin assignments, test cases and reported observations above are retained from those supplied materials. No additional hardware or test results have been assumed.
