# Lab Instruction: Building a 4-bit ALU in CircuitVerse

## Lab Title

Design a 4-bit Arithmetic Logic Unit using existing CircuitVerse circuits

## Objective

By the end of this lab, students will be able to combine existing arithmetic circuits into one 4-bit ALU. Students will not rebuild the adder, subtractor, increment, or decrement circuits. Instead, they will use those circuits as ALU operation blocks and select the required result using multiplexers.

## Required Tool

CircuitVerse: <https://circuitverse.org/>

## CircuitVerse Project

All work for this lab is done inside one CircuitVerse project.

| Item | Exact name to use |
|---|---|
| CircuitVerse project name | `CSL - 4-bit ALU Lab` |
| New circuit tab created in this lab | `4-bit ALU` |

If your instructor shared a different project link, use the project name given by your instructor and write it here:

```text
Project name used in class: ______________________________
```

## Existing Circuits to Reuse

The CircuitVerse project already contains six circuit tabs. You must reuse them without modification. The tab names below must be typed exactly as shown (the spelling, spacing, and capitalization are how CircuitVerse will find each sub-circuit).

| Circuit tab name (exact) | Purpose | Input pin labels | Output pin labels |
|---|---|---|---|
| `Full bit adder` | Adds two 1-bit values with a carry input | `a`, `b`, `c0` | `S`, `C` |
| `4-bit-adder` | Adds two 4-bit numbers | `a3`, `a2`, `a1`, `a0`, `b3`, `b2`, `b1`, `b0` | `s0`, `s1`, `s2`, `s3`, `c` |
| `2-complement` | Produces the 2's complement of a 4-bit value (used inside `subtract`) | `a3`, `a2`, `a1`, `a0` | `b3`, `b2`, `b1`, `b0` |
| `subtract` | Subtracts `B` from `A` using 2's complement | `a3`, `a2`, `a1`, `a0`, `b3`, `b2`, `b1`, `b0` | `s0`, `s1`, `s2`, `s3`, `c` |
| `Increment` | Calculates `A + 1` | `a3`, `a2`, `a1`, `a0` | `s0`, `s1`, `s2`, `s3`, `c` |
| `decrement` | Calculates `A - 1` | `a3`, `a2`, `a1`, `a0` | `s0`, `s1`, `s2`, `s3`, `c` |

Notes on pin labels:

- Pin names are case-sensitive in CircuitVerse. `S` and `s0` are not the same pin.
- In `Full bit adder`, the carry input is labeled `c0` (not `c`) and the outputs are uppercase `S` (sum) and `C` (carry).
- In the 4-bit circuits, the outputs use lowercase `s0`, `s1`, `s2`, `s3`, and `c`.
- In `Increment` and `decrement`, the `b` inputs of the internal `4-bit-adder` are hard-wired inside the circuit (`0001` for increment, `1111` for decrement), so these circuits expose only the `a3..a0` pins on the outside.

Reference pictures:

![1-bit adder](1-bit-adder.png)

![4-bit adder](4-bits-adder.png)

![Substractor](substractor.png)

![Increment](increment.png)

![Decrement](decrement.png)

## ALU Operation Table

The ALU will use two control inputs, `op1` and `op0`, to choose which operation appears at the final output.

| `op1` | `op0` | ALU operation | Circuit tab used |
|---|---|---|---|
| `0` | `0` | `A + B` | `4-bit-adder` |
| `0` | `1` | `A - B` | `subtract` |
| `1` | `0` | `A + 1` | `Increment` |
| `1` | `1` | `A - 1` | `decrement` |

The final ALU output should use the same result labels:

```text
s0, s1, s2, s3, c
```

## Concept Introduction: Multiplexer

A multiplexer, usually called a MUX, is a digital selector circuit. It has several data inputs, one output, and select inputs that decide which data input is sent to the output.

A simple way to think about a MUX is as a controlled digital switch. Many signals enter the MUX, but only one signal is allowed to pass through to the output. The select lines control which input is chosen.

The simplest MUX is a `2-to-1 MUX`. It has two data inputs, one 1-bit selector, and one output.

![Simple 2-to-1 Multiplexer](mux-2-to-1-simple.png)

ASCII diagram of a `2-to-1 MUX`:

```text
                     2-to-1 MUX

                   ┌─────────────┐
          I0 ─────▶┤ 0           │
                   │             │
                   │     MUX     ├─────▶ Y
                   │             │
          I1 ─────▶┤ 1           │
                   └──────┬──────┘
                          ▲
                          │
                          S

          S = 0  →  Y = I0   (data input 0 passes through)
          S = 1  →  Y = I1   (data input 1 passes through)
```

| Selector `S` | Output `Y` |
|---|---|
| `0` | `I0` |
| `1` | `I1` |

The number of select lines controls how many inputs the MUX can select from.

| Number of select lines | Number of data inputs | Common name |
|---:|---:|---|
| 1 | 2 | `2-to-1 MUX` |
| 2 | 4 | `4-to-1 MUX` |
| 3 | 8 | `8-to-1 MUX` |
| 4 | 16 | `16-to-1 MUX` |

General rule:

```text
n select lines can choose 1 input from 2^n data inputs.
```

For example, a `4-to-1 MUX` has four data inputs and two select inputs. If the select inputs are `00`, input 0 is selected. If the select inputs are `01`, input 1 is selected. If the select inputs are `10`, input 2 is selected. If the select inputs are `11`, input 3 is selected.

In this ALU lab, each arithmetic circuit produces its own result at the same time:

- `4-bit-adder` produces the result for `A + B`.
- `subtract` produces the result for `A - B`.
- `Increment` produces the result for `A + 1`.
- `decrement` produces the result for `A - 1`.

However, the ALU should show only one final result. The MUX solves this problem. It chooses one result based on the control inputs `op1` and `op0`.

![4-to-1 Multiplexer Diagram](mux-4-to-1-diagram.png)

ASCII diagram of the ALU result selection:

```text
                          4-bit ALU result selector

                                   ┌─────────────────┐
           4-bit-adder  ──────────▶┤ 0               │
                                   │                 │
           subtract     ──────────▶┤ 1               │
                                   │     4-to-1      ├─────▶ final output bit
           Increment    ──────────▶┤ 2     MUX       │
                                   │                 │
           decrement    ──────────▶┤ 3               │
                                   └────┬───────┬────┘
                                        ▲       ▲
                                        │       │
                                       op1     op0

           op1 op0 = 00  →  select I0  →  A + B
           op1 op0 = 01  →  select I1  →  A - B
           op1 op0 = 10  →  select I2  →  A + 1
           op1 op0 = 11  →  select I3  →  A - 1
```

For a `4-to-1` MUX, there are four data inputs and two select inputs.

| `op1` | `op0` | Selected MUX input | ALU result selected |
|---|---|---|---|
| `0` | `0` | Input 0 | `A + B` |
| `0` | `1` | Input 1 | `A - B` |
| `1` | `0` | Input 2 | `A + 1` |
| `1` | `1` | Input 3 | `A - 1` |

Because the ALU has five output bits, `s0`, `s1`, `s2`, `s3`, and `c`, students will use five multiplexers. All five multiplexers use the same select inputs, `op1` and `op0`, so every output bit comes from the same selected operation.

## Final ALU Inputs and Outputs

Create a new circuit tab named:

```text
4-bit ALU
```

Use these input labels:

```text
a3, a2, a1, a0
b3, b2, b1, b0
op1, op0
```

Use these output labels:

```text
s0, s1, s2, s3, c
```

Important: keep the same bit order used in the pictures. The input `a3` is the most significant bit of `A`, and `a0` is the least significant bit. The input `b3` is the most significant bit of `B`, and `b0` is the least significant bit.

## Lab Flow

### Step 1: Open the Existing CircuitVerse Project

1. Open CircuitVerse at <https://circuitverse.org/>.
2. Open the project named `CSL - 4-bit ALU Lab` (or the project link shared by your instructor).
3. Confirm that the following six circuit tabs are present along the top of the editor:

```text
Full bit adder
4-bit-adder
2-complement
subtract
Increment
decrement
```

4. Open each tab once and verify that the input and output pin labels match the "Existing Circuits to Reuse" table above. Do **not** rename any pin. Do **not** modify any of these six circuits.

### Step 2: Create the ALU Circuit Tab

1. Click the `+` button in the tab bar to add a new circuit tab.
2. Name the new tab exactly:

```text
4-bit ALU
```

3. Place eight input pins for the data and label them exactly:

```text
a3, a2, a1, a0
b3, b2, b1, b0
```

4. Place two input pins for the operation select and label them exactly:

```text
op1, op0
```

5. Place five output pins and label them exactly:

```text
s0, s1, s2, s3, c
```

Pin names are case-sensitive. Use lowercase `s0..s3` and lowercase `c` so they match the output labels of the reused circuits.

### Step 3: Insert the Existing Arithmetic Circuits

In the `4-bit ALU` tab, drop one copy of each of the following sub-circuits from the CircuitVerse sidebar (under **Circuit Elements → Subcircuits**):

| Sub-circuit to insert | Label it as (optional but recommended) |
|---|---|
| `4-bit-adder` | `ADD_block` |
| `subtract` | `SUB_block` |
| `Increment` | `INC_block` |
| `decrement` | `DEC_block` |

Do **not** insert `Full bit adder` or `2-complement` directly into the `4-bit ALU` tab — they are already used inside the four blocks above.

### Step 4: Connect the Shared `A` Inputs

Connect the four ALU inputs `a3`, `a2`, `a1`, `a0` to every operation block. Each of the four blocks has its own pins named `a3`, `a2`, `a1`, `a0`.

| ALU input pin | Connect to pin `a3`..`a0` on |
|---|---|
| `a3` | `ADD_block` (`4-bit-adder`), `SUB_block` (`subtract`), `INC_block` (`Increment`), `DEC_block` (`decrement`) |
| `a2` | `ADD_block`, `SUB_block`, `INC_block`, `DEC_block` |
| `a1` | `ADD_block`, `SUB_block`, `INC_block`, `DEC_block` |
| `a0` | `ADD_block`, `SUB_block`, `INC_block`, `DEC_block` |

Every operation block must receive the same value of `A`.

### Step 5: Connect the Shared `B` Inputs

Connect the ALU inputs `b3`, `b2`, `b1`, `b0` only to the two blocks that use `B`.

| ALU input pin | Connect to pin `b3`..`b0` on |
|---|---|
| `b3` | `ADD_block` (`4-bit-adder`) and `SUB_block` (`subtract`) |
| `b2` | `ADD_block` and `SUB_block` |
| `b1` | `ADD_block` and `SUB_block` |
| `b0` | `ADD_block` and `SUB_block` |

`INC_block` (`Increment`) and `DEC_block` (`decrement`) do **not** need external `B` inputs because the second operand is hard-wired inside each of those circuits (`0001` for increment, `1111` for decrement).

### Step 6: Add Multiplexers to Select the Final Result

The ALU has four operation blocks, but only one result should appear at the output at a time. Use multiplexers to choose the correct result.

Add five `4-to-1` multiplexers from the CircuitVerse sidebar (under **Circuit Elements → Decoders & Plexers → Multiplexer**, with the **Selection Bits** property set to `2`). Rename each multiplexer using the **Label** property exactly as shown:

```text
MUX_s0
MUX_s1
MUX_s2
MUX_s3
MUX_c
```

Connect both select pins of every multiplexer to the same ALU control inputs:

- Multiplexer select bit `S1` (most significant) ← ALU input `op1`
- Multiplexer select bit `S0` (least significant) ← ALU input `op0`

Use this connection pattern (each row describes one multiplexer):

| Multiplexer | Input 0 source | Input 1 source | Input 2 source | Input 3 source | Output connects to |
|---|---|---|---|---|---|
| `MUX_s0` | `s0` of `ADD_block` (`4-bit-adder`) | `s0` of `SUB_block` (`subtract`) | `s0` of `INC_block` (`Increment`) | `s0` of `DEC_block` (`decrement`) | final ALU output pin `s0` |
| `MUX_s1` | `s1` of `ADD_block` | `s1` of `SUB_block` | `s1` of `INC_block` | `s1` of `DEC_block` | final ALU output pin `s1` |
| `MUX_s2` | `s2` of `ADD_block` | `s2` of `SUB_block` | `s2` of `INC_block` | `s2` of `DEC_block` | final ALU output pin `s2` |
| `MUX_s3` | `s3` of `ADD_block` | `s3` of `SUB_block` | `s3` of `INC_block` | `s3` of `DEC_block` | final ALU output pin `s3` |
| `MUX_c`  | `c`  of `ADD_block` | `c`  of `SUB_block` | `c`  of `INC_block` | `c`  of `DEC_block` | final ALU output pin `c` |

When `op1 op0 = 00`, every multiplexer selects input 0, so the ALU outputs the addition result. When `op1 op0 = 01`, every multiplexer selects input 1, so the ALU outputs the subtraction result.

### Step 7: Label the ALU Clearly

Before testing, check that the final `4-bit ALU` circuit is readable.

1. Place the four operation blocks in separate rows or columns and keep their labels `ADD_block`, `SUB_block`, `INC_block`, `DEC_block` visible.
2. Keep the four `a` input pins `a3 a2 a1 a0` grouped together on the left.
3. Keep the four `b` input pins `b3 b2 b1 b0` grouped together below the `a` pins.
4. Place the two select input pins `op1` and `op0` below the data inputs so they clearly feed the multiplexers.
5. Put the five multiplexers `MUX_s0`, `MUX_s1`, `MUX_s2`, `MUX_s3`, and `MUX_c` close to the final outputs.
6. Label the five final output pins as `s0`, `s1`, `s2`, `s3`, and `c` (lowercase, matching the reused circuits).

### Step 8: Test the ALU

Use this test table. Remember that the result is written as:

```text
c s3 s2 s1 s0
```

| A input `a3 a2 a1 a0` | B input `b3 b2 b1 b0` | `op1 op0` | Operation | Expected output `c s3 s2 s1 s0` |
|---|---|---|---|---|
| `0011` | `0001` | `00` | `A + B` | `0 0100` |
| `0111` | `0010` | `00` | `A + B` | `0 1001` |
| `1111` | `0001` | `00` | `A + B` | `1 0000` |
| `0101` | `0011` | `01` | `A - B` | `1 0010` |
| `1000` | `0011` | `01` | `A - B` | `1 0101` |
| `0011` | `xxxx` | `10` | `A + 1` | `0 0100` |
| `1111` | `xxxx` | `10` | `A + 1` | `1 0000` |
| `0101` | `xxxx` | `11` | `A - 1` | `0 0100` |
| `0000` | `xxxx` | `11` | `A - 1` | `0 1111` |

For increment and decrement, `B` is not used. The `xxxx` means the value of `B` does not affect the expected result.

## Student Deliverables

Submit the following:

1. Public CircuitVerse project link to your copy of `CSL - 4-bit ALU Lab`.
2. Screenshot of the completed `4-bit ALU` circuit tab showing:
   - The four inserted sub-circuits `ADD_block` (`4-bit-adder`), `SUB_block` (`subtract`), `INC_block` (`Increment`), `DEC_block` (`decrement`).
   - The five multiplexers `MUX_s0`, `MUX_s1`, `MUX_s2`, `MUX_s3`, and `MUX_c`.
   - The input pins `a3`, `a2`, `a1`, `a0`, `b3`, `b2`, `b1`, `b0`, `op1`, `op0` and the output pins `s0`, `s1`, `s2`, `s3`, `c`.
3. Completed test table.
4. Short explanation of how the multiplexers choose the final ALU output using `op1` and `op0`.
5. Short reflection:

```text
Which operation block (ADD_block, SUB_block, INC_block, or DEC_block) was easiest to connect?
Which part of the ALU wiring was most difficult?
Why does an ALU need operation select inputs (op1, op0)?
```

## Suggested Grading Criteria

| Criteria | Points |
|---|---:|
| Existing circuits reused correctly | 20 |
| Input and output labels match the pictures | 15 |
| `A` and `B` inputs connected correctly | 15 |
| Multiplexer selection works correctly | 25 |
| Test table completed correctly | 15 |
| Explanation and reflection | 10 |
| **Total** | **100** |

## Teacher Note

Students should understand that the ALU is not one new arithmetic circuit. It is a system that contains several operation circuits and uses control signals to choose one output. The multiplexers are the main idea of this lab because they turn separate arithmetic circuits into one selectable ALU.
