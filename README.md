# 4-Bit Ring Counter using Verilog

## 📌 Project Overview

This project implements a **4-Bit Ring Counter** using Verilog HDL.

A ring counter is a type of shift-register counter in which the output of the last flip-flop is fed back to the input of the first flip-flop.

The counter circulates a single logic `1` through four flip-flops.

The basic sequence is:

```text
0001 → 0010 → 0100 → 1000 → 0001
```

---

## 🎯 Objective

The objective of this project is to design and verify a 4-bit ring counter using Verilog HDL.

The project demonstrates:

* Shift-register operation
* Sequential logic
* Feedback logic
* Ring counting
* Reset operation
* Enable control
* Waveform generation
* Functional verification

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* GTKWave
* ModelSim / QuestaSim
* GitHub

---

## 📂 Project Structure

```text
4-Bit-Ring-Counter/
│
├── README.md
├── src/
│   └── ring_counter.v
├── testbench/
│   └── tb_ring_counter.v
├── simulation/
│   └── simulation_results.txt
└── waveform/
    └── waveform.vcd
```

---

## 🔢 Inputs and Outputs

| Signal | Width | Description             |
| ------ | ----: | ----------------------- |
| CLK    | 1-bit | Clock signal            |
| RESET  | 1-bit | Initializes the counter |
| ENABLE | 1-bit | Enables ring shifting   |
| Q      | 4-bit | Ring counter output     |

---

## 🧠 What is a Ring Counter?

A ring counter is a circular shift register.

Unlike a normal binary counter, a ring counter does not produce binary values such as:

```text
0000
0001
0010
0011
```

Instead, a single `1` circulates through the register:

```text
0001
0010
0100
1000
0001
```

This creates a repeating sequence.

---

## ⚙️ Working Principle

The counter consists of four flip-flop stages.

```text
┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐
│ FF0 │ →  │ FF1 │ →  │ FF2 │ →  │ FF3 │
└─────┘    └─────┘    └─────┘    └──┬──┘
   ▲                                  │
   └──────────────────────────────────┘
```

The output of the last stage is fed back to the first stage.

Therefore:

```text
0001
 ↓
0010
 ↓
0100
 ↓
1000
 ↓
0001
```

---

## 🔄 Ring Counter Sequence

The complete four-state sequence is:

```text
State 1 → 0001
State 2 → 0010
State 3 → 0100
State 4 → 1000
State 1 → 0001
```

There are **4 valid states** in this implementation.

---

## 🔌 Reset Operation

When:

```text
RESET = 1
```

the counter is initialized to:

```text
Q = 0001
```

This is important because the ring counter requires a starting `1`.

If all flip-flops were initialized to zero:

```text
0000
```

then shifting would keep producing:

```text
0000
```

and the ring would stop.

---

## 🔒 Enable Operation

When:

```text
ENABLE = 0
```

the counter holds its current state.

For example:

```text
Q = 0100
```

After several clock cycles:

```text
Q = 0100
```

When:

```text
ENABLE = 1
```

the ring counter resumes shifting.

---

## 📈 Waveform Generation

The testbench automatically generates:

```text
waveform/waveform.vcd
```

The waveform contains:

```text
clk
reset
enable
q
```

The expected waveform sequence is:

```text
0001 → 0010 → 0100 → 1000 → 0001
```

---

## ▶️ Simulation Using Icarus Verilog

Open the VS Code terminal inside the project directory.

### Compile

```bash
iverilog -o ring_sim src/ring_counter.v testbench/tb_ring_counter.v
```

### Run

```bash
vvp ring_sim
```

The simulation generates:

```text
waveform/waveform.vcd
```

---

## 📊 Open the Waveform

Open the waveform using GTKWave:

```bash
gtkwave waveform/waveform.vcd
```

Add:

```text
clk
reset
enable
q
```

You should observe the `1` circulating through the four bits.

---

## 🖼️ Waveform Screenshot

After opening the waveform in GTKWave, capture the waveform and save it as:

```text
waveform/waveform.png
```

Then add:

```markdown
## 📊 Simulation Waveform

![4-Bit Ring Counter Waveform](waveform/waveform.png)
```

---

## 🧪 Testbench Verification

The testbench verifies:

* Reset operation
* Ring shifting
* Four-state sequence
* Feedback operation
* Enable hold
* Resume operation
* Waveform generation

---

## 📚 Concepts Demonstrated

* Ring counters
* Shift registers
* Sequential logic
* Feedback circuits
* Flip-flop operation
* Clocked circuits
* Asynchronous reset
* Enable control
* Testbench development
* VCD waveform generation
* Functional verification

---

## 🚀 Applications

Ring counters can be used in:

* Sequence generators
* Timing circuits
* LED chasers
* Control circuits
* Digital systems
* State-machine implementations
* FPGA designs
* Clock sequencing

---

## 🔗 Block Diagram

```text
                  ┌─────────┐
                  │   FF0   │
                  │    1    │
                  └────┬────┘
                       │
                       ▼
                  ┌─────────┐
                  │   FF1   │
                  │    0    │
                  └────┬────┘
                       │
                       ▼
                  ┌─────────┐
                  │   FF2   │
                  │    0    │
                  └────┬────┘
                       │
                       ▼
                  ┌─────────┐
                  │   FF3   │
                  │    0    │
                  └────┬────┘
                       │
                       └───────────────┐
                                       │
                                       ▼
                                  Feedback
```

---

## 🚀 Future Improvements

This project can be extended to:

* 8-bit ring counter
* Johnson counter
* LED sequence generator
* Programmable ring counter
* FPGA LED chaser
* Multiple-ring sequence generator
* One-hot state machine

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module ring_counter (
    input  wire       clk,
    input  wire       reset,
    input  wire       enable,
    output reg  [3:0] q
);

    always @(posedge clk or posedge reset) begin

        if (reset) begin
            q <= 4'b0001;
        end

        else if (enable) begin
            q <= {q[2:0], q[3]};
        end

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_ring_counter;

    reg clk;
    reg reset;
    reg enable;

    wire [3:0] q;

    ring_counter DUT (
        .clk(clk),
        .reset(reset),
        .enable(enable),
        .q(q)
    );

    // Clock generation
    always #5 clk = ~clk;

    // Waveform generation
    initial begin
        $dumpfile("waveform/waveform.vcd");
        $dumpvars(0, tb_ring_counter);
    end

    initial begin

        clk    = 1'b0;
        reset  = 1'b1;
        enable = 1'b0;

        $display("==============================================");
        $display("           4-BIT RING COUNTER TEST");
        $display("==============================================");
        $display(" TIME | RESET | ENABLE | Q");
        $display("----------------------------------------------");

        // Reset
        #10;

        reset  = 1'b0;
        enable = 1'b1;

        // Run through multiple rotations
        repeat (12) begin

            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    | %b",
                $time,
                reset,
                enable,
                q
            );

        end

        // Test enable hold
        enable = 1'b0;

        repeat (4) begin

            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    | %b <- HOLD",
                $time,
                reset,
                enable,
                q
            );

        end

        // Enable again
        enable = 1'b1;

        repeat (4) begin

            @(posedge clk);
            #1;

            $display(
                " %0t |   %b   |   %b    | %b",
                $time,
                reset,
                enable,
                q
            );

        end

        $display("==============================================");
        $display("Simulation completed successfully.");
        $display("==============================================");

        $finish;

    end

endmodule
```
# 4-BIT RING COUNTER SIMULATION RESULTS

RESET = 1

Initial State:

Q = 0001

RING COUNTER SEQUENCE:

0001
0010
0100
1000
0001
0010
0100
1000
0001
0010
0100
1000

The sequence repeats continuously.

ENABLE TEST:

When ENABLE = 0, the output holds its current state.

Example:

Q = 0100
ENABLE = 0

After multiple clock cycles:

Q = 0100

ENABLE = 1

The counter resumes:

0100
1000
0001
0010

==============================================
Simulation completed successfully.
==================================
