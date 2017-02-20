- Combinational logic, in which the output signals depend only on the current input signals
- Sequential logic, in which the output depends both on current input and the past history of inputs. In other words,      sequential logic is combinational logic with memory.

# FPGA

- The Virtex II FPGA:
  - A **logic cell** consists of a **lookup table**, a **flip flop**, and connection to adjacent cells. 
  - The lookup table uses combinatorial logic to implement a **4-input expression** (and, or, nand, addition, etc.)
  - A **logic slice** consists of **2 logic cells**. 
    - Xilinx counts closer to 2.25 logic cells per slice because they can do more per configurable logic block (CLB) than other architectures.
- A **CLB** consists of **4 slices**, but differs between different FPGAs. 
  - This combined architecture gives benefits in the final system such as increased performance of logic execution.
- It is important to note that the efficiency of a gate in an FPGA is not equivalent to that of a gate in an ASIC. 
  - For example, a 1M gate FPGA is roughly equivalent to a 100K gate ASIC.
- Die: 

## LUTs

[Explanation of LUTs](http://electronics.stackexchange.com/questions/169532/what-is-an-lut-in-fpga)
* Basically though, just a truth table (X inputs, X outputs) that can generate a function you want
    * Think Karnaugh maps, binary rules etc.

# Reset

Two types:
  1. Synchronous
  2. Asynchronous

What is used depends on your design.
* Reset will be buffered from a reset buffer tree, it is wise to limit the amount of logic the reset must traverse
once it reaches the local logic. 
 

### Synchronous

* Usually recommended since your design can be a completely synchronous circuit
* +Filters out the small glitches that can occur 
* -May need a pulse stretcher on the reset to make it edge triggered, consider multi-clock designs
* -If the reset input isn't asserted on a clk edge, then the reset may be missed
    * If the design disables the clk to save power (eg. a processor), likewise the reset will be as well.

### Asynchronous

* Due to varying network skews this can lead to different FFs coming out of reset on different clock cycles giving an indeterminate behaviour.
    * For a large reset network with a huge fan-out we can assume the network skew to be considerable - which further worsens the situation and increases the likelihood of problems.
* -They are asynchronous, both at the assertion and at the de-assertion of the reset. The assertion is a non issue, the **de-assertion** is the issue. If the asynchronous reset is released at or near the active clock edge of a flip-flop, the
output of the flip-flop could go **metastable** and thus the reset state of the ASIC could be lost.
* -Asynchronous reset can have, depending on its source, is spurious resets due to noise or glitches on the board or system reset. A different but similar problem exists for synchronous resets if these spurious reset pulses occur near a clock edge, the flip-flops can still go metastable (but this is true of any data input that violates setup requirements).

# Delays

* **Setup time:** `T(su)` is the minimum amount of time a synchronous data input should be held **STEADY BEFORE** the clock'event so that the data input is **reliably** sampled by the clock event.
* **Hold time:** `T(h)` is the minimum amount of time a synchronous data input should be held **STEADY AFTER** the clock event so that the data input   is **reliably** sampled by the clock event.
    * Hold time is usually zero or **negative**; if neg, that means the data input can change **before** the clk edge and still have a stable output. 
* **Propagation delays:** `T(p)` is the delay for 0 -> 1 or 1 -> 0 for example, and these delays may not be symmetrical!

As usual, a diagram does wonders:

![](http://i.imgur.com/CGbLahG.jpg?1)

(Latch)
- T(su) ⇒ a change in D has to have had time to be seen at the outputs before the negative Clk edge
- T(h) ⇒ the change in the OUTPUT must have time to feedback through the output gates before the negative-going Clk edge
  toggles the other gate input so as to reinforce the newly established output values

OR:



## Metastability

When two inputs, such as data and clock or clock and reset, are changing at about the same time. Solution is to reduce either t(h) or t(su) but can't reduce both sumultaneiously.

- solution: chain two flip-flops together so either the t(su) or t(h) increases therefore reducing the probability of metastability

## Propagation delay

Also known as clock-output delay which is the time a flip-flop takes to change its OUTPUT after the clock edge. The time for a
high-to-low transition (tPHL) is sometimes different from the time for a low-to-high transition (tPLH). 
- denoted as t(cQ) or t(p)

## Minimum Clock period

So by summing up the t(su), t(h) and t(cQ); there will be a MINUMUM clock period that must be required and a MAXIMUM Frequency for
a particular circuit design

## Clock skew

This is essentially the clock arriving a little slower in a counter-flip flop for example. This allows 'extra' time when calculating the critcal path for a certain flip-flop.

eg. on a 4 bit counter
- previous example, IGNORE slew rate:
- T min = t(cQ)(Q0) + 3*t(AND) + t(XOR) + t(su)(Q3) = 1.0 + 3(1.2) + 1.2 + 0.6 = 6.4 ns
- F max = 1/6.4 = 156 MHz

- Assume t(skew) = 1.5ns delay on clock pulses arriving at Q3 (parallel flip-flops)
- Delay on path from Q0 to Q3 is then given by: 
- t(cQ) + 3*t(AND) + t(XOR) + t(su) – t(skew) = 6.4 – 1.5 = 4.9ns 
- as the skew provides additional time before data is loaded into Q3

- However, critical path is NOW from Q0 to Q2, i.e.
- T min = t(cQ) + 2*t(AND) + t(XOR) + t(su) = 1.0 + 2(1.2) + 1.2 + 0.6 = 5.2 ns
- F max = 192 MHz

# Latches

* Okay, there are 2 huge differences here:
    1. Normal (SR) latch
    2. Gated latches
    3. Both are asynchronous circuits
* **Normal latches**
    * These are fucked, you **don't** want to ever write these!
    * It holds a bit value **BUT** its final state of the output depends on **oscillatory behaviour** that depends on the speed of the gates and wires!
* **Gated latches**
    * The have a `clk` input that has a condition `if = '1'` then, output assignment. These aren't edge triggered!
    * Like flip flops, they have implied memory.
    * **SR latch** has an **illegal** condition since in its truth table, it has has outputs (Q, Q') that **aren't** complements of one another!
        * S = set, R = reset; so yes, it is a 3 input LUT
    * **D latch** has no reset so it's like a D flip flip but while `clk=1`, output state **can** change. 

Below is the timing differences:

![D latch and D flip flop](http://i.imgur.com/DusJCJe.png?1)

```vhdl
-- Example of implied memory, latch
-- equal is assigned at based on speed of gates + wires, so oscillatory behaviour may have 'glitches'
process (A,B)
begin
    if A = B then
        equal <= '1';
    end if;
end process;
```

#### Gated SR latch

* Can be made with OR gates or NAND gates; the latter uses less transistors and has the same characteristic table.
* These are fucked since it has an undefined output when `S = R = 1` - see last row since Q, q' aren't complements

| clk | S | R | Q(t+1)   |
| --- |---|---| -------  |
| 0   | x | x | no change|
| 1   | 0 | 0 | no change|
| 1   | 0 | 1 | 0        |
| 1   | 1 | 0 | 1        |
| 1   | 1 | 1 | x        |


#### Gated D Latch

* Holds value and has no restricted combination

|clk | D | Q       |
|--- |---|---      |
| 0  | X |no change|
| 1  | 0 | 0       |
| 1  | 1 | 1       |

```vhdl
-- Example of Gated D latch
-- NOTE that it's not edge triggered!
-- Sensitivity list is VERY important, if you miss the input D, synthesis tools will fuck up your latch
process (clk, D)
begin
    if clk = '1' then
        Q <= D;
    end if;
end process;
```

# Flip flops

* Like latches, its outputs change when `clk=1` but are edge sensitive!
* Positive edge triggered D flip flops saves some gates and an inverter.

## D Flip Flop

- Synchronous circuits.
- You can also have an async reset

Values changes only on rising edges and holds value otherwise.

| Clock     |	D	|Qnext |
|-----------|---------- |------|
|Rising edge| 0	        |0     |
|Rising edge| 1         |1     |
|Non-Rising | X	        |Q     |

```vhdl
-- Example of D flip flop
process (clk)
begin
    if rising_edge(clk) then
        Q <= D;
    end if;
end process;
```

## T Flip flop

`Q` changes when `rising_edge(clk)` and when T = 1

| T | Q(t+1) |
|---|------- |
| 0 | Q(t)   |
| 1 | Q'(t)  |


# Shift registers

## Serial-in and serial-out (SISO)

Essentially if you had a 4 bit reg. with 0000
Shift in D = 1, 0, 1, 1
After 4 clk cycles, reg. with 1011
- useful for buffering data serially

## Serial-in, parallel-out (SIPO)

You get the output of the reg. in 'real-time'
- useful converting serial input to parallel data

## Parallel-in, Parallel-out (PIPO)

- usually what we see:
```
WAIT UNTIL Clock’EVENT AND Clock = ‘1’ ;
  IF L = ‘1’ THEN
    Q <= R ;        -- load in data parallel
  ELSE
    Q(0) <= Q(1) ;  -- shift data to right
    Q(1) <= Q(2) ;
    Q(2) <= Q(3) ;
    Q(3) <= w ;
  END IF ;
```

# FSM

## Moore

- OUTPUT is purely a function of the present state. NOT dependent upon inputs.
- eg. counting number of D = 1 (input) on a clock edge, updated AFTER current clock cycle, doesn't care about current INPUT
- DIAGRAM: state changes only occur on ONE input (or muliple inputs in AND condition)
  - STATE names are also combined with OUTPUT
- VHDL: combinational and synchronous code are separated!

## Mealy

- OUPUT is also a function of its current INPUTS.
- eg. counting number of D = 1 (input) on a clock edge, updated in 'real-time'
- DIAGRAM: in contrast, the OUTPUTS listed on the state TRANSITION corresponding to a particular INPUT 
  - and state nodes are just labeled by the name.

# Tri State Buffers

![alt text](https://www.cs.umd.edu/class/sum2003/cmsc311/Notes/CompOrg/Figs/tristate.png "Active high")

```vhdl
Y <= A when (EN = '0') else 'Z';

-- for multiple buffers in parallel
tristate : for i in 0 to N generate
begin
    Y(i) <= A(i) when EN(i) = '1' else 'Z';
end generate tristate;
```

- useful for replacing a MUX - eg. you have mulitple data and selecting which to go on bus, you can disable ALL, and not just one.
- Z = high impedance: influence on the rest of the circuit is removed, and the circuit node will be "floating" if no other circuit element determines its state
- also keeps the same current into parallel (split into 4 eg)




# Binary operations

## Subtraction

```
110 - 101 = 001
(6) - (5) = (1)

now: right to left <<
  0 - 1 = need to borrow 1 from 2nd column:
  10(10) - 101

3rd column again:
  10 - 1 = 1
2nd column:
  0 - 0 = 0
1st column:
  1 - 1 = 0
  
final answer = 001

----------------------------------------------------------
11000     (24)
00111 -   (7)
--------

10(10)00        // borrow one from 2nd column
00  1 11 -
--------

10(01)(10)0     // borrow one from 3rd column so (10) = (01)
00  1   1 1 -
-----------

10(01)(01)(10)
00  1   1   1 - 
--------------
10  0   0   1   (17)
```

## Mutliplication

```
// just like normal multiplication

    1101    // 13
    0101 x  // 5
    ----  
    1101    // consider these as partial sums eg. p0
   0000-    // p1
  1101--    // p2
  ------
 1000001    // 65
  
 ----------------------------------------------------------
 
 // just do a partial sum
 
 p0[7:0] = a[0] × b[7:0] = {8{a[0]}} & b[7:0]   // if a[0] = 0; 00000000 & b[7:0] = same as muliplying by 0
 p1[7:0] = a[1] × b[7:0] = {8{a[1]}} & b[7:0]
 p2[7:0] = a[2] × b[7:0] = {8{a[2]}} & b[7:0]
 p3[7:0] = a[3] × b[7:0] = {8{a[3]}} & b[7:0]
 p4[7:0] = a[4] × b[7:0] = {8{a[4]}} & b[7:0] 
 p5[7:0] = a[5] × b[7:0] = {8{a[5]}} & b[7:0]
 p6[7:0] = a[6] × b[7:0] = {8{a[6]}} & b[7:0]
 p7[7:0] = a[7] × b[7:0] = {8{a[7]}} & b[7:0]
 
 // where {8{a[0]}} means repeating a[0] (the 0th bit of a) 8 times
 
 answer = p0 + (p1 << 1) + (p2 << 2) ...
 
  ----------------------------------------------------------
  
  // In HW
  
  100 // muliplcand
  011 // multiplier
  ---
  xxx // product
```

## Division

[good example](http://academic.evergreen.edu/projects/biophysics/technotes/misc/bin_math.htm)

