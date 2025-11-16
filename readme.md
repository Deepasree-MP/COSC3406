# 4-Bit ALU Implementation Guide for Logisim

This guide provides step-by-step instructions to build the 4-bit ALU in Logisim Evolution.

## Prerequisites
- Download and install **Logisim Evolution** from: https://github.com/logisim-evolution/logisim-evolution/releases
- Familiarity with basic digital logic gates

---

## Component List

### Basic Gates Required:
- **XOR gates** (2-input)
- **AND gates** (2-input and 3-input)
- **OR gates** (2-input and 3-input)
- **NOT gates** (inverters)

### Logisim Components:
- **Input pins** (1-bit)
- **Output pins** (1-bit)
- **Splitters** (for multi-bit buses)
- **Multiplexers** (2:1 and 4:1)
- **Constant** (for fixed values like 0 and 1)
- **Probe** (for testing)

---

## Step 1: Build the 1-Bit Full Adder

### Circuit Design:
```
Inputs: A, B, Cin
Outputs: Sum, Cout

Logic Equations:
  Sum = A ⊕ B ⊕ Cin
  Cout = (A·B) + (Cin·(A⊕B))
```

### Logisim Steps:
1. **Create a new subcircuit** named "FullAdder"
2. Add 3 input pins: `A`, `B`, `Cin`
3. Add 2 output pins: `Sum`, `Cout`

**For Sum:**
4. Place two XOR gates
5. Connect A and B to first XOR gate
6. Connect output of first XOR to second XOR
7. Connect Cin to second XOR
8. Connect output to Sum pin

**For Cout:**
9. Place one AND gate for A·B
10. Place one XOR gate for A⊕B
11. Place one AND gate for Cin·(A⊕B)
12. Place one OR gate to combine both AND outputs
13. Connect output to Cout pin

---

## Step 2: Build the 4-Bit Ripple Carry Adder

### Logisim Steps:
1. **Create a new subcircuit** named "4BitAdder"
2. Add inputs:
   - A (4-bit) - use a splitter to separate into A0, A1, A2, A3
   - B (4-bit) - use a splitter to separate into B0, B1, B2, B3
3. Add outputs:
   - Result (4-bit) - use a splitter to combine R0, R1, R2, R3
   - Cout (1-bit)

4. **Place 4 FullAdder subcircuits** (the one you created in Step 1)
5. **Wire connections:**
   - FA0: A0, B0, Cin=0 → R0, C0
   - FA1: A1, B1, C0 → R1, C1
   - FA2: A2, B2, C1 → R2, C2
   - FA3: A3, B3, C2 → R3, Cout

6. Use **Constant (0)** for initial Cin

---

## Step 3: Build the 4-Bit Subtractor (Two's Complement)

### Circuit Design:
```
A - B = A + (~B) + 1
Use XOR gates to invert B when needed
Set Cin = 1 for two's complement
```

### Logisim Steps:
1. **Create a new subcircuit** named "4BitSubtractor"
2. Add inputs: A (4-bit), B (4-bit)
3. Add outputs: Result (4-bit), Borrow (1-bit)

4. **Place 4 XOR gates** (one for each bit of B)
5. Connect each B bit to one input of XOR
6. Connect **Constant (1)** to other input of all XOR gates
7. This inverts B (creates ~B)

8. **Place the 4BitAdder subcircuit**
9. Connect A to A input of adder
10. Connect inverted B outputs to B input of adder
11. Connect **Constant (1)** to Cin (adds 1 for two's complement)
12. Connect Result and Cout outputs

---

## Step 4: Build the 4-Bit Incrementer

### Circuit Design:
```
A + 1
Uses the adder with B = 0001
```

### Logisim Steps:
1. **Create a new subcircuit** named "4BitIncrementer"
2. Add input: A (4-bit)
3. Add output: Result (4-bit)

4. **Place the 4BitAdder subcircuit**
5. Connect A to A input
6. For B input, connect:
   - B0 = Constant (1)
   - B1 = Constant (0)
   - B2 = Constant (0)
   - B3 = Constant (0)
7. Cin = Constant (0) - already in adder
8. Connect Sum output to Result

---

## Step 5: Build the 4-Bit AND/OR Logic Unit

### Logisim Steps:
1. **Create a new subcircuit** named "4BitLogic"
2. Add inputs:
   - A (4-bit)
   - B (4-bit)
   - Select (1-bit) - 0 for AND, 1 for OR
3. Add output: Result (4-bit)

4. **For each bit (0 to 3):**
   - Place one AND gate (connects A[i] and B[i])
   - Place one OR gate (connects A[i] and B[i])
   - Place one 2:1 Multiplexer
   - Connect AND output to MUX input 0
   - Connect OR output to MUX input 1
   - Connect Select signal to all MUX select inputs
   - Connect MUX output to Result[i]

---

## Step 6: Build the Overflow Detection Circuit

### Circuit Design:
```
Overflow = Cin_MSB ⊕ Cout_MSB
Where MSB is bit 3 (most significant bit)
```

### Logisim Steps:
1. **This will be integrated into main ALU**
2. You need to extract:
   - Carry IN to the MSB (bit 3) - this is C2
   - Carry OUT from the MSB (bit 3) - this is Cout
3. Use one XOR gate to compare them
4. Output = Overflow flag

---

## Step 7: Build the Complete 4-Bit ALU

### Logisim Steps:
1. **Create main circuit** named "4BitALU"

2. **Add inputs:**
   - A (4-bit input pin)
   - B (4-bit input pin)
   - S1 (1-bit input pin)
   - S0 (1-bit input pin)
   - AND_OR_Select (1-bit input pin) - for operation 11

3. **Add outputs:**
   - Result (4-bit output pin)
   - Cout (1-bit output pin)
   - Overflow (1-bit output pin)

4. **Place subcircuits:**
   - 4BitAdder
   - 4BitSubtractor
   - 4BitIncrementer
   - 4BitLogic

5. **Connect inputs:**
   - Connect A and B to all four operation blocks

6. **Place a 4:1 Multiplexer (4-bit wide)**
   - In Logisim, use Plexers → Multiplexer
   - Set "Data Bits" to 4
   - Set "Select Bits" to 2

7. **Wire the MUX:**
   - Input 0 (S1S0=00): Adder output
   - Input 1 (S1S0=01): Subtractor output
   - Input 2 (S1S0=10): Incrementer output
   - Input 3 (S1S0=11): Logic unit output
   - Select inputs: S1 and S0
   - Output: Result

8. **Overflow Detection:**
   - Extract C2 (carry between FA2 and FA3) from Adder/Subtractor
   - Extract Cout from Adder/Subtractor
   - Place XOR gate
   - Connect to Overflow output
   - Use 2:1 MUX to select overflow only for Add/Sub operations

9. **Carry Out:**
   - Connect Cout from Adder to main Cout output
   - Use 2:1 MUX to output Cout only for addition operation

---

## Step 8: Testing the ALU

### Test Cases:

#### Addition (S1S0 = 00):
```
Test 1: 0101 (5) + 0011 (3) = 1000 (8)
Test 2: 1111 (15) + 0001 (1) = 0000 (0), Cout=1
Test 3: 0111 (7) + 0001 (1) = 1000 (8), Overflow=1
```

#### Subtraction (S1S0 = 01):
```
Test 1: 0101 (5) - 0011 (3) = 0010 (2)
Test 2: 0011 (3) - 0101 (5) = 1110 (-2 in 2's complement)
Test 3: 1000 (-8) - 0001 (1) = 0111 (7), Overflow=1
```

#### Increment (S1S0 = 10):
```
Test 1: 0101 (5) + 1 = 0110 (6)
Test 2: 1111 (15) + 1 = 0000 (0)
Test 3: 0000 (0) + 1 = 0001 (1)
```

#### AND (S1S0 = 11, AND/OR=0):
```
Test 1: 1010 AND 1100 = 1000
Test 2: 1111 AND 0000 = 0000
Test 3: 1010 AND 0101 = 0000
```

#### OR (S1S0 = 11, AND/OR=1):
```
Test 1: 1010 OR 1100 = 1110
Test 2: 1111 OR 0000 = 1111
Test 3: 1010 OR 0101 = 1111
```

---

## Tips for Logisim

1. **Use Subcircuits:** Build modular components (Full Adder, etc.) as subcircuits
2. **Label Everything:** Right-click on pins/wires → Edit Label
3. **Use Splitters:** Convert between multi-bit buses and individual bits
4. **Color Code Wires:** Right-click wire → Change Color (helps organization)
5. **Probe Tool:** Use to check intermediate values during simulation
6. **Clock:** Not needed for this combinational circuit
7. **Save Often:** Logisim can crash, save your work frequently

---

## Detailed Gate Counts

For the complete ALU, you'll need approximately:
- **XOR gates:** 20+ (Full adders, subtractor, overflow)
- **AND gates:** 16+ (Full adders, AND logic)
- **OR gates:** 12+ (Full adders, OR logic)
- **4:1 Multiplexers:** 4 (one for each output bit, or one 4-bit wide)
- **2:1 Multiplexers:** 4+ (for AND/OR selection)

---

## Circuit Layout Tips

1. **Organize vertically:** Place operation blocks (Adder, Subtractor, etc.) from left to right
2. **Inputs at top:** Place A and B input buses at the top
3. **Outputs at bottom:** Place Result, Cout, Overflow at the bottom
4. **MUX in center:** Place the main 4:1 MUX in the center-bottom area
5. **Use tunnels:** For repeated signals (like control signals), use Logisim's "Tunnel" feature

---

## Common Issues and Solutions

### Issue: Overflow not working
**Solution:** Make sure you're XORing the carry INTO MSB and carry OUT of MSB, not just the final carry out.

### Issue: Subtraction gives wrong results
**Solution:** Verify XOR gates are inverting B correctly and Cin is set to 1.

### Issue: MUX not selecting correctly
**Solution:** Check that S1 is MSB and S0 is LSB of the select input. In Logisim, connect S1 to the upper select bit.

### Issue: Bus width errors
**Solution:** Use splitters to match bit widths. Ensure all multi-bit connections have matching widths.

---

## Next Steps

After building in Logisim:
1. Test all operations thoroughly
2. Take screenshots for your report
3. Export circuit as image (File → Export Image)
4. Document any challenges faced
5. Create truth tables for each operation
6. Analyze timing (if using Logisim Evolution's timing features)

---

## Additional Resources

- **Logisim Evolution Documentation:** https://github.com/logisim-evolution/logisim-evolution
- **Tutorial Videos:** Search "Logisim ALU tutorial" on YouTube
- **Digital Logic Reference:** Review truth tables for basic gates

---

**Good luck with your implementation!** 🎓
