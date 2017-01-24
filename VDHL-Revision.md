- Combinational logic, in which the output signals depend only on the current input signals
- Sequential logic, in which the output depends both on current input and the past history of inputs. In other words,      sequential logic is combinational logic with memory.

## FPGA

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

## Flip Flops

### Latches

- These should be written as Combination logic inside a PROCESS
- “COMBINATIONAL” design rule that all signals that can affect the output are listed in the sensitivity list
- OUTPUT Q only changes/checked when the clk either goes 1 or 0
- implied memory
  - if circuit needs to remmeber the value AeqB when either A or B change or A /= B
  - eg.
```vhdl
    PROCESS ( A, B )  -- can add clk, or only ONE input
    BEGIN
    IF A = B THEN
      AeqB <= '1' ;
    END IF ;
    END PROCESS ;
    -- this implies COMBINATIONAL design rule by adding inputs to the SENSITIVITY list!
```
##### SR NOR latch

While the R and S inputs are both low, feedback maintains the Q and Q outputs in a constant state, with Q the complement of Q. 
If S (Set) is pulsed high while R (Reset) is held low, then the Q output is forced high, and stays high when S returns to low; 
similarly, if R is pulsed high while S is held low, then the Q output is forced low, and stays low when R returns to low.


##### SR NAND latch

Set and reset now become active low signals. Same outputs as above.
The R = S = 1 combination is called a restricted combination


##### Gated D Latch

Holds value and has no restricted combination

|E/C | D | Q   | Q   |Comment|
|--- |---|---  |---  |---    |
| 0	 | X |Qprev|Qprev|No change|
| 1	 | 0 |  0  |	1	 |Reset   |
| 1	 | 1 |	1	 |  0	 |Set     |

---

#### D Flip Flop

- These are all Synchronous logic so when written in a PROCESS, must be clocked on an EDGE.
- Synchronous PROCESSes only list the CLK signal in the sensitivity list
```
  PROCESS (clk)
  IF CLK'EVENT AND CLK = '1' THEN  

  OR THIS
  
  PROCESS                             -- note no sensitivity list
  WAIT UNTIL CLK'EVENT AND CLK = '1'; -- implies all signals assigned values must be implemented as a flip-flop
                                      -- must be the FIRST statement after BEGIN
```

Values changes only on rising edges and holds value otherwise.

| Clock     |	D	|Qnext |
|-----------|---|------|
|Rising edge|	0	|0     |
|Rising edge|	1	|1     |
|Non-Rising	| X	|Q     |

You can also have postive and -ve edge-triggered D flip flops which essentially only changes value on edge and otherwise Qprev.

#### T Flip flop

Q changes when clk'event = 1 (clk is strobed) and when T = 1

| T | Q(t+1) |
|---|------- |
|0  | Q(t)   |
|1  |NOT Q(t)|

---

### Delays

(Latch)
- t(su) ⇒ a change in D has to have had time to be seen at the outputs before the negative Clk edge
- t(h) ⇒ the change in the OUTPUT must have time to feedback through the output gates before the negative-going Clk edge
  toggles the other gate input so as to reinforce the newly established output values

OR:
- Setup time: is the minimum amount of time a synchronous data input should be held STEADY BEFORE the clock'event so that the data      input is reliably sampled by the clock event.
- Hold time: is the minimum amount of time a synchronous data input should be held STEADY AFTER the clock event so that the data input   is reliably sampled by the clock event.


#### Metastability

When two inputs, such as data and clock or clock and reset, are changing at about the same time. Solution is to reduce either t(h) or t(su) but can't reduce both sumultaneiously.

- solution: chain two flip-flops together so either the t(su) or t(h) increases therefore reducing the probability of metastability

#### Propagation delay

Also known as clock-output delay which is the time a flip-flop takes to change its OUTPUT after the clock edge. The time for a
high-to-low transition (tPHL) is sometimes different from the time for a low-to-high transition (tPLH). 
- denoted as t(cQ) or t(p)

#### Minimum Clock period

So by summing up the t(su), t(h) and t(cQ); there will be a MINUMUM clock period that must be required and a MAXIMUM Frequency for
a particular circuit design

#### Clock skew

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

---

### Shift registers

#### Serial-in and serial-out (SISO)

Essentially if you had a 4 bit reg. with 0000
Shift in D = 1, 0, 1, 1
After 4 clk cycles, reg. with 1011
- useful for buffering data serially

#### Serial-in, parallel-out (SIPO)

You get the output of the reg. in 'real-time'
- useful converting serial input to parallel data

#### Parallel-in, Parallel-out (PIPO)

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
## FSM

#### Moore

- OUTPUT is purely a function of the present state. NOT dependent upon inputs.
- eg. counting number of D = 1 (input) on a clock edge, updated AFTER current clock cycle, doesn't care about current INPUT
- DIAGRAM: state changes only occur on ONE input (or muliple inputs in AND condition)
  - STATE names are also combined with OUTPUT
- VHDL: combinational and synchronous code are separated!

#### Mealy

- OUPUT is also a function of its current INPUTS.
- eg. counting number of D = 1 (input) on a clock edge, updated in 'real-time'
- DIAGRAM: in contrast, the OUTPUTS listed on the state TRANSITION corresponding to a particular INPUT 
  - and state nodes are just labeled by the name.

## Tri State Buffers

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




#### Binary operations

##### Subtraction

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

##### Mutliplication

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

##### Division

[good example](http://academic.evergreen.edu/projects/biophysics/technotes/misc/bin_math.htm)

