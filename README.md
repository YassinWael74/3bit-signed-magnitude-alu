# 3-bit Signed-Magnitude ALU

**An arithmetic logic unit built from basic gates: designed on paper, simulated in Logisim, then wired on four breadboards.**

| Hardware | LogicBench schematic |
|---|---|
| ![ALU on breadboards](images/hardware.jpg) | ![LogicBench schematic](images/logicbench.jpg) |

It takes two numbers from −3 to +3 and shows the result on two 7-segment displays, one for the sign and one for the digit. Apart from the 74151 multiplexers and the 7447 display decoder, every block is made of AND, OR, XOR and NOT gates.

**CSE121 Introduction to Logic Design · Fall 2026 major task · Ain Shams University · Team 9**

## Operations

| S2 S1 S0 | Operation | Output |
|---|---|---|
| 000 | A + B | Sum, with an overflow LED when the size is above 3 |
| 001 | A − B | Difference, same overflow LED |
| 010 | A × B | Product, up to 9 |
| 011 | Compare | 1 if A > B, 0 if equal, −1 if A < B |
| 100 | 1's complement of A | Inverts A's three bits |

## How it works

```mermaid
flowchart LR
  A[A: sign + 2 bits] --> CA[To 2's complement]
  B[B: sign + 2 bits] --> X[XOR with S0] --> CB[To 2's complement]
  CA --> ADD[3-bit adder]
  CB --> ADD
  ADD --> BC[Back to sign-magnitude, comparator]
  A --> MUL[2-bit multiplier]
  B --> MUL
  BC --> SEL[Output selector: 5 x 74151]
  MUL --> SEL
  A --> |inverted| SEL
  SEL --> DEC[7447] --> D[Digit display]
  SEL --> M[Minus-sign logic] --> S[Sign display]
  BC --> OV[Overflow LED]
```

One adder does three jobs. Subtraction flips the sign of B and adds, and comparison reads the sign of A − B. The minus sign stays off when the result is zero, so the display never shows "−0".

## My part

I designed and built the **output selector** in Logisim: five 8-to-1 multiplexers on one select bus that choose which result reaches the display. All three of us wired, tested and debugged the hardware.

![Output selector](schematics/output_selector.png)

## Testing

- **Simulation:** all 512 input combinations pass in Logisim-evolution 5.1.0. The test vector is included, so you can repeat it.
- **Hardware:** ten cases covering all five operations matched the simulation.

![Hardware tests](images/hardware_tests.jpg)

To run the full test:

```
java -jar logisim-evolution-5.1.0-all.jar --test-vector main simulation/alu_test_vector.txt simulation/ALU_3bit.circ
```

Expected output: `Passed: 512, Failed: 0`

## Problems we solved

| Problem | Cause | Fix |
|---|---|---|
| Outputs changed at random | Open TTL inputs float high | A pull-down resistor on every switch |
| Wrong results on As or B1 | The two lines were shorted | Found the short and separated the wires |
| Five ICs and two displays burned | Two breadboards were touching | Separated the boards, replaced the parts |
| Minus sign inverted | Common-anode sign display | Changed it to common cathode |

## Files

| Path | Content |
|---|---|
| [simulation/ALU_3bit.circ](simulation/ALU_3bit.circ) | Logisim-evolution project, one sub-circuit per block |
| [simulation/ALU_breadboards_logicbench.json](simulation/ALU_breadboards_logicbench.json) | Breadboard schematic for [LogicBench](https://logicbench.online) |
| [schematics](schematics) | Every block as an image |
| [report/ALU_report.pdf](report/ALU_report.pdf) | Full report: truth tables, K-maps, equations, tests |

**Parts:** 1 × 7404, 5 × 7408, 3 × 7432, 4 × 7486, 5 × 74151, 1 × 7447, two 7-segment displays, two DIP switches, 5 V supply.

## Team

| Member | Simulation | Hardware |
|---|---|---|
| **Yassin Wael Adel** | Output selector | Shared |
| Seif Eldin Ashraf | Converters, adder/subtractor | Shared |
| Malek Karaman | Multiplier, LogicBench schematic | Shared |

Course instructor: Dr. Mohammed Omar. Lab instructor: Eng. Dina Zakaria.
